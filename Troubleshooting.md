# Troubleshooting

## Telegram

**No responde**
```bash
systemctl --user restart opencode-telegram-worker
journalctl --user -u opencode-telegram-worker -f
```
Verificar `TELEGRAM_ALLOWED_USERS`.

**Respuesta anterior en lugar de la actual**
El worker rastrea IDs de mensajes. Si aparece stale response, reiniciar servicio.

**No registra mensajes**
```bash
tail -f /tmp/opencode/tg_monitor.out
```

## Gmail

**"Gmail not authenticated"**
```bash
python gmail_auth.py
```
Genera `token.json`.

**Token expirado**
Ejecutar `gmail_auth.py` de nuevo. El refresh token se guarda automáticamente.

**Búsqueda no devuelve resultados**
Usar sintaxis exacta: `"from:x@y.com"` en vez de `"de x@y.com"`.

## Browser

**"Executable doesn't exist"**
```bash
uv run playwright install chromium
```

**"Target closed" / "Browser has crashed"**
```bash
browser_close()
```
Y volver a intentarlo.

**Timeouts en páginas pesadas**
Aumentar `timeout` en `browser_wait` o `browser_navigate`.

## npm

**403 al publicar**
Crear Granular Access Token con `Publish` + `Bypass 2FA`.

**404 package not found**
```bash
npm whoami
npm view mcps-ai
```
Si el token es inválido, reemplazar en `~/.npmrc`.

**npx hang**
```bash
rm -rf ~/.npm/_npx
npx mcps-ai status
```

## Minecraft

**RCON timeout**
Verificar `server.properties`: `enable-rcon=true`. Reiniciar servidor.

**Wrong password**
```bash
cat mcps/minecraft-mcp/.env
```
Comparar con `rcon.password` en `server.properties`.

## Sistema

**System MCP fails en macOS**
Requiere `sensors` o usar fallback:
```bash
sudo powermetrics --samplers smc -i 1 -n 1
```

**Logs gigantes**
```bash
journalctl --user --disk-usage
find /var/log -name "*.log" -size +100M
```

## General

**"Agente no detectado"**
```bash
mcps-ai status
which opencode claude kiro windsurf cursor
```

**Dependencias faltantes**
```bash
cd mcps/<mcp-name>
uv sync
```

**Puerto en uso (4096)**
```bash
ss -tuln | grep 4096
kill $(lsof -t -i:4096)
```
