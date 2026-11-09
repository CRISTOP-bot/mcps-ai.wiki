# Telegram MCP

Agente de IA controlable via Telegram desde cualquier lugar.

## Características

- Worker 24/7 con long polling
- 11 modelos de respaldo gratuitos con auto-cambio
- Texto plano (sin markdown)
- Progreso en tiempo real: comandos, archivos, output
- Screen lock desactivado
- Linger habilitado (corre sin sesión gráfica)
- SQLite para persistencia

## Comandos del bot

```
/start        Iniciar
/help         Ayuda
/status       Estado del sistema
/new          Nueva sesión
/cancel       Cancelar tarea
/mc           Comandos de Minecraft
/ls [ruta]    Listar archivos
/cat <file>   Leer archivo
/run <cmd>    Ejecutar comando
/git [cmd]    Operaciones Git
/search <q>   Buscar en archivos
/tree [ruta]  Árbol de directorios
/pwd          Directorio actual
/models       Modelos disponibles
/install <pkg> Instalar paquete
```

## Configuración

```bash
cd mcps/telegram-mcp
cp .env.example .env
# Editar .env con tus valores
```

## Arquitectura

```
Telegram → @orqelis_bot → Worker → OpenCode Server → Modelo (DeepSeek)
                                        ↓
                                   SQLite (sessions, tasks)
```

## Modelos de respaldo (en orden)

1. deepseek-v4.1-flash-free
2. glm-5.3-flash-free
3. iceman-free
4. inkling-2-small-free
5. crouton-alpha-free
6. flint-40b-free
7. nemotron-3.5-super-vl-free
8. beam-free
9. mimo-v2.6-flash-free
10. nemotron-3.5-lightning-free
11. big-pickle

Cuando un modelo agota su cuota gratuita, se cambia automáticamente al siguiente.
