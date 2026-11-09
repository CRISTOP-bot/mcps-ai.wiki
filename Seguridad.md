# Seguridad

## Reglas fundamentales

1. **Nunca** commitear credenciales (.env, tokens, passwords)
2. **Nunca** en rutas del repo → `.gitignore` estricto
3. **Siempre** `.env.example` como plantilla (placeholders)
4. **Permisos 600** en archivos sensibles
5. **Rotar** tokens si se exponen

## Qué NUNCA va a git

- `.env`, `.env.*`
- `credentials.json`, `token.json`
- `*.db` (whatsapp.db, telegram.db)
- `.venv/`, `__pycache__/`
- `*.pyc`
- `*.bak*`
- `.npmrc`, `.git-credentials`, `id_rsa`
- `service.json` (OpenCode Server password)

## .gitignore comprehensivo

```
.env
.env.*
!.env.example
*.db
.venv/
__pycache__/
*.pyc
*.bak*
.npmrc
service.json
```

## Verificar antes de commit

```bash
git grep -l "TOKEN\|PASSWORD\|SECRET" -- ':!.env.example'
git grep -l "ghp_\|npm_[A-Za-z0-9]" -- .
git ls-files | grep -E "\.env$|\.env\.|credentials.json"
```

## Manejo de credenciales

- Todos los tokens en `.env` con `chmod 600`
- Backup cifrado con `mcps-ai backup` → Gist privado
- Restauración con `mcps-ai restore` → Gist privado
- Token npm: `~/.npmrc` con `chmod 600`
- GitHub token: `~/.mcps-ai/github-token` con `chmod 600`

## Si se filtra un token

1. Rotar inmediatamente
2. Verificar logs por uso no autorizado
3. Notificar al equipo
4. Revisar `git log` por commits con secrets
5. `git filter-branch` o `bfg` para limpiar historial si es necesario

## Principio de mínimo acceso

- Filesystem solo `$HOME` y `/tmp`
- System MCP enmascara secrets en env_vars
- Worker Telegram solo responde a usuarios autorizados
- Gmail solo scopes necesarios
