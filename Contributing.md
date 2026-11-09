# Contributing

## Cómo contribuir

1. Fork el repo
2. Crea branch: `git checkout -b feat/mi-feature`
3. Implementa
4. Agrega tests (o al menos `python -c "import main"`)
5. CI debe pasar (GitHub Actions)
6. Crea PR

## Agregar un MCP nuevo

1. Crea `mcps/mi-mcp/`
2. `main.py` con FastMCP:

```python
from fastmcp import FastMCP
mcp = FastMCP("MiMCP")

@mcp.tool()
async def mi_tool(param: str):
    """Descripción clara."""
    return {"result": param}

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

3. `pyproject.toml`
4. Tests en `tests/`
5. CI job en `.github/workflows/ci.yml`
6. Doc en `WIKI.md` o README

## Estilo

- Python 3.10+
- Type hints
- Docstrings claros
- Sin dependencias innecesarias

## Reportar bugs

GitHub Issues: https://github.com/CRISTOP-bot/mcps-ai/issues

Incluye:
- SO y versión Python
- MCP afectado
- Comando exacto que falla
- Error completo
