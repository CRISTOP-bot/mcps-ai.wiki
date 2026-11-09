# Instalación

## Requisitos

- **Node.js** 16+
- **Python** 3.10+
- **uv** (gestor de paquetes Python)
- **Git**

## Opción 1: npm/npx (recomendada)

```bash
npx mcps-ai install
```

Esto detecta tu agente automáticamente y configura todo.

## Opción 2: clone + setup.sh

```bash
git clone https://github.com/CRISTOP-bot/mcps-ai.git
cd mcps-ai
./setup.sh
```

## Opción 3: manual

Ver [[Configuración-por-Agente]].

## Verificar instalación

```bash
mcps-ai doctor
mcps-ai status
```

## Variables de entorno

Cada MCP usa su propio `.env` (nunca commiteado):

```bash
# Telegram
TELEGRAM_BOT_TOKEN=tu_token
TELEGRAM_ALLOWED_USERS=123456789
AI_BASE_URL=http://127.0.0.1:4096
AI_PASSWORD=tu_password
AI_DIRECTORY=/home/tu_usuario
REQUEST_TIMEOUT=0
AI_MODEL_ID=deepseek-v4.1-flash-free
AI_MODEL_PROVIDER=opencode
AI_AUTH_USER=opencode

# Minecraft
MC_HOST=localhost
MC_PORT=25575
MC_RCON_PASSWORD=tu_password

# Gmail
GMAIL_CREDENTIALS=/ruta/a/credentials.json
GMAIL_TOKEN=/ruta/a/token.json
```

## Integración con OpenCode

```json
{
  "mcp": {
    "servers": {
      "telegram": {
        "type": "local",
        "command": ["uv", "--directory", "/ruta/repo/mcps/telegram-mcp", "run", "main.py"],
        "environment": { "TELEGRAM_BOT_TOKEN": "tu_token" }
      }
    }
  }
}
```
