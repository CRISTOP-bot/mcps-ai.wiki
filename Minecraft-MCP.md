# Minecraft MCP

Control de servidores Minecraft vía RCON.

## Setup

### 1. En el servidor Minecraft

Edita `server.properties`:

```
enable-rcon=true
rcon.port=25575
rcon.password=tu_password
```

Reinicia el servidor.

### 2. Configura .env

```bash
cd mcps/minecraft-mcp
cp .env.example .env
# Editar:
MC_HOST=localhost
MC_PORT=25575
MC_RCON_PASSWORD=tu_password
MC_PLAYER=TuUsername
```

### 3. Probar

```bash
uv run python main.py
```

O desde un agente: `mc_status()`

## Tools disponibles (21)

| Tool | Descripción |
|------|-------------|
| `mc_status` | Jugadores online |
| `mc_players` | Lista jugadores |
| `mc_say` | Mensaje al chat |
| `mc_give` | Dar item a jugador |
| `mc_give_all` | Dar item a todos |
| `mc_tp` | Teletransportar jugador |
| `mc_tp_all` | Teletransportar todos |
| `mc_weather` | Cambiar clima |
| `mc_time` | Cambiar hora |
| `mc_gamemode` | Cambiar modo de juego |
| `mc_difficulty` | Cambiar dificultad |
| `mc_summon` | Invocar entidad |
| `mc_effect` | Aplicar efecto de poción |
| `mc_locate` | Localizar estructura |
| `mc_setblock` | Cambiar bloque |
| `mc_kill_all` | Matar entidades |
| `mc_experience` | Dar experiencia |
| `mc_weather_time_clear` | Clima despejado + día |
| `mc_list_spawn` | Ver spawn point |
| `mc_list_dimension` | Ver dimensión actual |
| `mc_command` | Comando raw |

## Ejemplo

```python
mc_command("give @a diamond 10")
mc_tp_all(100, 64, 200)
mc_weather("clear")
```
