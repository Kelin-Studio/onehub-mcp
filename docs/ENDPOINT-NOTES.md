# Notes on the Onehub endpoint

What a public listing and other AI apps would need from `https://onehub.world/api/mcp`. Checked against production on 8 December 2026. Nothing here is a fault: the endpoint does what it was built for, which is to let ChatGPT and Claude act as a signed-in member. These are the gaps between that and a broader, listed offering.

## What works today

- Remote, HTTPS, Streamable HTTP, stateless.
- An unsigned call returns 401 with a `WWW-Authenticate` header that points at the OAuth protected resource metadata (RFC 9728), at `/.well-known/oauth-protected-resource/api/mcp`. That is served with open CORS and names the authorisation server.
- OAuth 2.1 with PKCE and dynamic client registration, run by the sign-in provider.
- Every tool has a title and read-only or destructive hints. Reads are read-only, changes are destructive, and the four that reach outside Onehub are also open-world.
- Listed tools: 12 read and 12 change, plus `list_organisations`. With several organisations every tool takes `organisation`.
- Rate limit of 120 calls a minute per connection, and a plain refusal message for every failure.
- Public documentation at https://onehub.world/guides/claude and a mention in https://onehub.world/llms.txt.

## What stops other apps connecting

1. **Only ChatGPT and Claude can finish sign-in.** The consent page recognises an app by the address it returns the member to, and accepts only Claude's and ChatGPT's own addresses. Claude Code, Codex, Gemini CLI, Cursor, VS Code and Cline sign in through a local address (`http://localhost:<port>/callback` or the client's own scheme), so they are refused. This is deliberate and documented in Onehub. To open it up, add the other clients' return addresses to the allowlist, or accept a loopback address with a fixed path for the CLI clients. Each client's exact address needs checking.
2. **No sign-in-free tool.** Every tool needs an account, so a directory reviewer, a search engine or a person who is only looking cannot try it. A small public endpoint (suggested path `/api/mcp/public`) with no sign-in would fix that. Candidates that need no customer data: a Singapore GST calculator (9 per cent, working both ways), an InvoiceNow readiness check, and quote and invoice templates. It must be read-only and rate limited.

## What a listing wants that is missing

| Item | Today | Why it matters |
|---|---|---|
| MCP server card at `/.well-known/mcp/server-card.json` | 404 | Used by registries and agent-readiness checks. |
| `/agents.md` | 404 | Agent-readiness checks look for it. |
| `/developers` page that links this repo | 307 redirect | Google needs a page to index that links the repo, and the Registry entry points at it. |
| Official MCP Registry entry and its domain proof (`/.well-known/mcp-registry-auth`) | 404 | Needed to publish the Registry entry (name `world.onehub/mcp`). |
| `/guides/chatgpt` | 404 | The Claude guide covers both apps, but ChatGPT's directory review expects its own page. |
| Glama listing | none | Glama needs a sign-in; the README badge is added once it is listed. |
| ChatGPT apps directory | not submitted | Needs OpenAI developer verification, the domain challenge token and test cases. |
| Claude connectors directory | steps written in Onehub's own docs | Submit from the Kelin Studio account once the public guide is final. |

## Order we suggest

1. Decide on the public no-sign-in endpoint and whether to open sign-in to CLI clients (the Onehub team).
2. Add the server card, `/agents.md` and a `/developers` page that links this repo.
3. Publish the Registry entry, then submit Glama, the Claude directory and the ChatGPT directory.
4. Move the other clients from [other-clients.md](other-clients.md) into the README install table once they are tested.
