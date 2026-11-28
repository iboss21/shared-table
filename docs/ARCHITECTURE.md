# Architecture

Shared Table is one Node.js process (Node 20 or newer, no dependencies) that serves a single-page interface and starts one child process per agent per turn.

```
browser / paired phone
        │  HTTP + server-sent events
        ▼
src/server.mjs ── src/board.mjs      board parsing
        │       ── src/workspace.mjs  git changes, worktrees, command runner
        │       ── src/remote.mjs     LAN addresses and tunnels
        │       ── src/gateway.mjs    API and local model providers
        ▼
src/runner.mjs  ── starts one agent process, streams and parses its output
        ▼
src/agents.mjs  ── one adapter per agent: command line, sign-in check, event parser
        ▼
claude / codex / gemini / custom CLI, or an HTTP model endpoint
```

## Modules

| File | Role |
|---|---|
| `bin/shared-table.mjs` | Command-line entry. Loads config, starts the server, prints the address. |
| `src/config.mjs` | Merges defaults, `shared-table.config.json`, `SHARED_TABLE_*` environment variables and flags. |
| `src/server.mjs` | HTTP routes, the turn engine, conversations, sessions, approvals, phone pairing, the event stream. |
| `src/agents.mjs` | The agent registry and adapters. Each adapter builds the argument list for a mode, checks sign-in and parses that CLI's JSON events. Also holds the per-mode instruction text sent to agents. |
| `src/runner.mjs` | Spawns one agent without a shell, feeds the prompt, applies the time limit and returns text, tool activity, usage and session id. |
| `src/gateway.mjs` | Providers, key storage, model lists and streaming for API and local models. |
| `src/board.mjs` | The `board` block format and the visible-text split. |
| `src/workspace.mjs` | Changed files, diffs, revert, per-agent worktrees, the Commands runner. |
| `src/remote.mjs`, `src/qr.mjs` | Network addresses, tunnels and the QR encoder. |
| `src/demo.mjs` | Scripted agents for demo mode. |
| `public/` | The interface: one HTML file, one stylesheet, `app.js`, `pet.js`. |

## How a turn runs

1. `POST /api/message` arrives with a client id, the text and optional targets. The server works out the addressed agents from `@mentions`.
2. For each agent it builds one JSON prompt: project name, mode, the brief, the board, up to 12 recent turns (shortened to fit 60,000 characters) and the request.
3. The agent's adapter builds the command line for the current mode. The mode's rules go in as the agent's system or developer instructions.
4. The runner starts the process. Output is parsed event by event; text and tool activity are pushed to every connected page over server-sent events.
5. When the agent finishes, a trailing `board` block is lifted onto the board, the reply is saved, and the agent's session id is recorded for the next turn.
6. At-once turns run the agents in parallel. In-turn turns run them one after another and pass earlier replies forward.

## Sessions

With `--sessions native` (the default) each CLI agent has one session per conversation: the first turn starts it and later turns resume it. The shared history is still sent with every message, so an agent that was not addressed in a turn learns what happened. With `--sessions stateless` every turn starts fresh.

Codex is the one exception: a resumed Codex thread keeps the instructions it started with, so when the mode has changed since the thread began, Shared Table starts a new thread.

## What is stored

Everything is on the local disk under `~/.shared-table/` (or `--data-dir`), unencrypted:

- conversations, board and brief per project;
- settings changed in the interface;
- paired devices (a SHA-256 hash of each device secret, never the secret);
- gateway API keys, if you paste any, in `keys.json` with owner-only permissions.

## Listeners

The host page listens on `127.0.0.1` only. Wi-Fi and tunnel access use separate listeners that never grant host rights; see [SECURITY.md](SECURITY.md).
