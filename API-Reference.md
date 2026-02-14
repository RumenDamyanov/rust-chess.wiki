# API Reference

rust-chess exposes 14 REST endpoints on `http://localhost:8082` by default. All requests and responses use JSON (`Content-Type: application/json`).

## Endpoints Overview

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Health check |
| `POST` | `/api/games` | Create a new game |
| `GET` | `/api/games` | List all games |
| `GET` | `/api/games/{id}` | Get game state |
| `DELETE` | `/api/games/{id}` | Delete a game |
| `POST` | `/api/games/{id}/moves` | Make a move |
| `GET` | `/api/games/{id}/moves` | Get move history |
| `POST` | `/api/games/{id}/undo` | Undo last move |
| `POST` | `/api/games/{id}/ai-move` | AI makes a move |
| `POST` | `/api/games/{id}/ai-hint` | Get AI hint (no side effects) |
| `GET` | `/api/games/{id}/legal-moves` | List legal moves |
| `POST` | `/api/games/{id}/fen` | Load position from FEN |
| `GET` | `/api/games/{id}/pgn` | Export game as PGN |
| `GET` | `/api/games/{id}/analysis` | Position analysis |

---

## Health Check

```
GET /health
```

**Response:**

```json
{
  "status": "ok",
  "version": "0.1.0",
  "language": "rust",
  "engine": "rust-chess",
  "uptime": 42
}
```

---

## Create Game

```
POST /api/games
```

**Request body:**

```json
{
  "whitePlayer": "Alice",
  "blackPlayer": "Bob"
}
```

**Response** — full game state including board (8×8 array, rank 8 → rank 1).

---

## List Games

```
GET /api/games
GET /api/games?status=active&page=1&limit=10
```

**Query parameters:**

| Parameter | Default | Description |
|---|---|---|
| `status` | all | Filter: `active`, `checkmate`, `draw`, `stalemate` |
| `page` | `1` | Page number |
| `limit` | `10` | Results per page |

---

## Get Game

```
GET /api/games/{id}
```

Returns full game state: board, turn, status, move history, captured pieces.

**Board format:** 8×8 JSON array (rank 8 first → rank 1 last). Uppercase = White, lowercase = Black, `null` = empty.

---

## Delete Game

```
DELETE /api/games/{id}
```

---

## Make a Move

```
POST /api/games/{id}/moves
```

Supports two formats:

**Coordinate notation:**

```json
{
  "from": "e2",
  "to": "e4"
}
```

**SAN notation:**

```json
{
  "san": "Nf3"
}
```

**Pawn promotion** — add the `promotion` field:

```json
{
  "from": "e7",
  "to": "e8",
  "promotion": "queen"
}
```

Promotion values: `queen`, `rook`, `bishop`, `knight`.

---

## Move History

```
GET /api/games/{id}/moves
```

Returns array of all moves played (SAN notation, from/to squares).

---

## Undo Move

```
POST /api/games/{id}/undo
```

Undoes the last move. Returns the updated game state.

---

## AI Move

```
POST /api/games/{id}/ai-move
```

**Request body:**

```json
{
  "difficulty": "medium"
}
```

**Difficulty levels:**

| Level | Search Depth | Description |
|---|---|---|
| `harmless` | — | Random legal move |
| `easy` | 1 | Depth 1 search |
| `medium` | 3 | Depth 3 (default) |
| `hard` | 5 | Depth 5 |
| `expert` | 6 | Depth 6 |
| `godlike` | 8 | Depth 8 (strongest) |

**Response** includes `move`, `thinkingTime`, and updated game state.

---

## AI Hint

```
POST /api/games/{id}/ai-hint
```

Same request format as AI Move, but **does not modify** the game. Returns the suggested move.

---

## Legal Moves

```
GET /api/games/{id}/legal-moves
GET /api/games/{id}/legal-moves?from=e2
```

**Query parameters:**

| Parameter | Description |
|---|---|
| `from` | Filter moves from a specific square (e.g. `e2`) |

Returns array of legal moves with from/to squares and flags.

---

## Load FEN

```
POST /api/games/{id}/fen
```

**Request body:**

```json
{
  "fen": "rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR b KQkq e3 0 1"
}
```

Replaces the current position with the given FEN string.

---

## Export PGN

```
GET /api/games/{id}/pgn
```

Returns the game in PGN format (`Content-Type: text/plain`).

---

## Position Analysis

```
GET /api/games/{id}/analysis
GET /api/games/{id}/analysis?depth=5
```

**Query parameters:**

| Parameter | Default | Description |
|---|---|---|
| `depth` | `5` | Search depth for analysis |

**Response:**

```json
{
  "evaluation": 0.35,
  "bestMove": "Nf3",
  "depth": 5
}
```

Evaluation is in pawns from the current side's perspective (positive = advantage).

---

## Error Responses

All errors return structured JSON:

```json
{
  "error": {
    "code": "INVALID_MOVE",
    "message": "Move e2e5 is not legal in the current position"
  }
}
```

**Error codes:**

| Code | HTTP Status | Description |
|---|---|---|
| `GAME_NOT_FOUND` | 404 | Game ID does not exist |
| `INVALID_MOVE` | 400 | Move is not legal |
| `INVALID_FEN` | 400 | FEN string is malformed |
| `GAME_OVER` | 400 | Game has already ended |
| `NOTHING_TO_UNDO` | 400 | No moves to undo |
| `INVALID_SQUARE` | 400 | Square notation is invalid |
| `INTERNAL_ERROR` | 500 | Unexpected server error |
