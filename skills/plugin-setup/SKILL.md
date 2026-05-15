---
name: plugin-setup
description: "This skill should be used when the user asks to \"set up ike\", \"install the ike plugin\", \"configure ike\", \"connect ike to Claude\", \"how do I get started with ike\", or otherwise asks for onboarding help with the ike research platform."
version: 2.0.0
---

# ike — Plugin Setup

## Purpose

Walk the user through connecting their Claude client to the ike MCP server and
installing this plugin. There are two distinct steps and they must happen in
order:

1. **Add the ike MCP connector** to the client (Claude Desktop, claude.ai, or
   Claude Code). This is the data connection — without it, no tools are
   available.
2. **Install the ike plugin** on top. This is the methodology layer — skills
   and the `research-assistant` subagent.

The plugin alone cannot fetch documents; the connector alone cannot run the
skills. Both are needed.

## Step 1 — Add the MCP connector

Send the user to the in-app Settings → Connect page. That page generates the
exact server URL for their account and shows screenshots for each client.

If the user wants the gist without leaving the chat:

### Claude Desktop or claude.ai

1. Open **Customize** in the sidebar.
2. Click **Connectors**, then the **+** to add a custom connector.
3. Paste the MCP server URL — `https://ike.2sf.co.uk/mcp` (Settings → Connect
   shows the correct URL if the deployment differs).
4. Click **Connect**. An OAuth window opens; sign in to ike and approve the
   requested access.
5. The ike tools now appear in the model's tool picker.

### Claude Code (CLI)

```
claude mcp add --transport http ike https://ike.2sf.co.uk/mcp
```

The first call triggers a browser OAuth flow. The plugin assumes the connector
is registered under the name **`ike`** — this is what the Settings page
recommends.

## Step 2 — Install this plugin

This plugin works in **Claude Desktop** and **Claude Code** (macOS and
Windows). ChatGPT and other MCP clients cannot install plugins — they use
the connector + built-in prompts only.

### Claude Desktop

1. Open Settings → Plugins, then select the **Personal** tab.
2. Click the **+** next to *Local uploads* → **Add marketplace**.
3. In the URL field enter `petervines/ike-claude-plugin`, then click **Sync**.
4. Open the synced marketplace and install the **ike** plugin.
5. Restart Claude Desktop if the skills don't appear.

Prefer *Add marketplace* over *Upload plugin* — the marketplace stays in
sync with upstream fixes; an upload is a frozen local snapshot.

### Claude Code (CLI)

```
/plugin marketplace add petervines/ike-claude-plugin
/plugin install ike@ike-scholar
```

Internal team members can install from a local checkout instead:

```
/plugin marketplace add /path/to/ike-scholar/plugin/ike
/plugin install ike@ike-scholar
```

Restart the client if skills don't appear.

## Verifying it works

Ask the user to try one of:

- "List my corpora" — should call `list_corpora` and return their collections.
- "Write a short literature review on <topic>" — should auto-activate the
  `academic-review` skill and begin the 5-phase workflow.

If either fails, hand off to the `connection-test` skill for diagnosis.

## What this skill does NOT do

- It does not set environment variables. Earlier versions of ike used an
  `IKE_SCHOLAR_API_KEY` env var; that path is retired. All authentication now
  flows through the OAuth connector.
- It does not bundle a server URL. URLs are per-deployment and shown on
  Settings → Connect.
