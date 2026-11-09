# GitHub MCP

Interacción con la API REST de GitHub (v3): repos, issues, PRs, búsqueda, releases y gists.

## Auth

**Opción A:** `GITHUB_TOKEN` (Personal Access Token con scopes `repo`, `gist`)
**Opción B:** si no está, el MCP intenta `gh auth token` automáticamente.

```bash
cd mcps/github-mcp
cp .env.example .env
# Editar: GITHUB_TOKEN=ghp_...
```

## Tools (16)

| Tool | Qué hace |
|------|----------|
| `gh_repo_info` | Metadata completa del repo |
| `gh_list_repos` | Repos de un user/org |
| `gh_get_file` | Archivo decodificado (o listado de dir) |
| `gh_list_issues` | Issues (sin PRs) |
| `gh_get_issue` | Issue completo |
| `gh_create_issue` | Crear issue |
| `gh_comment_issue` | Comentar issue/PR |
| `gh_list_prs` | PRs |
| `gh_get_pr` | PR completo |
| `gh_create_pr` | Abrir PR |
| `gh_merge_pr` | Merge (merge/squash/rebase) |
| `gh_search_repos` | Buscar repos |
| `gh_search_issues` | Buscar issues+PRs |
| `gh_list_releases` | Releases |
| `gh_create_gist` | Crear gist |
| `gh_list_gists` | Listar gists |

## Ejemplos

```python
gh_list_issues("CRISTOP-bot", "mcps-ai", state="open")
gh_search_repos("FastMCP MCP servers", limit=5)
```
