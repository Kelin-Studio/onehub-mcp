# Onehub in Claude

The server URL is `https://onehub.world/api/mcp`. It signs you in to your own Onehub account. This works in Claude on claude.ai and in the Claude desktop and mobile apps.

## Before you start

- You are an owner or admin of the organisation, and its AI module is on (Admin, Modules).
- Someone with organisation settings has switched ChatGPT and Claude on: Admin, Integrations, ChatGPT and Claude, Switch on. It starts off.
- On Team and Enterprise plans an owner adds the connector once for the workspace.

## Connect

1. Open Settings, then Connectors, then **Add custom connector**.
2. Name it Onehub and paste `https://onehub.world/api/mcp`. Leave the advanced settings empty.
3. Press **Connect** and sign in to Onehub when asked.
4. On Onehub's page, keep **All my organisations, now and later** ticked, or untick it and pick the organisations you want. Choose **Read only** or **Read and change** for each, then **Allow**. You go back to Claude.

In a new chat, turn Onehub on from the tools menu and ask: "What is overdue or waiting on someone?"

Claude Code is not supported yet. It signs in through a local address, which Onehub does not accept. See [ENDPOINT-NOTES.md](ENDPOINT-NOTES.md).

## Skill

[`skills/onehub`](../skills/onehub/SKILL.md) is an optional skill that tells Claude how to find records, check before changing anything and report what changed. Add it to Claude as a custom skill.

## Remove a connection

Your own: Settings, Sign-in and security, ChatGPT and Claude in Onehub, Remove. Anyone's in your organisation (admins): Admin, Integrations, ChatGPT and Claude, Connections, Remove.

## If something goes wrong

| What you see | Why, and what to do |
|---|---|
| "None of your organisations can connect" on Onehub's page | The organisation has not switched it on, you are not an owner or admin there, or its AI module is off. The page says which. |
| "Onehub connects only to ChatGPT and Claude" | Another app tried to connect. Only ChatGPT and Claude can. |
| The app says the connection was removed or asks you to sign in again | Someone removed it, or it was unused long enough to expire. Connect again. |
| "has switched off ChatGPT and Claude" | An admin switched the organisation off. Ask them to switch it on. |
| "Say which organisation this is for" | You connected several organisations. Name one in your request. |
| "This connection is read only in ..." | You chose Read only for that organisation. Change it under Settings, Sign-in and security. |
| An organisation is missing | It was not ticked, you removed it, or "add new ones by itself" is off. Add it under Settings, Sign-in and security. |
