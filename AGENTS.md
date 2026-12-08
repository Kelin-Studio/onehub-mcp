# AGENTS.md

Instructions for AI coding agents working in this repository.

## What this repository is

The public home of Onehub's agent offering: guides for connecting ChatGPT and Claude to `https://onehub.world/api/mcp`, one skill, notes on what the endpoint needs, and the README images. The server itself is part of the Onehub app and is not in this repo.

Layout:

- `README.md`: the human guide. The top (banner, headline, buttons, badges, nav) and the bottom (footer image, links to every Kelin Studio MCP repo) come from a shared generator, so do not hand-edit them.
- `docs/chatgpt.md`, `docs/claude.md`: connection steps.
- `docs/other-clients.md`, `docs/ENDPOINT-NOTES.md`: other clients and what the endpoint needs.
- `skills/onehub/SKILL.md`: a Claude skill.
- `llms-install.md`: instructions for agents that read install guides.
- `assets/`: banner, footer and logo.

## Rules for changes here

- The server's tool list is the source of truth. Never list a tool it does not have. Tools come from Onehub's own operation catalogue, so the list can change: check `tools/list` from a connected app before editing the tables.
- Onehub accepts ChatGPT and Claude only. Do not add install buttons or commands for other clients until the endpoint accepts them and you have tested the sign-in.
- Nothing from a real organisation goes in this repo: no customer names, order numbers, tenant data, internal URLs, environment names, keys or test accounts. Use generic examples.
- No em dashes or en dashes in any file.
- Licence stays MIT.
