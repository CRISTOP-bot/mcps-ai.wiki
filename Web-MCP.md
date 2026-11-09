# Web MCP

Búsqueda web y fetch de páginas sin API key.

## Tools disponibles (4)

| Tool | Qué hace |
|------|----------|
| `web_search` | Buscar en Bing (sin API key) |
| `web_fetch` | Descargar página y extraer texto |
| `web_news` | Buscar noticias + clima |
| `web_weather` | Clima para una ciudad (wttr.in) |

## Ejemplo

```python
web_search("latest AI news 2026", max_results=5)
web_fetch("https://example.com", max_chars=10000)
web_weather("Madrid")
```

## Notas

- Bing funciona mejor que DuckDuckGo para scraping
- `web_fetch` extrae texto plano (quita HTML)
- `web_weather` usa wttr.in (gratis, sin key)
