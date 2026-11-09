# System MCP

Información de la máquina (CPU, RAM, disco, red, procesos, temperatura, batería).

## Compatibilidad

- **Linux** (Ubuntu, Debian, Fedora, Arch...)
- **macOS** (10.15+)
- **Windows** (básico)

## Tools disponibles (18)

| Tool | Qué hace |
|------|----------|
| `sys_info` | Hostname, OS, kernel, arch, uptime, CPU, RAM |
| `sys_processes` | Listar procesos |
| `sys_top` | Top procesos por CPU |
| `sys_cpu` | Uso de CPU |
| `sys_memory` | Uso de RAM |
| `sys_disk` | Espacio en disco |
| `sys_network` | Interfaces y IPs |
| `sys_ports` | Puertos abiertos |
| `sys_kill_process` | Matar proceso por PID |
| `sys_kill_by_name` | Matar por nombre |
| `sys_env_vars` | Variables de entorno (maska secrets) |
| `sys_logs` | Leer logs |
| `sys_services` | Servicios corriendo |
| `sys_services_failed` | Servicios fallidos |
| `sys_who` | Usuarios logueados |
| `sys_uptime` | Tiempo de actividad |
| `sys_temperature` | Temperatura |
| `sys_battery` | Estado de batería |

## Linux vs macOS

| Métrica | Linux | macOS |
|---------|-------|-------|
| CPU | `lscpu` | `sysctl` |
| RAM | `free -h` | `vm_stat` |
| Red | `ip addr` | `ifconfig` |
| Puertos | `ss -tuln` | `lsof -iTCP` |
| Servicios | `systemctl` | `launchctl` |
| Batería | `upower` | `pmset -g batt` |
| Temperatura | `sensors` | `powermetrics` |

## Ejemplo

```python
sys_info()
sys_processes("python", limit=10)
sys_memory()
sys_disk()
```
