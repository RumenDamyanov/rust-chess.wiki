# Development Guide

How to build, test, lint, and contribute to rust-chess.

## Prerequisites

- [Rust](https://rustup.rs/) 1.82+ (stable, edition 2024)
- [Docker](https://docs.docker.com/get-docker/) (optional, for container builds)

## Building

```bash
make build          # Debug build
make release        # Optimized release build (LTO + strip)
```

## Testing

```bash
make test           # Run all unit tests
make test-verbose   # Tests with output
cargo test --release --test perft   # Perft integration tests (release mode)
```

The project has 236 tests (219 unit + 17 perft) with ~89% code coverage.

## Linting & Formatting

```bash
make fmt            # Format code with rustfmt
make lint           # Run clippy with -D warnings
make check          # fmt + lint + test (pre-commit check)
```

CI enforces zero warnings on both `cargo fmt --check` and `cargo clippy -D warnings`.

## Coverage

```bash
make coverage       # Requires cargo-tarpaulin
```

Generates an HTML coverage report. Target is ≥85%.

## Security Audit

```bash
make audit          # Requires cargo-audit
```

Checks dependencies for known vulnerabilities.

## Project Conventions

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add bishop pair evaluation bonus
fix: correct en passant capture in FEN export
test: add perft depth 5 for position 4
ci: optimize workflow, use pre-compiled tools
docs: update API reference with analysis endpoint
chore: bump dependencies
```

### Code Style

- `cargo fmt` for formatting (default rustfmt config)
- `cargo clippy -D warnings` for linting (zero warnings policy)
- Public items should have doc comments (`///`)
- Tests go in `#[cfg(test)] mod tests` at the bottom of each file

### Pull Requests

1. Branch from `master`
2. Run `make check` before pushing
3. All CI checks must pass (fmt, clippy, tests, perft, coverage, audit, Docker)
4. Keep PRs focused — one feature or fix per PR
