# WhatsApp MCP

Bridge de WhatsApp Web (whatsmeow) + servidor FastMCP en Python.

## Componentes

1. **Bridge Go** (`whatsapp-bridge/main.go`) — conecta como dispositivo vinculado
2. **Servidor Python** (`whatsapp-mcp-server/main.py`) — expone tools MCP

## Activación

```bash
cd mcps/whatsapp-mcp/whatsapp-bridge
./bridge
# Escanea QR la primera vez
# O usa session pre-guardada en whatsapp.db
```

## Tools disponibles

| Tool | Qué hace |
|------|----------|
| `send_message` | Enviar mensaje de texto |
| `send_file` | Enviar archivo/imagen/audio |
| `send_audio_message` | Enviar nota de voz |
| `get_chat` | Metadatos del chat |
| `search_contacts` | Buscar contactos |
| `download_media` | Descargar media de un mensaje |
| `get_contact_chats` | Chats con un contacto |
| `get_last_interaction` | Última interacción |
| `get_message_context` | Contexto de un mensaje |

## Formato de JID

```
Contacto: <número>@s.whatsapp.net
Grupo: <id>@g.us
Broadcast: status@broadcast
Newsletter: <id>@newsletter
```

## Primera vez: autenticación QR

1. Ejecuta `./bridge`
2. El terminal muestra QR
3. Abre WhatsApp → Dispositivos vinculados → Vincular dispositivo
4. Escanea el QR
5. `whatsapp.db` guarda la sesión (gitignored)
