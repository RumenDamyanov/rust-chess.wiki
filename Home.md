# rust-chess Wiki

Welcome to the documentation for **rust-chess** — a high-performance chess engine and REST API written in Rust.

## 📖 Table of Contents

### Getting Started

- [Quick Start](Quick-Start) — Build, run, and play in 5 minutes
- [Configuration](Configuration) — Environment variables and server settings
- [Docker & Deployment](Docker) — Container builds and production deployment

### Reference

- [API Reference](API-Reference) — All 14 REST endpoints with examples
- [Architecture](Architecture) — Project structure, design decisions, and internals

### Development

- [Development Guide](Development) — Building, testing, linting, and contributing

### Help

- [FAQ](FAQ) — Frequently asked questions
- [Troubleshooting](Troubleshooting) — Common issues and solutions

## 🚀 Quick Links

| I want to… | Go to |
|---|---|
| Get running fast | [Quick Start](Quick-Start) |
| See all API endpoints | [API Reference](API-Reference) |
| Run with Docker | [Docker & Deployment](Docker) |
| Understand the codebase | [Architecture](Architecture) |
| Contribute | [Development Guide](Development) |

## 📊 Project Overview

```
src/
├── main.rs           # Entry point, CLI flags, server startup
├── config.rs         # Environment variable configuration
├── engine/           # Core chess engine (bitboards, move gen, game logic)
├── ai/               # AI engines (Random, Minimax with alpha-beta)
└── api/              # REST API (Axum router, handlers, models, errors)
```

## 🔗 Related Projects

- [go-chess](https://github.com/RumenDamyanov/go-chess) — Go chess engine & API
- [npm-chess](https://github.com/RumenDamyanov/npm-chess) — TypeScript chess library
- [react-chess](https://github.com/RumenDamyanov/react-chess) — React chess UI
- [js-chess](https://github.com/RumenDamyanov/js-chess) — JavaScript chess frontend

