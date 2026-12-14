# Raven — Agent Guide

This file guides any LLM agent (Claude, Codex, Copilot, etc.) working in this repo.

## Project

- **Name:** Raven
- **Language:** Rust (edition 2021)
- **Type:** Library crate (not a binary)
- **Purpose:** Lightweight agent harness for LLMs — unified provider trait, tool registry, agent loop, conversation management

## Commands

```bash
cargo test                        # all tests (~140)
cargo clippy -- -D warnings       # lint (must be clean)
cargo fmt                         # format
cargo run --example chat          # interactive demo
cargo run --example oneshot       # one-shot demo
```

## Module map

| Module | File | Responsibility |
|---|---|---|
| types | `src/types.rs` | Message, Content, Role, CompletionRequest/Response, ToolDefinition |
| provider | `src/provider.rs` | Provider trait, StreamEvent, ProviderError, MockProvider |
| anthropic | `src/providers/anthropic.rs` | Anthropic Messages API provider |
| ollama | `src/providers/ollama.rs` | Ollama provider (OpenAI-compat endpoint) |
| openai | `src/providers/openai.rs` | OpenAI-compatible provider (async-openai) |
| openai_compat | `src/providers/openai_compat.rs` | Shared request/response mapping for OpenAI wire format |
| tool | `src/tool.rs` | Tool trait, ToolError, ToolRegistry |
| agent | `src/agent.rs` | run_agent_loop — the core agent loop |
| conversation | `src/conversation.rs` | Conversation struct, token estimation, truncation |
| store | `src/store.rs` | Store trait, InMemoryStore |

## Rules

- Write tests before implementation (TDD)
- Every PR must pass: `cargo test`, `cargo clippy -- -D warnings`, `cargo fmt --check`
- Do not expose provider wire formats to callers — map to raven-native types
- Tool results go as separate `Role::Tool` messages, one per tool call
- Significant design choices get a decision record in `docs/decisions/`
- Do not commit secrets, API keys, or kubeconfigs
- Keep dependencies minimal — justify new ones

## Dependencies

| Crate | Purpose |
|---|---|
| async-trait | Object-safe async traits |
| futures | BoxStream, StreamExt |
| reqwest | HTTP client (Anthropic, Ollama) |
| async-openai | OpenAI-compatible provider |
| serde, serde_json | Serialization |
| thiserror | Error derives |
| tokio | Async runtime |
| async-stream | Stream construction |
| wiremock | HTTP mocking (dev) |
| schemars | JSON Schema generation (dev) |

## Decision records

In `docs/decisions/`. Named `YYYY-MM-DD-short-name.md`. Read these before changing the architecture — they document what was decided, what was rejected, and what it costs to change.
