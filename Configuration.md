# Configuration

rust-chess is configured via environment variables.

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `PORT` | `8082` | Server listen port |
| `HOST` | `0.0.0.0` | Bind address |
| `CHESS_AI_TIMEOUT` | `5000` | AI move timeout in milliseconds |
| `CHESS_AI_DEFAULT_DIFFICULTY` | `medium` | Default difficulty when not specified |

## Examples

### Custom port and host

```bash
PORT=9000 HOST=127.0.0.1 cargo run
```

### Stronger AI by default

```bash
CHESS_AI_DEFAULT_DIFFICULTY=hard CHESS_AI_TIMEOUT=10000 cargo run
```

### Docker with custom settings

```bash
docker run -e PORT=9000 -e CHESS_AI_DEFAULT_DIFFICULTY=expert -p 9000:9000 rust-chess
```

## AI Difficulty Levels

| Level | Search Depth | Style |
|---|---|---|
| `harmless` | — | Random legal move |
| `easy` | 1 | One-move lookahead |
| `medium` | 3 | Decent tactical play |
| `hard` | 5 | Strong tactical + positional |
| `expert` | 6 | Very strong |
| `godlike` | 8 | Maximum strength |

Higher depths increase thinking time exponentially. The timeout setting prevents the AI from blocking too long.
