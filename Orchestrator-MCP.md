# Orchestrator MCP

**Un Director coordina un equipo de agentes IA en paralelo.** Cada agente es una sesión de OpenCode Server con un rol; comparten una **blackboard** (memoria) y un **log de mensajes** (SQLite).

## El comando clave

```python
orchestra_director_run(
    "Diseña un rate limiter para nuestra API",
    roles="researcher,coder,reviewer"
)
```
→ 3 workers corren en **paralelo** → el **Director** sintetiza UNA respuesta final.

## Tools (12)

| Tool | Qué hace |
|------|----------|
| `orchestra_status` | Health del servidor OpenCode + conteos |
| `orchestra_create_agent` | Agente persistente (name, role, system_prompt) |
| `orchestra_list_agents` | Listar agentes |
| `orchestra_delete_agent` | Borrar agente + sesión |
| `orchestra_send` | Enviar a UN agente y esperar respuesta |
| `orchestra_broadcast` | Mismo mensaje a VARIOS en paralelo |
| `orchestra_director_run` | Fan-out a workers → Director sintetiza |
| `orchestra_blackboard_read/write/list/delete` | Memoria compartida |
| `orchestra_messages` | Transcript del equipo |
| `orchestra_runs` | Runs recientes del Director |
| `orchestra_interrupt` | Cancelar generación de un agente |

## Personas de workers

`researcher`, `analyst`, `coder`, `reviewer`, `critic`, `planner`, `writer` (otras → persona genérica).

## Setup

Requiere OpenCode Server corriendo (127.0.0.1:4096/49374) — el mismo del worker de Telegram.

```bash
cd mcps/orchestrator-mcp
cp .env.example .env   # AI_PASSWORD (misma que tu telegram-mcp)
uv sync
```

## Cómo se comunican los agentes

1. **Blackboard** — clave/valor compartido (`run:<id>` guarda el resultado completo)
2. **Messages** — transcript por run
3. **Director** — recibe Goal + outputs de workers y produce la síntesis

## Ejemplo completo

```python
# Agentes persistentes que viven entre llamadas
a = orchestra_create_agent("arquitecto", "architect", system_prompt="Eres un arquitecto senior...")
orchestra_send(a["agent_id"], "Revisa este diseño: ...")
orchestra_broadcast("¿Riesgo principal?", agent_ids="id1,id2")
```
