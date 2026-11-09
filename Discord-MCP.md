# Discord MCP

Mensajería y gestión de servidores/canales vía la API de Discord (bot).

## Setup

1. Crea una aplicación en https://discord.com/developers/applications
2. Añade un **Bot**, copia el token
3. Habilita **Message Content Intent** (Bot → Privileged Gateway Intents)
4. Invita el bot al servidor con permisos:
   - Send Messages, Read Message History, Add Reactions, Manage Channels

```bash
cd mcps/discord-mcp
cp .env.example .env
# Editar:
DISCORD_BOT_TOKEN=tu_token
# Opcional (envío simple sin bot):
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/...
```

## Tools (11)

| Tool | Qué hace |
|------|----------|
| `discord_send_message` | Enviar mensaje a canal (max 2000 chars) |
| `discord_send_webhook` | Enviar vía webhook (sin bot) |
| `discord_list_guilds` | Servidores del bot |
| `discord_list_channels` | Canales de texto de un servidor |
| `discord_channel_info` | Info de canal |
| `discord_read_messages` | Mensajes recientes |
| `discord_edit_message` | Editar mensaje |
| `discord_delete_message` | Borrar mensaje |
| `discord_add_reaction` | Reacción con emoji |
| `discord_create_channel` | Crear canal |
| `discord_list_members` | Miembros |

## Ejemplo

```python
discord_list_guilds()
discord_send_message("123456789012345678", "Hola desde el agente 👋")
```
