# Open items

Last updated 2026-11-28. The plan for new features is in [ROADMAP.md](ROADMAP.md); this page is the list of gaps in what exists.

## Not tested

| Area | State |
|---|---|
| Codex in `advise` mode with a real reply | NOT TESTED |
| Codex `--image` attachments | NOT TESTED |
| Codex with one worktree per agent | NOT TESTED |
| Gemini CLI and custom CLI agents, real runs | NOT TESTED (command building and event parsing are unit-tested) |
| Model gateway against any real provider, LM Studio, Ollama | NOT TESTED (tested against stand-in servers) |
| Worktree apply and discard with a real agent | NOT TESTED (covered by automated tests) |
| A physical phone | NOT TESTED (tested in a browser at phone size) |
| cloudflared tunnel | NOT TESTED (localhost.run is tested) |
| Windows and Linux | NOT TESTED (developed and tested on macOS 13, Intel) |

## Known gaps

- Codex has no approval channel in non-interactive mode, so its sandbox decides. The roadmap moves the Codex adapter to its app-server to fix this.
- Gateway agents have no tools; they can only answer in text.
- The Commands tab cannot answer keyboard prompts.
- An agent's worktree does not follow later commits to the project.
- Whether Gemini CLI also keeps its starting instructions on resume, as Codex does, is unverified. Only Codex is handled.
- Replies do not show the model name for Codex; its event stream did not report one in testing.
- Conversations and gateway keys are stored unencrypted.
- The README's real-run screenshot still shows Codex returning a usage-limit error. It is accurate for that run; a new screenshot with both agents answering has not been taken.

## Housekeeping

- No continuous integration is set up; tests are run by hand before a push.
- The package is not published to npm; install is from GitHub.
