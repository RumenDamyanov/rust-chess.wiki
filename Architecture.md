# Architecture

Overview of the rust-chess codebase structure, design decisions, and internals.

## Project Structure

```
src/
├── main.rs              # Entry point: CLI flags (--health-check), tracing, server startup
├── lib.rs               # Crate root: module declarations
├── config.rs            # Environment variable configuration
├── engine/
│   ├── mod.rs           # Module re-exports
│   ├── types.rs         # Core types: Color, PieceType, Square, Bitboard, Move, MoveFlags
│   ├── zobrist.rs       # Zobrist hashing (deterministic PRNG, OnceLock singleton)
│   ├── board.rs         # Position: bitboard arrays, make/undo, FEN, attack detection
│   ├── attacks.rs       # Magic bitboard attack tables (runtime-computed magics)
│   ├── movegen.rs       # Legal move generation (pseudo-legal + legality filter)
│   ├── game.rs          # Game controller: history, undo, status detection, draw rules
│   ├── san.rs           # SAN generation & parsing with disambiguation
│   └── pgn.rs           # PGN export with Seven Tag Roster
├── ai/
│   ├── mod.rs           # Module re-exports
│   ├── evaluation.rs    # Material + piece-square tables + bishop pair evaluation
│   └── engine.rs        # AiEngine trait, RandomAi, MinimaxAi (negamax + alpha-beta)
└── api/
    ├── mod.rs           # Module declarations
    ├── router.rs        # Axum router with all routes and CORS middleware
    ├── handlers.rs      # 14 request handler functions
    ├── models.rs        # Request/response JSON models + conversion helpers
    ├── errors.rs        # Structured API error handling with HTTP status mapping
    └── state.rs         # Shared state: Arc<RwLock<HashMap<String, Game>>>
```

## Design Decisions

### Magic Bitboards

Board state uses 12 bitboards (one per piece type per color) stored as `u64`. Sliding piece attacks (bishop, rook, queen) use **magic bitboard** lookup tables with runtime-computed magic numbers, giving O(1) attack generation.

Key files: `types.rs` (Bitboard type), `attacks.rs` (magic computation), `board.rs` (Position).

### LERF Square Mapping

Squares use **Little-Endian Rank-File** mapping: a1 = 0, b1 = 1, …, h8 = 63. This provides cache-friendly sequential access for bitboard operations.

### Zobrist Hashing

Position hashing uses Zobrist keys — random 64-bit values XORed incrementally on every make/undo move. This enables O(1) threefold repetition detection by comparing hash values in the move history.

Computed once via `OnceLock` singleton with a deterministic PRNG seed.

### AI Search

The Minimax AI uses **negamax with alpha-beta pruning**:

- **MVV-LVA move ordering** — captures sorted by Most Valuable Victim / Least Valuable Attacker, dramatically improving pruning efficiency
- **Piece-square tables** — positional bonuses beyond raw material count
- **Bishop pair bonus** — 30 centipawn bonus when both bishops are present
- **Time budget** — checks every 4096 nodes to stay within time limits

### API Design

Built on **Axum** (Tokio-based async web framework):

- Shared game state via `Arc<RwLock<HashMap<String, Game>>>`
- Structured error responses with error codes and HTTP status mapping
- CORS configured for any origin (frontend integration)
- `tracing`-based structured logging

Endpoint paths and JSON schemas align with [go-chess](https://github.com/RumenDamyanov/go-chess) and [npm-chess](https://github.com/RumenDamyanov/npm-chess) for API compatibility.

## Performance Characteristics

| Metric | Value |
|---|---|
| Move generation | O(1) sliding attacks via magic bitboards |
| Position hashing | O(1) incremental Zobrist XOR |
| AI pruning | ~90% node reduction at depth 5 |
| Position size | ~200 bytes (stack-allocated) |
| Binary size | ~2.5 MB (release + LTO + strip) |
| Docker image | ~3 MB (scratch-based) |
