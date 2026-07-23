# TradingView MCP — Setup di Mac

## 1. Clone dan install tradingview-mcp

```bash
git clone https://github.com/tradesdontlie/tradingview-mcp.git ~/tradingview-mcp
cd ~/tradingview-mcp
npm install
```

## 2. Edit Claude Desktop config

```bash
open ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

Isi (atau merge) dengan:

```json
{
  "mcpServers": {
    "tradingview": {
      "command": "node",
      "args": ["/Users/YOUR_USER/tradingview-mcp/src/server.js"]
    }
  }
}
```

Ganti `/Users/YOUR_USER/tradingview-mcp` dengan path absolut hasil clone di langkah 1.

## 3. Launch TradingView Desktop dengan CDP

```bash
cd ~/tradingview-mcp
./scripts/launch_tv_debug_mac.sh
```

Atau manual:

```bash
/Applications/TradingView.app/Contents/MacOS/TradingView --remote-debugging-port=9222
```

## 4. Restart Claude Desktop

Quit Claude Desktop (Cmd+Q) lalu buka ulang supaya config baru dibaca.

## 5. Verify

Di Claude Desktop, tanya: *"Use tv_health_check to verify TradingView is connected"*
