# Onehub MCP: install for Cline and other agents

Onehub is a remote MCP server at `https://onehub.world/api/mcp`. There is nothing to clone or build. It signs the user in to their own Onehub account with OAuth, so there is no API key.

Important: Onehub accepts sign-ins from ChatGPT and Claude only. Cline and other agents cannot finish the sign-in today. If the user asks you to install it, tell them that, point them to the connection steps for ChatGPT (`docs/chatgpt.md`) or Claude (`docs/claude.md`), and stop. Do not try to work around the sign-in, and never ask for a password or token.

Why and what would change it: `docs/ENDPOINT-NOTES.md`.

What it does for a signed-in owner or admin: search and read leads, customers, orders, tickets, visits and invoices in their organisations, and, with Read and change access, create and update records, move stages, record payments, book visits and log notes. The full tool list is in `README.md`.
