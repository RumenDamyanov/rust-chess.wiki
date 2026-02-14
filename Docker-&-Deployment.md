# Docker & Deployment

rust-chess produces a tiny, production-ready Docker image based on `scratch`.

## Building the Image

```bash
docker build -t rust-chess .
```

The multi-stage Dockerfile:

1. **Builder stage** — `rust:alpine` with musl target, compiles a fully static binary
2. **Runtime stage** — `scratch` (empty image), copies only the binary

Result: **~3 MB** image with zero runtime dependencies.

## Running

```bash
# Default settings (port 8082)
docker run -p 8082:8082 rust-chess

# Custom port
docker run -e PORT=9000 -p 9000:9000 rust-chess

# Custom AI settings
docker run -e CHESS_AI_DEFAULT_DIFFICULTY=hard -e CHESS_AI_TIMEOUT=10000 -p 8082:8082 rust-chess
```

## Health Check

The binary includes a built-in `--health-check` flag (no curl/wget needed in the scratch image):

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD ["/rust-chess", "--health-check"]
```

## Docker Compose

```yaml
services:
  rust-chess:
    build: .
    ports:
      - "8082:8082"
    environment:
      - PORT=8082
      - CHESS_AI_DEFAULT_DIFFICULTY=medium
    restart: unless-stopped
```

## Image Size Check

```bash
docker image inspect rust-chess --format '{{.Size}}' | awk '{printf "%.2f MB\n", $1/1048576}'
```

CI enforces a 10 MB limit on the image size.

## Production Considerations

- The binary is statically linked (musl libc) — runs on any Linux host or container
- No shell, no package manager, no attack surface in the `scratch` image
- Configure `CHESS_AI_TIMEOUT` to prevent AI from consuming excessive CPU
- Use a reverse proxy (nginx, Caddy, etc.) for TLS termination in production
- Game state is in-memory — restarts clear all games
