# TRCEngine MCP Server

Lets AI agents (Claude Code, Claude Desktop, Cursor, …) control TRCEngine over the Model Context Protocol.

## How it works

- `TRCEngine/bin/autorun/trc_mcp_bridge.lua` starts automatically with TRCEngine and listens on the named pipe `\.\pipe\TRC_MCP_Bridge`.
- `mcp_trcengine.py` is the MCP server (stdio). It forwards agent tool calls to that pipe.

## Setup

```powershell
pip install -r requirements.txt
```

Add to your MCP client config:

```json
{
  "mcpServers": {
    "trcengine": {
      "command": "python",
      "args": ["C:\path\to\MCP_Server\mcp_trcengine.py"]
    }
  }
}
```

Start TRCEngine (as administrator), then connect your agent.

Based on [cheatengine-mcp-bridge](https://github.com/miscusi-peek/cheatengine-mcp-bridge) (MIT, see LICENSE).
