# loom

One background program that runs coding-agent command line tools (Claude Code, Codex and others). Written in Rust.

A client submits a task over a local HTTP API. loom stores it in a durable queue, starts it when its dependencies are done and its session is free, reads the agent's output as events, and holds risky tool calls for approval. Sessions can be resumed, and a client that reconnects to the live stream misses nothing.

    cargo test
    cargo run --release -- serve

The API is described in `API.txt`. It listens on 127.0.0.1 and requires a token.
