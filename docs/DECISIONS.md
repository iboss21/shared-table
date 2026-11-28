# Decisions log

Newest last. Each entry: what was decided and why.

1. **Merge the two original tools into one general product.** Shared Table began as two small private tools for one project. They were merged and generalised to any project and any number of agents.
2. **No dependencies.** The server uses only Node's standard library, and the interface is plain HTML, CSS and JavaScript. Nothing to install, nothing to audit, and it starts in one command. The cost: no pseudo-terminal, so the Commands tab cannot answer prompts.
3. **Use each agent's own CLI and sign-in.** Shared Table never signs in for you, buys credits or stores CLI credentials. API-key environment variables are stripped unless `--allow-api-keys` is passed, so a CLI cannot silently bill an API key instead of the user's plan.
4. **Local only.** No hosted service and no account. Phone access is opt-in and goes through pairing.
5. **`advise` is the default mode.** An agent bridge should not be able to change files until the user asks for that.
6. **Native sessions plus a shared history.** Each agent keeps its own CLI session, and the recent transcript is also sent with every message. The session gives an agent its own working memory; the history tells it what the others said.
7. **The board is filled by a plain-text block.** Agents end a reply with a `board` block instead of calling a tool, so it works the same for every CLI and every model.
8. **Agents share the project folder by default; worktrees are optional.** Shared is simpler and matches how people already work. Worktrees are there when two agents must edit at once.
9. **State what is tested.** The README lists what was run for real and labels everything else NOT TESTED.
10. **MIT licence for the code; the companion artwork is excluded.** See `public/pets/LICENSE.md`.
11. **Support links, no paywall.** GitHub Sponsors, Ko-fi and a Stripe link are in the README and `.github/FUNDING.yml`. The open-source core stays complete.
12. **2026-11-28: Codex starts a fresh thread when the mode changes.** A resumed Codex thread keeps the developer instructions it started with. After switching from `read` to `build` mid-conversation, Codex refused to edit files because its thread still said not to modify anything. Shared Table now records the mode a Codex thread began in and starts a new thread when it differs. The shared history carries the context over. Claude Code is not affected and keeps its session.

## Things we decided not to do

- Drive other vendors' desktop apps by automating their windows.
- Store or proxy anyone's model credentials.
- Hide untested paths.
