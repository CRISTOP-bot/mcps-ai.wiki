# Slack MCP

Slack API con bot token (xoxb-): mensajes, canales, DMs, historial, usuarios, reacciones, pins.

## Setup

1. Crea una app en https://api.slack.com/apps
2. Bot Token Scopes: `chat:write`, `channels:read`, `channels:history`, `groups:read`, `groups:history`, `im:write`, `reactions:write`, `pins:write`, `users:read`
3. Instala en el workspace → copia el token `xoxb-...`

```bash
cd mcps/slack-mcp
cp .env.example .env
# Editar: SLACK_BOT_TOKEN=xoxb-...
```

## Tools (11)

| Tool | Qué hace |
|------|----------|
| `slack_auth_test` | Verificar conexión |
| `slack_send_message` | Enviar a canal |
| `slack_send_dm` | DM a usuario |
| `slack_list_channels` | Listar canales |
| `slack_channel_info` | Info de canal |
| `slack_channel_history` | Historial reciente |
| `slack_search_messages` | Buscar mensajes (requiere `search:read`, idealmente user token) |
| `slack_list_users` | Usuarios |
| `slack_user_info` | Info de usuario |
| `slack_add_reaction` | Reacción (sin colones) |
| `slack_pin_message` | Fijar mensaje |

## Nota

Slack responde HTTP 200 con `ok: false` en errores — los tools ya lo manejan y devuelven `{"error": ...}`.
