# Spotify MCP

Control de Spotify: búsqueda, reproducción, volumen, colas, playlists y dispositivos.

## Setup (OAuth Authorization Code + Refresh Token)

1. Crea una app en https://developer.spotify.com/dashboard
2. Redirect URI: `http://localhost` (o tu propia)
3. Scopes: `user-read-playback-state`, `user-modify-playback-state`, `user-read-currently-playing`, `user-library-read`, `playlist-modify-public`, `playlist-modify-private`, `playlist-read-private`, `user-read-playback-position`
4. Obtén el refresh token siguiendo la [guía oficial](https://developer.spotify.com/documentation/web-api/tutorials/code-flow)

```bash
cd mcps/spotify-mcp
cp .env.example .env
# Editar:
SPOTIFY_CLIENT_ID=...
SPOTIFY_CLIENT_SECRET=...
SPOTIFY_REFRESH_TOKEN=...
```

## Tools (14)

| Tool | Qué hace |
|------|----------|
| `spotify_search` | Buscar track/artist/album/playlist |
| `spotify_now_playing` | Reproducción actual |
| `spotify_play` | Reproducir/resumir |
| `spotify_pause` | Pausar |
| `spotify_next` / `spotify_previous` | Skip |
| `spotify_set_volume` | Volumen 0-100 |
| `spotify_queue` | Encolar track |
| `spotify_list_playlists` | Mis playlists |
| `spotify_playlist_tracks` | Tracks de una playlist |
| `spotify_create_playlist` | Crear playlist |
| `spotify_list_devices` | Dispositivos disponibles |
| `spotify_saved_tracks` | Canciones guardadas |
| `spotify_transfer_playback` | Mover reproducción a otro dispositivo |

## Ejemplo

```python
spotify_search("bad bunny", search_type="track", limit=3)
spotify_play(context_uri="spotify:track:...")
```
