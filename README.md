# PostDelegate plugin

A plugin for Claude Code, Cursor and Grok Build that connects your assistant to [PostDelegate](https://postdelegate.com), a social media scheduler. It adds two things:

- **The hosted PostDelegate MCP server** (streamable HTTP). Your assistant can list your connected channels, read each network's rules, upload media, create drafts and scheduled posts, and look at your calendar.
- **The `postdelegate` skill**, which teaches the workflow: list channels, read the channel's rules, upload media, create a draft and wait for your OK before anything is scheduled or published.

Channels you can connect today: YouTube, Bluesky, Telegram, Discord, Slack, Tumblr, Lemmy, Nostr, Twitch, Kick, Dribbble, DEV.to, Medium, WordPress, Hashnode and Listmonk. Other networks are pending platform approval and cannot be connected yet.

You need a PostDelegate account. Every plan starts with a 7-day trial and no credit card is needed.

## Sign-in and credentials

The plugin contains no keys or tokens. Cursor loads `mcp.json` and signs in through `https://app.postdelegate.com/mcp-oauth-dynamic`. Claude Code loads `.mcp.json` and uses `https://app.postdelegate.com/mcp-oauth-claude`. When your client opens the PostDelegate consent page, choose your workspace and review the access it requests. Manage or revoke connections in **Settings > Apps > Approved Apps**.

If your client cannot sign in with OAuth, use a workspace API key from **Settings > Agents / Dev** as `Authorization: Bearer YOUR_API_KEY`. Keep the key in your client's own configuration, never in this plugin or in a chat. See [Claude Code, Cursor and other clients](https://postdelegate.com/docs/mcp/clients).

The plugin connects to `https://app.postdelegate.com` for MCP and OAuth. The skill links to the documentation on `https://postdelegate.com`.

## Files

| File | For |
| --- | --- |
| `.claude-plugin/plugin.json` | Claude Code plugin manifest (also accepted by Grok Build) |
| `.claude-plugin/marketplace.json` | Lets this folder, as the root of a public repository, be added as a Claude Code marketplace |
| `.mcp.json` | MCP server for Claude Code and Grok Build |
| `.cursor-plugin/plugin.json` | Cursor plugin manifest |
| `mcp.json` | MCP server for Cursor |
| `skills/postdelegate/SKILL.md` | The PostDelegate skill |
| `assets/` | Icon and logo |

## Install

Add the [PostDelegate marketplace](https://github.com/khanjer496-alt/postdelegate-plugin) and install the plugin from your terminal.

```bash
claude plugin marketplace add khanjer496-alt/postdelegate-plugin
claude plugin install postdelegate@postdelegate
```

Open Claude Code, run `/mcp`, and select the PostDelegate server to sign in and choose your workspace.

To try the plugin without installing, run `claude --plugin-dir .` from this repository's root.

**Cursor** uses the root [`mcp.json`](mcp.json) to sign in to `https://app.postdelegate.com/mcp-oauth-dynamic`. If you already installed the server, update its URL and reconnect it in Cursor.

You can [add the server to Cursor directly](https://postdelegate.com/docs/mcp/clients#cursor). A Marketplace listing requires submitting this repository for [Cursor's review](https://cursor.com/marketplace/publish).

Grok Build: open a pull request to [xai-org/plugin-marketplace](https://github.com/xai-org/plugin-marketplace) that adds this entry to `.grok-plugin/marketplace.json`, with the full commit SHA of the public repository, then regenerate the index as its CONTRIBUTING guide describes:

```json
{
  "name": "postdelegate",
  "description": "PostDelegate social media scheduling for Grok Build via the hosted PostDelegate MCP server. Draft, schedule, list, update and delete posts and upload media on your connected channels. Sign in with your PostDelegate account on first connect.",
  "category": "productivity",
  "source": {
    "source": "url",
    "url": "https://github.com/khanjer496-alt/postdelegate-plugin.git",
    "sha": "FULL_40_CHARACTER_COMMIT_SHA"
  },
  "homepage": "https://postdelegate.com/docs/mcp",
  "keywords": ["postdelegate", "postdelegate mcp", "postdelegate posts", "postdelegate calendar"],
  "domains": ["postdelegate.com", "app.postdelegate.com"]
}
```

## Keeping the skill current

`skills/postdelegate/SKILL.md` is a copy of the hosted skill, which the website builds from the same data as the docs. Refresh it before each release and bump `version` in both `plugin.json` files:

```bash
curl -fsSL https://postdelegate.com/agents/postdelegate/SKILL.md -o skills/postdelegate/SKILL.md
claude plugin validate --strict .
```

## Docs

- [MCP overview](https://postdelegate.com/docs/mcp)
- [MCP tools](https://postdelegate.com/docs/mcp/tools)
- [Approvals and client review](https://postdelegate.com/docs/approvals)
- [Support](https://postdelegate.com/support): support@postdelegate.com
