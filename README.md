# OKR for Jira for Cursor

Cursor plugin for [OKR for Jira](https://marketplace.atlassian.com/apps/1330953172) by
RMK Labs. It adds one MCP server, `okr-for-jira`, that connects Cursor to OKR for Jira.

Its tools find and read OKRs, check in, and create and change objectives and key results, as
the OKR global page does. The
[AI and MCP tools](https://rmk-labs.atlassian.net/wiki/spaces/OKR/pages/335282207)
page lists them. Each call runs as the person who signed in, on the site they selected.

## Before you connect

Install OKR for Jira on the Jira site from the
[Atlassian Marketplace](https://marketplace.atlassian.com/apps/1330953172). A Jira admin then
turns on **Expose tools to MCP-compatible apps** once for that site. Follow
[AI and MCP tools](https://rmk-labs.atlassian.net/wiki/spaces/OKR/pages/335282207).

## Cloud Agents (recommended)

1. In the Cursor dashboard, open **Plugins & MCPs** and add an MCP server.
2. Name it `okr-for-jira`, pick HTTP, and enter this URL:
   `https://mcp.atlassian.com/forge/cf8b6e07-6bfb-4bee-9c47-e5da71fd33f8`
3. Sign in to Jira when Cursor asks, and select your site.

## Install for the local agent

[![Add OKR for Jira to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=okr-for-jira&config=eyJ0eXBlIjoiaHR0cCIsInVybCI6Imh0dHBzOi8vbWNwLmF0bGFzc2lhbi5jb20vZm9yZ2UvY2Y4YjZlMDctNmJmYi00YmVlLTljNDctZTVkYTcxZmQzM2Y4In0%3D)

That opens the install dialog with the name `okr-for-jira` and the server URL filled in.

Or add the server in `mcp.json`:

```json
{
  "mcpServers": {
    "okr-for-jira": {
      "type": "http",
      "url": "https://mcp.atlassian.com/forge/cf8b6e07-6bfb-4bee-9c47-e5da71fd33f8"
    }
  }
}
```

The plugin is listed on the [Cursor Directory](https://cursor.directory/plugins/okr-for-jira).
That listing's one-click button may name the server `server`. Use the button above, or change
Name to `okr-for-jira` before you install.

## Load this repository locally

1. Copy this directory to `~/.cursor/plugins/local/okr-for-jira`.
2. Reload the window.
3. Open Customize and confirm the `okr-for-jira` MCP server is present.

On Enterprise, an admin turns on **Allow Local Plugin Imports** under Dashboard → Settings →
Security & Identity → Marketplace and Plugins before a local copy loads.

## Team marketplace

A team admin on a Teams or Enterprise plan imports this repository from Dashboard →
Plugins & MCPs → Team Marketplaces → Add Marketplace → Import from Repo:

`https://github.com/RMK-Labs/okr-for-jira-cursor`

`.cursor-plugin/marketplace.json` lists the OKR for Jira plugin. Each person installs it from
Customize and signs in to Jira. This does not register the server for Cloud Agents; add it as
[Cloud Agents](#cloud-agents-recommended) says.

## Sign in

After you add the server, Cursor asks you to sign in to Jira. Follow the steps and select your
site. Every tool call runs as you, and sees and changes only what the OKR global page lets you
see and change.

## Support

- Documentation: [AI and MCP tools](https://rmk-labs.atlassian.net/wiki/spaces/OKR/pages/335282207)
- Privacy policy: [Privacy Policy](https://rmk-labs.atlassian.net/wiki/spaces/OKR/pages/329515044)
- Email: support@rmk-labs.com
