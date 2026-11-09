# Gmail MCP

Gestión de Gmail vía OAuth2 (Google API).

## Setup OAuth2

### 1. Google Cloud Console

1. Ve a https://console.cloud.google.com/
2. Crea un proyecto
3. Habilita **Gmail API**
4. Crea credenciales OAuth 2.0 (Desktop app)
5. Descarga como `credentials.json`

### 2. Configura

```bash
cd mcps/gmail-mcp
cp .env.example .env
# Editar .env
```

### 3. Autenticar

```bash
python gmail_auth.py
# Abre navegador → autoriza → genera token.json
```

### 4. Usar

Ejecuta `uv run python main.py` o usa desde un agente.

## Tools disponibles (19)

| Tool | Qué hace |
|------|----------|
| `gmail_profile` | Perfil del usuario |
| `gmail_list_emails` | Listar emails (filtros por label) |
| `gmail_read_email` | Leer email completo |
| `gmail_send_email` | Enviar email (texto/HTML) |
| `gmail_reply` | Responder a un email |
| `gmail_forward` | Reenviar email |
| `gmail_search` | Buscar (sintaxis Gmail) |
| `gmail_list_labels` | Listar etiquetas |
| `gmail_create_label` | Crear etiqueta |
| `gmail_add_label` | Agregar etiqueta a email |
| `gmail_mark_read` | Marcar leído |
| `gmail_mark_unread` | Marcar no leído |
| `gmail_delete_email` | Mover a papelera |
| `gmail_archive` | Archivar |
| `gmail_star` | Destacar |
| `gmail_unstar` | Quitar destacado |
| `gmail_get_thread` | Ver conversación completa |
| `gmail_get_unread` | Obtener no leídos |
| `gmail_unread_count` | Contar no leídos |

## Sintaxis de búsqueda Gmail

```
from:john@example.com
to:me
subject:meeting
is:unread
is:starred
is:important
label:work
has:attachment
after:2026/01/01
before:2026/12/31
newer_than:7d
older_than:30d
```

## Ejemplo

```python
gmail_search("from:boss is:unread after:2026/11/01", max_results=5)
gmail_send_email(
    to="amigo@example.com",
    subject="Reunión",
    body="Mañana a las 10:00",
    html=False
)
```
