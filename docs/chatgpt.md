# Onehub in ChatGPT

The server URL is `https://onehub.world/api/mcp`. It signs you in to your own Onehub account.

## Before you start

- You are an owner or admin of the organisation, and its AI module is on (Admin, Modules).
- Someone with organisation settings has switched ChatGPT and Claude on: Admin, Integrations, ChatGPT and Claude, Switch on. It starts off.
- On ChatGPT Business, Enterprise and Edu, a workspace admin may need to allow custom apps first.

## Connect

1. In ChatGPT in a browser, open chatgpt.com/plugins, press **+**, then **Add custom MCP server**.
2. Enter `https://onehub.world/api/mcp`, choose **OAuth** and leave the client ID and secret empty.
3. Sign in to Onehub when asked.
4. On Onehub's page, keep **All my organisations, now and later** ticked, or untick it and pick the organisations you want. Choose **Read only** or **Read and change** for each, then **Allow**. You go back to ChatGPT.

Start a new chat, turn Onehub on from the tools menu and ask: "Which orders are unpaid this week?"

## Files and pictures

In ChatGPT you can attach a picture or video and say "post this". ChatGPT hands the file to Onehub itself, no link needed (`social_post` and `meta_ads_change` accept attached files).

## Several organisations

One connection covers every organisation you ticked. Say which one you mean ("in my Singapore organisation, ...") or ChatGPT will ask. Settings, Sign-in and security, ChatGPT and Claude in Onehub shows each one and changes what it may do, with no need to connect again.

## If something goes wrong

See the table in [claude.md](claude.md#if-something-goes-wrong). It is the same for both apps.
