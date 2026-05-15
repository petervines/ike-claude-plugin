---
name: connection-test
description: "This skill should be used when the user asks to \"test my ike connection\", \"check if ike is working\", \"why isn't ike responding\", \"diagnose ike\", \"ike is broken\", or otherwise reports a setup or connectivity problem with the ike research platform."
version: 2.0.0
---

# ike — Connection Test

## Purpose

Run a single probe against the ike MCP connector, interpret the result, and
map any failure to a concrete fix. Do this in one round-trip — do not
investigate further or call other ike tools until the probe has succeeded.

## The probe

Call `list_corpora` with no arguments.

That's it. `list_corpora` is the cheapest authenticated read; if it succeeds,
the rest of the toolset is reachable. If it fails, the failure mode tells us
exactly which layer broke.

## Interpreting the result

### Success — tools work

Report: connection healthy. Show the corpora list to the user. Suggest they
try a real query (search, literature review, etc.).

### No `list_corpora` tool in the available tool list

The MCP connector is not registered, or this Claude session isn't loading it.

- Confirm Settings → Connect has been completed for this client.
- For Claude Code: `claude mcp list` should show `ike`. If missing, run
  `claude mcp add --transport http ike https://ike.2sf.co.uk/mcp` then restart
  the session.
- For Claude Desktop / claude.ai: re-open Customize → Connectors and verify
  ike is listed and **enabled**.

### 401 / "unauthorized" / "invalid token"

The OAuth token has expired or been revoked.

- Re-authorise: in the client's connector settings, disconnect and reconnect
  the ike connector. This triggers a fresh OAuth flow.
- If the user has multiple ike accounts, check they're signed into the right
  one when the OAuth window opens.

### 403 / "forbidden" / "no corpus access"

The user is authenticated but their account has no corpus permissions.

- Most common with new accounts before an admin grants access.
- ScopedAPIKey users: the scope may have been narrowed to corpora that no
  longer exist.
- Action: contact the workspace administrator.

### Empty list (200 OK, zero corpora)

Same root cause as 403 in practice — the user is connected but sees nothing.
Same advice: check with the administrator.

### Network error, timeout, or DNS failure

Server unreachable.

- Verify the URL on Settings → Connect matches what the connector is using.
- Check general connectivity (`curl -I https://ike.2sf.co.uk/healthz` from a shell).
- For self-hosted / staging deployments: confirm the server is up and any
  reverse proxy (Cloudflare, basic auth) is permitting the connection.

### 5xx server error

The server reached the user but returned an error.

- Retry once — transient errors do happen.
- If persistent, capture the response (status code + body) and direct the
  user to support / the workspace admin.

## What this skill does NOT cover

- Slow but successful responses — that's a performance question, not a setup
  question.
- Tool-specific errors after a successful `list_corpora` — those belong to
  the originating skill (e.g. a malformed `get_document_section` call
  should be debugged inside `document-navigator` context).
