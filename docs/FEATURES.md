# Features

Release 0.1.0. "Tested" below means run for real, not only unit-tested; the full table is in the README under *What has been tested*.

## Chat and turns

- One message box for every agent. No mention sends to all; `@claude`, `@codex`, `@gemini` (or any seated agent id) addresses one. `@all` and `@everyone` address everyone.
- Three kinds of turn: **at once** (all addressed agents start together), **in turn** (agents go in the order mentioned and each receives what the earlier ones wrote), and **cross-review** (each agent gets the others' last answers and is asked to converge).
- Stop one running agent, retry a failed one, or ask a finished one again.
- Several conversations per project, and several project folders, each with its own conversations.
- Limits: one turn at a time, 200 turns per conversation, the last 12 turns sent as shared context, 8,000 characters per message.

## Agents

- **Claude Code**, **Codex** and **Gemini CLI** through their own command-line tools and sign-ins.
- **Custom CLI agents** defined in the config file.
- **Model gateway** for API and local models: Claude API, OpenAI, Gemini, OpenRouter, Groq, xAI, Mistral, DeepSeek, LM Studio, Ollama, llama.cpp and any OpenAI-compatible endpoint. Gateway agents answer in text only; they have no tools yet.
- Each CLI agent keeps its own session per conversation. The sidebar shows the session id and a command that opens the same session in the agent's own CLI.

## Modes

| Mode | Agents can |
|---|---|
| `advise` | Answer only. No tools, no file access. |
| `read` | Read files in the project folder. |
| `build` | Edit files and run commands in the project folder. |

The mode can be changed in Settings at any time. Codex starts a fresh thread when the mode changes (see [DECISIONS.md](DECISIONS.md)).

## Shared board

- Agents end a reply with an optional `board` block; entries are lifted onto the board as decisions, tasks, risks or questions.
- You can add, tick off and remove entries. Every agent receives the board with every message.
- A project brief travels with every message as well.

## Supervising

- **Approvals:** Claude Code's permission requests appear as a card in its reply (Allow, Allow all this turn, Deny). Codex has no such channel in non-interactive mode; its sandbox decides.
- **Changes tab:** files that differ from the last commit, their diff, and Revert file. Needs a git repository.
- **Worktrees:** optionally one git worktree per agent, with Apply to project and Discard.
- **Commands tab:** run a command in the project folder from the host computer and send its output to the chat. No keyboard input.
- **Preview tab:** shows a localhost or https page in a sandboxed frame.
- **Attachments:** files and images can be attached to a message.

## Phone

- Pair a phone by QR code or one-time code, over the same Wi-Fi or through an HTTPS tunnel (cloudflared, or ssh to localhost.run), or through your own public address.
- A paired phone can read, send, stop a run, edit the board and, unless switched off, answer approvals. It cannot manage devices, settings or delete conversations.

## Interface

- Five themes (Day, Night, Crimson, Parchment, Midnight), six accent colours, and two optional companions (Flick the fox and Perle the kitten).
- Browser notifications when a run finishes or needs approval.
- Demo mode with scripted agents: no CLI or account needed.
