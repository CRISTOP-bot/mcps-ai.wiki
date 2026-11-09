# Notion MCP

Notion API con integración interna: búsqueda, páginas, bases de datos, bloques y usuarios.

## Setup

1. Crea una integración en https://www.notion.so/my-integrations
2. Copia el **Internal Integration Secret** (ntn_... o secret_...)
3. En Notion, comparte las páginas/bases que usará la integración: **··· → Connections → Add connections**

```bash
cd mcps/notion-mcp
cp .env.example .env
# Editar: NOTION_API_KEY=ntn_...
```

## Tools (11)

| Tool | Qué hace |
|------|----------|
| `notion_search` | Buscar en páginas/bases compartidas |
| `notion_get_page` | Ver página (título, url, estado) |
| `notion_create_page` | Crear página (en página o DB; detecta la propiedad título) |
| `notion_archive_page` | Archivar página |
| `notion_get_database` | Info de base de datos |
| `notion_query_database` | Consultar DB (filtro JSON opcional) |
| `notion_list_block_children` | Bloques hijos (texto plano) |
| `notion_append_text` | Añadir párrafo |
| `notion_get_block` | Ver bloque |
| `notion_list_users` | Usuarios del workspace |
| `notion_whoami` | Identidad del bot |

## Ejemplo

```python
notion_search("roadmap")
notion_query_database("<db-id>", limit=10)
```
