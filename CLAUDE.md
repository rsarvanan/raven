# Raven — Claude Code Guide

## What is this

Raven is a Rust library for building LLM-powered agents. Single crate, no workspace.

## Build and test

```bash
cargo test              # run all tests
cargo clippy -- -D warnings  # lint
cargo fmt --check       # format check
cargo run --example chat     # interactive demo (needs OPENAI_BASE_URL or ANTHROPIC_API_KEY)
```

Note: if `RUSTUP_TOOLCHAIN` is set to an old version, prefix commands with `RUSTUP_TOOLCHAIN=stable`.

## Architecture

```
src/
├── types.rs          — Core types: Message, Content, CompletionRequest/Response
├── provider.rs       — Provider trait, StreamEvent, ProviderError, MockProvider
├── providers/
│   ├── anthropic.rs  — Anthropic Messages API (reqwest, manual SSE)
│   ├── ollama.rs     — Ollama via OpenAI-compat endpoint
│   ├── openai.rs     — Any OpenAI-compatible API (async-openai)
│   └── openai_compat.rs — Shared wire format mapping (used by ollama + openai)
├── tool.rs           — Tool trait, ToolError, ToolRegistry
├── agent.rs          — run_agent_loop() — request → tool call → dispatch → repeat
├── conversation.rs   — Multi-turn history, token estimation, truncation
└── store.rs          — Store trait, InMemoryStore
```

## Conventions

- TDD: write tests first, then implementation
- All public types: `Debug + Clone + PartialEq + Serialize + Deserialize + Send + Sync`
- Providers map to/from buckler-native types — never expose wire format to callers
- Tool results are separate `Role::Tool` messages (one per tool call, not bundled)
- No comments unless the why is non-obvious
- `cargo fmt` and `cargo clippy -- -D warnings` must pass

## Decision records

Design decisions are in `docs/decisions/` as ADRs. When making a significant design choice, add one:

```
docs/decisions/YYYY-MM-DD-short-name.md
```

Frontmatter:
```yaml
---
status: accepted
date: YYYY-MM-DD
description: one-line capturing what and why
authors: [rsarvanan]
---
```

## Testing

- Unit tests in `tests/` (one file per module)
- Provider tests use `wiremock` for HTTP mocking
- Agent tests use `ScriptedProvider` (returns canned responses in order)
- `MockProvider` for simple cases (always returns the same response)

## Adding a new provider

1. Create `src/providers/<name>.rs`
2. Implement `Provider` trait (complete + stream)
3. Map between raven types and the provider's wire format
4. Add to `src/providers/mod.rs`
5. Add tests in `tests/<name>_test.rs` with wiremock
6. Add a decision record in `docs/decisions/`
