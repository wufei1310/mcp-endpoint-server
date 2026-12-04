# MCP 接入与路由隔离（技术路线）

本文固化 MCP Endpoint Server 的接入模型：**agentId 是唯一路由键，智能体只能使用同一 agentId 下注册的 MCP 服务**。

## 结论（TL;DR）

1. MCP 服务（`/mcp_endpoint/mcp/`）与小智端（`/mcp_endpoint/call/`）都靠 token 里的 `agentId` 标识身份。
2. 小智端只能看到、只能调用**同一 agentId** 下注册的 MCP 连接；不存在跨智能体回退、全局工具池或共享连接。
3. 一个智能体可以接入多个 MCP 服务（多条 `/mcp/` 连接），工具列表合并；`tools/call` 按工具名在该 agentId 的连接里查找。
4. 决定归属的是 token 解出的 `agentId`，不是 URL 字符串。同一个智能体可以有多条不同 token 的连接；不同智能体即使指向同一个 endpoint，也互相不可见。
5. `xiaozhi-server` 的“服务端 MCP”（`data/.mcp_server_settings.json`，stdio 直连）**不经过本 endpoint**。要保证工具流量只走 endpoint，必须把该文件里的对应服务移除。

## 端点

| 路径 | 角色 | token 含义 |
|---|---|---|
| `/mcp_endpoint/mcp/` | MCP 服务端接入（计算器、OMP 桥接等） | 声明该 MCP 服务属于哪个 agentId |
| `/mcp_endpoint/call/` | 小智端接入（xiaozhi-server 按智能体建立） | 声明调用方是哪个 agentId |
| `/mcp_endpoint/health?key=…&agentid=…` | 运维查询 | 返回该 agentId 当前可见的工具列表 |

只有两侧的 `agentId` 相同，`/call/` 才能看到 `/mcp/` 注册的工具。

## Token 机制

- 密钥：`data/.mcp-endpoint-server.cfg` 的 `[server] key`（32 位十六进制，首次启动自动生成）。
- 算法：`Base64(AES-256-ECB-PKCS7(key, '{"agentId": "<agentId>"}'))`，实现见 `src/utils/aes_utils.py`。
- 校验：`src/server.py` 的 `validate_token_and_get_agent_id()`，解密失败或缺少 `agentId` 直接以 code 1008 关闭连接。
- 特性：确定性（同一 agentId 永远得到同一 token）、无过期、无吊销；换 key 会让所有 token 失效。
- 完整部署中，智控台用 `md5(真实智能体 id)` 作为 agentId，并为每个智能体生成各自的 `/call/` 地址；MCP 服务启动时要使用**对应智能体**的 `/mcp/` token。
- 单模块部署使用固定 agentId `single_module`：启动日志打印的 `/mcp/` 地址与设备侧 `/call/` 地址都是这个身份，因此仍然满足“同一 agentId 才互通”。

## 数据模型与消息流

连接管理器（`src/core/connection_manager.py`）维护：

```
mcp_server_connections[agent_id][connection_uuid] = MCPServerConnection(tools, server_info)
robot_connections[connection_uuid] = RobotConnection(agent_id)
pending_responses[transformed_request_id] = {robot_uuid, 期望响应的 MCP 连接集合}
```

```mermaid
sequenceDiagram
    participant R as 小智端 /call/ (agentId=X)
    participant E as MCP Endpoint
    participant M as MCP 服务 /mcp/ (agentId=X)
    R->>E: initialize / tools/list
    E->>M: 转发给 agentId=X 的所有连接
    M->>E: result
    E->>R: 聚合后的 result（工具按名称去重）
    R->>E: tools/call(name)
    E->>M: 按 X 的连接查找工具名并转发
    M->>E: result
    E->>R: 还原 id 后返回
```

关键代码：

- `get_all_tools(agent_id)` / `get_agent_tools_summary(agent_id)`：只遍历 `mcp_server_connections[agent_id]`。
- `find_tool_connection(agent_id, tool_name)`：只在 `mcp_server_connections[agent_id]` 里找，找不到即失败。
- `_handle_robot_message()`：若该 agentId 没有任何 MCP 连接，直接返回 `-32001 工具端未连接`，不会尝试其他智能体。
- 工具列表在 MCP 服务响应 `tools/list` 时写入连接对象；`/call/` 客户端连接后触发该流程，health 才有工具可查。

## 隔离边界

- **不共享**：agentId 之间没有回退、没有统合。小络注册的 MCP 服务对 `小络2号` 不可见。
- **多连接聚合**：同一 agentId 的多条 `/mcp/` 连接，其工具在列表里合并；`tools/call` 只发给包含该工具名的第一条连接。
- **同名工具**：`get_agent_tools_summary` 按名称去重（先到先得），`find_tool_connection` 按连接遍历顺序取第一个匹配；接入多个 MCP 服务时应避免工具名冲突。
- **错误语义**：agentId 无任何连接 → `工具端未连接`（-32001）；有连接但发送失败 → 转发失败错误。

## 部署约束（必须遵守）

1. **关闭旁路**：`xiaozhi-server/data/.mcp_server_settings.json` 中的 MCP 服务会以 stdio 直连，绕开 endpoint。要求“只走 endpoint”时保持：
   ```json
   { "mcpServers": {} }
   ```
2. **一个 MCP 服务实例对应一个（或一组）智能体的 token**：MCP 服务用哪个 agentId 的 token 接入，就只服务哪个智能体。需要服务多个智能体时，用各自的 token 分别建立连接；不要复用其他智能体的 token。
3. **OMP 等有状态服务**：多条连接意味着多个服务进程，状态目录（如桥接的 jobs 存储）需要按实例隔离，避免并发写冲突。
4. **新增智能体**：在智控台创建智能体 → 取得它的 `/call/` 地址（或在智控台“MCP 接入点”页复制 `/mcp/` 地址）→ 用该 token 启动/注册对应 MCP 服务。不要改 endpoint 代码去放宽隔离。

## 验证方法

```bash
# 1) 某 agentId 当前可见的工具（0 表示该智能体没有已注册 MCP 服务）
curl -s "http://127.0.0.1:8004/mcp_endpoint/health?key=<key>&agentid=<agentId>"

# 2) 观察注册与路由
tail -f logs/mcp_server.log
#    MCP服务器连接已注册: <agentId> (UUID: ...)
#    已转发工具调用请求: <tool> -> <agentId> (UUID: ...)

# 3) 确认没有 stdio 旁路
ps -o pid,ppid,cmd --ppid "$(systemctl show xiaozhi-server -p MainPID --value)"
```

判定标准：`/call/` 的 agentId 与 `/mcp/` 注册的 agentId 一致、health 能列出工具、日志中出现该 agentId 的转发记录；不一致时应得到 `-32001 工具端未连接`。

## 安全说明

- `server.key` 等同于本服务的根凭证：持有它的人可以为任意 agentId 生成 token。token 不是按连接签发的一次性凭据，可重放。
- AES-ECB 是确定性加密，相同 agentId 的 token 恒定；不要把它当作会话凭证。
- 启动日志会打印 health URL（含 key）和示例 token；原始 `logs/mcp_server.log` 未脱敏，注意访问权限。
