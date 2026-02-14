# Troubleshooting

Common issues and solutions when working with rust-chess.

## Build Issues

### `error: edition 2024 is not yet stable`

You need Rust 1.82+. Update with:

```bash
rustup update stable
```

### Slow first build

The first build compiles all dependencies (~140 crates). Subsequent builds are incremental and much faster. Release builds with LTO take longer but produce smaller binaries.

## Runtime Issues

### Port already in use

```
Error: Address already in use (os error 98)
```

Another process is using port 8082. Either stop it or use a different port:

```bash
PORT=9000 cargo run
```

### AI move times out

Increase the timeout:

```bash
CHESS_AI_TIMEOUT=15000 cargo run
```

Or use a lower difficulty level. `godlike` (depth 8) can take several seconds on complex positions.

## Docker Issues

### Image build fails on Apple Silicon

The Dockerfile targets `x86_64-unknown-linux-musl`. For ARM/Apple Silicon, build with:

```bash
docker build --platform linux/amd64 -t rust-chess .
```

Or modify the Dockerfile target to `aarch64-unknown-linux-musl`.

### Health check fails in container

The container needs a few seconds to start. Docker's `HEALTHCHECK` has a `--start-period=5s` to account for this. If it still fails, check:

```bash
docker logs <container-id>
```

## API Issues

### CORS errors from browser

The server allows all origins by default. If you still see CORS errors, ensure you're hitting the correct port and the server is running.

### `GAME_NOT_FOUND` after restart

Game state is in-memory. Restarting the server (or container) clears all games. This is by design — the API is stateless between restarts.

