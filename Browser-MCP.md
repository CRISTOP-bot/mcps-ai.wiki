# Browser MCP

Control de Chrome/Chromium vía Playwright.

## Setup

```bash
cd mcps/browser-mcp
uv sync
uv run playwright install chromium
```

## Tools disponibles (17)

| Tool | Qué hace |
|------|----------|
| `browser_navigate` | Ir a URL |
| `browser_click` | Clickear elemento |
| `browser_fill` | Llenar input |
| `browser_type` | Escribir con delay humano |
| `browser_press` | Presionar tecla |
| `browser_get_text` | Obtener texto de elemento |
| `browser_get_html` | Obtener HTML |
| `browser_screenshot` | Captura (base64) |
| `browser_evaluate` | Ejecutar JavaScript |
| `browser_wait` | Esperar elemento |
| `browser_select` | Seleccionar en `<select>` |
| `browser_scroll` | Scroll |
| `browser_back` | Atrás |
| `browser_forward` | Adelante |
| `browser_reload` | Recargar |
| `browser_get_links` | Extraer enlaces |
| `browser_close` | Cerrar navegador |

## Ejemplo

```python
browser_navigate("https://example.com")
browser_fill("#search", "hola")
browser_press("Enter")
browser_screenshot()
browser_evaluate("return document.title")
```

## Heaviline de headless

```python
browser_navigate(url)
screenshot = browser_screenshot(full_page=True)
print(screenshot['screenshot_base64'])
```
