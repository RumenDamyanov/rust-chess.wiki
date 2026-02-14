# FAQ

## General

**What is rust-chess?**

A chess engine and REST API server written in Rust. It provides complete chess rule implementation, AI opponents, and a JSON API — all in a single static binary.

**How does it relate to go-chess and npm-chess?**

They are sibling projects in the same chess platform family. All three share the same API endpoint design and JSON schemas, implemented in different languages (Rust, Go, TypeScript). They run on different default ports (8082, 8080, 8081).

**What Rust edition does it use?**

Edition 2024, requiring Rust 1.82+.

## Chess Engine

**What board representation does it use?**

Magic bitboards — 12 `u64` values (one per piece type per color) with runtime-computed magic numbers for O(1) sliding piece attack lookups.

**What rules are implemented?**

All standard chess rules: legal move generation, castling (kingside/queenside), en passant, pawn promotion (queen/rook/bishop/knight), check/checkmate/stalemate, 50-move rule, threefold repetition, insufficient material draws.

**What notation formats are supported?**

- **FEN** — import/export positions
- **SAN** — Standard Algebraic Notation for moves (with full disambiguation)
- **PGN** — Portable Game Notation export with Seven Tag Roster
- **Coordinate** — from/to square pairs (e.g. `e2e4`)

## AI

**How strong is the AI?**

At `godlike` (depth 8), it plays solid tactical chess. It won't beat a dedicated engine like Stockfish, but it provides a good challenge for most players. The alpha-beta pruning with MVV-LVA ordering typically prunes ~90% of nodes at depth 5.

**Can I set a time limit for AI moves?**

Yes — set the `CHESS_AI_TIMEOUT` environment variable (in milliseconds, default 5000). The engine checks the time budget every 4096 nodes.

## API

**What format does the board use in JSON?**

An 8×8 array, ordered rank 8 (top) to rank 1 (bottom). Uppercase letters = White pieces, lowercase = Black, `null` = empty square. For example, `"R"` = white rook, `"p"` = black pawn.

**Can I use SAN notation for moves?**

Yes — send `{"san": "Nf3"}` instead of `{"from": "g1", "to": "f3"}` to the move endpoint.

## Docker

**Why is the image so small?**

Multi-stage build: compile with `rust:alpine` targeting musl (static binary), then copy to `scratch` (empty base). No OS, no shell, no package manager — just the binary.

**How does the health check work without curl?**

The binary accepts a `--health-check` flag that sends an HTTP request to itself and exits with code 0/1. Docker's `HEALTHCHECK` instruction uses this directly.
