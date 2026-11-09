# Filesystem MCP

Operaciones de archivos confinadas a `$HOME` y `/tmp`.

## Tools disponibles (14)

| Tool | Qué hace |
|------|----------|
| `fs_read_file` | Leer archivo (máx 50KB) |
| `fs_write_file` | Escribir/append (crea dirs) |
| `fs_list_dir` | Listar directorio |
| `fs_search_files` | Buscar por nombre (glob/recursivo) |
| `fs_search_content` | Buscar texto en archivos (grep) |
| `fs_grep` | Buscar regex en archivos |
| `fs_tree` | Árbol de directorios |
| `fs_hash` | sha256/md5/sha1 |
| `fs_copy` | Copiar archivo/directorio |
| `fs_move_file` | Mover/renombrar |
| `fs_delete_file` | Borrar archivo o dir vacío |
| `fs_chmod` | Cambiar permisos |
| `fs_disk_usage` | Espacio libre en disco |
| `fs_file_info` | Metadata completa |

## Seguridad

- Solo `$HOME` y `/tmp`
- No se puede acceder a rutas del sistema (ej: `/etc`, `/var`)
- Se valida cada path contra whitelist
- Archivos grandes limitados a 50KB en read

## Ejemplo

```python
fs_read_file("/home/usuario/documento.txt")
fs_search_content("/home/usuario", "TODO", "*.py", max_results=10)
fs_tree("/home/usuario/proyectos", max_depth=2)
```
