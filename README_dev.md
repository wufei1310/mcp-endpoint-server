# MCP Endpoint Server

## 开发说明

### 项目结构
```
mcp-endpoint-server/
├── src/
│   ├── core/                 # 核心模块
│   │   └── connection_manager.py
│   ├── handlers/             # 处理器
│   │   └── websocket_handler.py
│   ├── utils/                # 工具模块
│   │   ├── config.py
│   │   └── logger.py
│   └── server.py             # 主服务器
├── data/                     # 配置文件目录
├── logs/                     # 日志目录
├── main.py                   # 主入口
├── requirements.txt          # 依赖文件
└── README.md                 # 说明文档
```
## 安装依赖

```bash
conda remove -n mcp-endpoint-server --all -y
conda create -n mcp-endpoint-server python=3.10 -y
conda activate mcp-endpoint-server

pip install -r requirements.txt

python main.py
```

## 服务管理

生产环境由 systemd 托管（单元名 `mcp-endpoint-server`），统一用 `scripts/mcpctl` 操作：

```bash
./scripts/mcpctl help                 # 全部命令
./scripts/mcpctl start|stop|restart   # 启停
./scripts/mcpctl status               # 状态、开机自启、unit 路径
./scripts/mcpctl logs -f              # 跟随日志（自动脱敏 token）
./scripts/mcpctl logs -n 100 --file   # 直接读 logs/mcp_server.log
./scripts/mcpctl health               # 调本地健康检查
./scripts/mcpctl install|uninstall    # 安装/卸载 systemd 单元
```

需要提权时脚本自动调用 `sudo`；服务名和 unit 路径可分别用 `MCP_SERVICE_NAME`、`MCP_UNIT_FILE` 覆盖。

### 测试数据
```json
{"id":0,"jsonrpc":"2.0","method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{"sampling":{},"roots":{"listChanged":false}},"clientInfo":{"name":"xz-mcp-broker","version":"0.0.1"}}}


{"jsonrpc":"2.0","method":"notifications/initialized"}


{"id":1,"jsonrpc":"2.0","method":"tools/list","params":{}}


{"id":2,"jsonrpc":"2.0","method":"ping","params":{}}


{"id":10,"jsonrpc":"2.0","method":"tools/call","params":{"name":"calculator","arguments":{"python_expression":"130000 * 130000"},"serialNumber":null}}
```

