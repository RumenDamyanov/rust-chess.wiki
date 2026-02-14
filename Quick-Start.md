# Quick Start

Get **rust-chess** running in under 5 minutes.

## Prerequisites

- [Rust](https://rustup.rs/) 1.82+ (stable)

## Install & Run

```bash
git clone https://github.com/RumenDamyanov/rust-chess.git
cd rust-chess
cargo run
```

The server starts on `http://localhost:8082`.

## Verify

```bash
curl http://localhost:8082/health
```

```json
{
  "status": "ok",
  "version": "0.1.0",
  "language": "rust",
  "engine": "rust-chess",
  "uptime": 5
}
```

## Play a Game

### 1. Create a game

```bash
GAME=$(curl -s -X POST http://localhost:8082/api/games \
  -H "Content-Type: application/json" \
  -d '{"whitePlayer":"Alice","blackPlayer":"Bob"}')
ID=$(echo $GAME | jq -r '.id')
echo "Game ID: $ID"
```

### 2. Make a move

```bash
curl -s -X POST "http://localhost:8082/api/games/$ID/moves" \
  -H "Content-Type: application/json" \
  -d '{"from":"e2","to":"e4"}' | jq '.lastMove'
```

### 3. Ask the AI to respond

```bash
curl -s -X POST "http://localhost:8082/api/games/$ID/ai-move" \
  -H "Content-Type: application/json" \
  -d '{"difficulty":"medium"}' | jq '{move: .move, thinkingTime: .thinkingTime}'
```

### 4. Get position analysis

```bash
curl -s "http://localhost:8082/api/games/$ID/analysis?depth=5" | jq '{eval: .evaluation, bestMove: .bestMove}'
```

### 5. Export PGN

```bash
curl -s "http://localhost:8082/api/games/$ID/pgn"
```

## Using Docker

```bash
docker build -t rust-chess .
docker run -p 8082:8082 rust-chess
```

The image is ~3 MB (scratch-based, static binary).

## Next Steps

- [API Reference](API-Reference) — Full endpoint documentation
- [Configuration](Configuration) — Customize port, AI settings
- [Docker & Deployment](Docker) — Production deployment
