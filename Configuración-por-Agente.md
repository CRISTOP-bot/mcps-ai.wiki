# Configuración por Agente

Todos los agentes usan el mismo formato: `command` + `args`.

## OpenCode

`~/.config/opencode/opencode.json`:

```json
{
  "mcp": {
    "servers": {
      "telegram": {
        "type": "local",
        "command": ["uv", "--directory", "/ruta/mcps/telegram-mcp", "run", "main.py"],
        "environment": { "TELEGRAM_BOT_TOKEN": "tu_token" }
      }
    }
  }
}
```

## Claude Desktop

`~/.config/claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "telegram": {
      "command": "uv",
      "args": ["--directory", "/ruta/mcps/telegram-mcp", "run", "main.py"],
      "env": { "TELEGRAM_BOT_TOKEN": "tu_token" }
    }
  }
}
```

## Claude Code

`.mcp.json` en la raíz del proyecto:

```json
{
  "mcpServers": {
    "telegram": {
      "command": "uv",
      "args": ["--directory", "/ruta/mcps/telegram-mcp", "run", "main.py"],
      "env": { "TELEGRAM_BOT_TOKEN": "tu_token" }
    }
  }
}
```

## Cursor

`.cursor/mcp.json` en la raíz del proyecto:

```json
{
  "mcpServers": { same }
}
```

## Kiro

`~/.kiro/settings/mcp.json`:

```json
{
  "mcpServers": { same }
}
```

## Windsurf

`~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": { same }
}
```

## OpenClaw

`~/.openclaw/config.json` o `openclaw.json`:

```json5
{
  mcp: {
    servers: {
      telegram: {
        command: "uv",
        args: ["--directory", "/ruta/mcps/telegram-mcp", "run", "main.py"],
        env: { TELEGRAM_BOT_TOKEN: "tu_token" }
      }
    }
  }
}
```

## Formato universal

```json
{
  "command": "uv",
  "args": ["--directory", "/ruta/mcps/<mcp-name>", "run", "main.py"],
  "env": { ... }
}
```

## MCP Completo

Ejemplo con todos los MCPs (para OpenCode):

```json
{
  "mcp": {
    "servers": {
      "telegram": { ... },
      "whatsapp": { ... },
      "minecraft": { ... },
      "gmail": { ... },
      "filesystem": { ... },
      "system": { ... },
      "web": { ... },
      "browser": { ... }
    }
  }
}
```
