# Operations

## Run

```bash
node bin/shared-table.mjs /path/to/your/project
```

Open http://127.0.0.1:4783. There is nothing to install: the project has no dependencies. Common variants:

```bash
node bin/shared-table.mjs /path/to/project --mode read
```

```bash
node bin/shared-table.mjs /path/to/project --mode build --agents claude,codex
```

```bash
node bin/shared-table.mjs --demo
```

Stop it with Ctrl+C. Every flag is listed by `node bin/shared-table.mjs --help` and in the README under *Configuration*.

## Requirements

- Node.js 20 or newer.
- At least one agent CLI installed and signed in (`claude auth login`, `codex login`, or run `gemini` once), or a gateway agent added in the interface.
- git, for the Changes tab and worktrees.
- For phone access from anywhere: `cloudflared`, or `ssh` (used for localhost.run).

## Configure

Settings come from, in rising priority: defaults, `shared-table.config.json` in the project folder, `SHARED_TABLE_*` environment variables, flags. A commented example is in `shared-table.config.example.json`. Settings changed in the interface are saved in the data folder.

## Test

```bash
npm test
```

```bash
npm run check
```

`npm test` runs the `node:test` suite (18 tests). No test calls a model: agents are replaced by stand-ins. `npm run check` syntax-checks the entry point, the server modules and the interface script.

To test a real agent by hand, start Shared Table on a throwaway folder with one agent seated, send a message, and watch the reply card for text and tool events:

```bash
node bin/shared-table.mjs /tmp/scratch-project --agents codex --mode read --port 4799
```

## Release

1. Run `npm test` and `npm run check`.
2. Update the README's *What has been tested* table for anything newly run for real. Mark anything not run as NOT TESTED.
3. Bump `version` in `package.json`.
4. Commit and push to `main`.

There is no deploy step and no hosted service. `scripts/capture.mjs` regenerates the screenshots and the demo video.

## Data and backup

Conversations live in `~/.shared-table/projects/<project>` unless `--data-dir` is set. Copy that folder to back up; delete it to reset. `GET /api/export` on the host address returns the current conversation as JSON.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `port 4783 is already in use` | Another copy is running. Pass `--port 4784`. |
| An agent shows as not ready | Its CLI is missing or not signed in. The card says which; run the sign-in command shown. Use `--claude-path` / `--codex-path` / `--gemini-path` if it is not on PATH. |
| A reply shows a provider error (for example a usage limit) | It comes from the agent's own account. Shared Table shows it as-is and does not fall back to an API key. |
| "Its saved session was dropped" | Resuming the agent's session failed. The next message starts a fresh one; the shared history carries the context. |
| The page says to open `http://127.0.0.1:<port>` | The host page only answers on that exact address, not on `localhost` aliases or a LAN IP. Phones must pair. |
| Changes tab is empty | The project is not a git repository, or nothing differs from the last commit. |
| Live updates stall over a Cloudflare quick tunnel | Those tunnels do not carry event streams; the page falls back to polling. |
