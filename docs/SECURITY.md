# Security, in brief

The security policy, how to report a problem, and the full lists of what does and does not protect you are in [../SECURITY.md](../SECURITY.md). This page is the short version for people working on the code.

## Trust boundary

- **Trusted:** the person at the host computer, and other software running as that user.
- **Limited:** a paired phone. It can read and send, stop runs, edit the board and (unless switched off) answer approvals. It cannot change settings, run commands, manage devices or delete conversations.
- **Untrusted:** everything else on the network, and any web page the host browser has open.

## Rules the code must keep

- The host page binds to `127.0.0.1` and rejects any other `Host` header, cross-site requests and POSTs whose `Origin` does not match.
- Phone listeners are separate servers and never grant host rights.
- Pairing codes are random, single use, short-lived and rate-limited. Only the SHA-256 hash of a device secret is stored.
- Agents are started without a shell. Prompts travel on stdin or as a single argument.
- API-key environment variables are removed before starting a CLI unless `--allow-api-keys` is passed.
- `advise` gives agents no tools, `read` gives read-only tools, and only `build` lets them change files.
- Agent output is rendered as text, never as HTML, under a Content-Security-Policy with no inline script.

## Known exposures

- Conversations and any pasted gateway keys are stored unencrypted on disk.
- "Same Wi-Fi" phone access is plain HTTP.
- `build` mode and the Commands tab are as powerful as a terminal in the project folder.
- Everything typed is sent to the provider behind each addressed agent.

Never commit keys, tokens, conversation exports or anything from `~/.shared-table/`.
