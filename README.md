# ike — Claude Code plugin

Research skills and a `research-assistant` subagent for working with your ike
document corpora from Claude Code.

This plugin **does not** bundle an MCP server connection. Connect ike to Claude
first (one-time, OAuth-based), then install this plugin.

## Install order

### 1. Add the ike MCP connector

Open the ike app and go to **Settings → Connect**. Follow the instructions there
for your client:

- **Claude Desktop / claude.ai** — paste the server URL into _Customize →
  Connectors → Add custom connector_, then sign in via OAuth.
- **Claude Code** — `claude mcp add --transport http ike https://ike.2sf.co.uk/mcp`
  then complete the OAuth flow in your browser on first call.

The canonical server URL is **`https://ike.2sf.co.uk/mcp`**. Settings → Connect
always shows the correct URL for your deployment if it differs.

The plugin assumes the connector is registered under the name **`ike`**. If
you've used a different name, the skills still work (they reference tools by
short name) but the `research-assistant` subagent picks up tool inheritance
from whichever ike-shaped server is connected.

### 2. Install this plugin

Works in **Claude Desktop** and **Claude Code** (macOS and Windows). ChatGPT
and other MCP clients use the connector + built-in prompts instead — they
cannot install this plugin.

**Claude Desktop:** Settings → Plugins → *Personal* tab → **+** next to
*Local uploads* → **Add marketplace** → enter `petervines/ike-claude-plugin`
→ **Sync** → install the **ike** plugin. (Prefer *Add marketplace* over
*Upload plugin* so you get upstream fixes automatically.)

**Claude Code:**

```
/plugin marketplace add petervines/ike-claude-plugin
/plugin install ike@ike-scholar
```

From a local checkout of `ike-scholar` (internal team workflow):

```
/plugin marketplace add /path/to/ike-scholar/plugin/ike
/plugin install ike@ike-scholar
```

Restart the client if the skills don't appear.

## Capabilities

### Skills

Skills activate automatically when your prompt matches their triggers.

| Skill | Triggers when you ask to... | What it does |
|-------|-----------------------------|--------------|
| **academic-review** | "write a literature review", "survey the research on..." | 5-phase workflow: discovery, source assessment, deep reading, synthesis, citation. |
| **source-verification** | "verify this claim", "fact-check against the corpus" | Decomposes claims, searches independently, applies a 4-level verdict scale. |
| **citation-formatting** | "format citations", "generate bibliography" | Chicago, Chicago Author-Date, Taylor & Francis Harvard, or MHRA. |
| **article-writing** | "write an article", "draft a research paper" | Multi-phase writing: setup, discovery, outline, section drafting, review. |
| **corpus-search** | "search my corpus", "find documents about X" | Quick semantic search with citation-linked results. |
| **document-navigator** | "explore document X", "show the TOC for Y" | Interactive navigation: metadata, table of contents, section reads. |
| **plugin-setup** | "set up ike", "how do I configure ike" | Walks through adding the MCP connector and installing this plugin. |
| **connection-test** | "test my ike connection" | One-shot probe with a symptom→fix diagnosis for OAuth/network/scope errors. |

### Agent

`research-assistant` handles deep, multi-document investigations autonomously.
Claude dispatches it when you need:

- Comprehensive literature surveys across many documents
- Comparative analyses
- Briefing documents on broad topics
- "Tell me everything the corpus says about X"

The agent inherits whatever tools your registered ike connector exposes; it
does not pin a server name.

## Troubleshooting

Ask Claude **"test my ike connection"** to invoke the `connection-test` skill,
which interprets the most recent error and maps it to a fix.

Common cases:

- **Tools not visible** — connector not yet added. Visit Settings → Connect.
- **401 / unauthorized** — OAuth token expired or revoked. Re-authorise in your
  client's connector settings.
- **403 / scope error** — your account has no access to any corpus. Contact
  your administrator or check your plan.
- **Network error** — verify the server URL on Settings → Connect; check
  connectivity.

## Status

Source of truth lives in the `ike-scholar` repository at `plugin/ike/`. It is
published to the public marketplace repo
[`petervines/ike-claude-plugin`](https://github.com/petervines/ike-claude-plugin)
via `git subtree` — that is what end users install. Internal developers can
also install from a local checkout (see above).

## License

UNLICENSED — proprietary software for ike subscribers.
