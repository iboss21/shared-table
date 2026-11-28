# Research summary

What was learned about the agent CLIs and tunnels while building and testing. Each line says how it is known. Versions matter: these tools change often.

## Codex CLI (0.167.1)

- Non-interactive runs use `codex exec`; a thread is continued with `codex exec resume <id>`. Observed.
- `exec resume` has no `--sandbox` flag. The sandbox is set with `-c sandbox_mode="..."`, which both forms accept. Observed.
- A resumed thread keeps the developer instructions it started with; passing new ones on resume did not change its behaviour. Observed 2026-11-28: a thread started in `read` mode refused to edit files after the mode was switched to `build`, while a fresh thread in `build` mode edited them.
- Non-interactive mode has no channel for answering permission requests. Codex's documented app-server (JSON-RPC over stdio) sends approval requests a client can answer. From its documentation; not built yet.
- An account usage limit arrives as an error event and is shown in the chat as-is. Observed.
- The JSON event stream did not include a model name in testing. Observed.

## Claude Code (2.1.321)

- A session is named on the first turn with `--session-id` and continued with `--resume`. Observed.
- Permission requests can be surfaced to a client and answered, which is how the approval cards work. Observed.
- A build-mode turn is large: Claude Code's own tools and instructions came to about 60,000 to 85,000 tokens per turn in testing.

## Gemini CLI

- A session is resumed with `-r <id>`. From its documentation; real runs NOT TESTED.

## Tunnels

- localhost.run over ssh carries the live event stream. Tested.
- Cloudflare quick tunnels do not carry live event streams, per Cloudflare's documentation, so the page falls back to polling there. cloudflared itself is NOT TESTED.

## Node.js

- Node ships no pseudo-terminal. An interactive terminal would need the project's first dependency.

## Method

No test in the suite calls a model. Real-agent results come from running Shared Table on a throwaway project with one agent seated, sending messages through the HTTP API, and checking both the saved conversation and the agent's own session file.
