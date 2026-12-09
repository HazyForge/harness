# HazyForge Harness

Provider-agnostic async AI agent harness workspace in Rust.

## Crates

- `crates/harness-core` — Core agent execution loop, streaming `HarnessEvent` runtime, traits (`Model`, `Tool`, `Hook`, `Plugin`, `SessionStore`), multi-tier `FallbackModel` / `ReloadableModel`, and built-in adapters (`memory`, `mock`, `tracing`).
- `crates/harness-mcp` — Model Context Protocol (MCP) client plugin and tool proxy backed by `rmcp` (stdio child-process and Streamable HTTP transports).
- `crates/harness-openai` — OpenAI Responses API & OpenAI-compatible Chat Completions `Model` adapters (API key + OAuth file auth) and strict `JsonSchemaHook`.
- `crates/harness` — Facade crate re-exporting `harness-core` and optional `harness-mcp` (`mcp`, `mcp-child-process`, `mcp-http`) and `harness-openai` (`openai`) adapters.

## Usage (Cargo Git Dependency)

```toml
[dependencies]
harness = { git = "https://github.com/HazyForge/harness.git", branch = "master", features = ["memory", "openai", "mcp"] }
```

## Verification

```bash
cargo test --workspace --all-targets --all-features
```

## License

Apache-2.0 — see [LICENSE](./LICENSE).
