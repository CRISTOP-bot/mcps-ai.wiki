# Home Assistant MCP

REST API de Home Assistant: estados, servicios, dominios, historial y eventos.

## Setup

1. En Home Assistant: **Perfil → Seguridad → Long-Lived Access Tokens → Crear Token**
2. URL de tu instancia (ej: `http://homeassistant.local:8123`)

```bash
cd mcps/homeassistant-mcp
cp .env.example .env
# Editar:
HA_URL=http://homeassistant.local:8123
HA_TOKEN=...
```

## Tools (11)

| Tool | Qué hace |
|------|----------|
| `ha_get_states` | Todos los estados (filtro por dominio) |
| `ha_get_state` | Estado de una entidad |
| `ha_list_entities` | IDs de entidades |
| `ha_list_domains` | Dominios con conteos |
| `ha_call_service` | Llamar cualquier servicio (JSON data opcional) |
| `ha_toggle` | Toggle homeassistant |
| `ha_turn_on` / `ha_turn_off` | Encender/apagar con dominio deducido |
| `ha_list_services` | Servicios por dominio |
| `ha_get_history` | Historial (horas, compactado) |
| `ha_fire_event` | Disparar evento |

## Ejemplo

```python
ha_list_domains()
ha_turn_on("light.sala", '{"brightness_pct": 40}')
ha_get_history("sensor.temperatura", hours=6)
```
