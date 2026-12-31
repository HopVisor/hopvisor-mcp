<img src="logo.png" alt="HopVisor logo" width="96">

# HopVisor MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-hopvisor-hopvisor-mcp-6a0b2891/badge.svg)](https://www.tensorblock.co/mcp/servers/github-hopvisor-hopvisor-mcp-6a0b2891)

**Automate Whop Content Rewards clipping with Claude, ChatGPT or any AI agent.**

[HopVisor](https://hopvisor.com) is an MCP server that automates Whop Content Rewards clipping. Add it to Claude, ChatGPT, Claude Code, Codex, Cursor or any AI agent, and ask in plain words.

- **Server address:** `https://mcp.hopvisor.com/mcp` (remote, Streamable HTTP)
- **Sign-in:** Google or email (OAuth), no card needed
- **Setup guide:** [hopvisor.com/mcp-setup](https://hopvisor.com/mcp-setup)
- **Website:** [hopvisor.com](https://hopvisor.com)

## What it does

- **Finds the best Whop clipping campaigns:** filters every live campaign by pay per 1,000 views, budget left, daily spend, minimum views, audience requirements (like Tier 1: US, UK, Canada and Australia), account rules (new account, dedicated page or any account), the social media following of the person or brand behind it, platform, category and more.
- **Answers anything about a campaign:** its rules, pay, budget, how long it should last, and what you need to join.
- **Makes the clips:** gets the campaign's footage, studies its top paid clips, then makes as many different clips as you want, following the campaign's rules.
- **Lets you edit clips in the chat:** trim them, change the hook text, and pick caption styles with a live preview, in apps that can show the editor, like Claude.
- **Shows Content Rewards analytics:** what campaigns pay on TikTok, YouTube, Instagram and X, and which categories have the most budget.

## Try asking

- "Find the best campaign and make 3 clips"
- "Pick a gaming campaign that pays $1/1K minimum and make 5 clips"
- "Find a personal brand with 1M+ Instagram followers and make 6 clips"

## Setup

Setup takes about two minutes. The [setup guide](https://hopvisor.com/mcp-setup) shows every step with screenshots, for computer and phone.

### Claude

1. Open **Plugins**, click **Add**, then **Add custom connector**.
2. Paste `https://mcp.hopvisor.com/mcp` and click **Continue**, then **Add**.
3. Sign in to HopVisor.

### ChatGPT

1. Open [Plugins](https://chatgpt.com/plugins), click **Add**, then **Add custom MCP server**.
2. Name it HopVisor and paste `https://mcp.hopvisor.com/mcp`.
3. Create it as a plugin, then sign in to HopVisor.

### Claude Code

```bash
claude mcp add --transport http hopvisor https://mcp.hopvisor.com/mcp
```

Then type `/mcp` in Claude Code and choose HopVisor to sign in.

### Codex CLI

```bash
codex mcp add hopvisor --url https://mcp.hopvisor.com/mcp
codex mcp login hopvisor
```

### Cursor

Add this to `mcp.json`:

```json
{
  "mcpServers": {
    "hopvisor": {
      "url": "https://mcp.hopvisor.com/mcp"
    }
  }
}
```

### Any other app

Add a remote MCP server with the address above. The app opens the HopVisor sign-in page the first time it connects.

## Works on your computer and your phone

To make clips, use Code in Claude or Codex in ChatGPT. Claude Code and Cursor work too. A normal chat can find campaigns and answer questions.

## Price

Free to start, no card needed: 10 campaign searches and 5 analytics runs a month. Clip creation and unlimited use are in Premium. See [pricing](https://hopvisor.com/pricing).

## Links

- [Live Whop clipping campaigns](https://hopvisor.com/campaigns), updated every hour
- [Setup guide](https://hopvisor.com/mcp-setup)
- [Privacy policy](https://hopvisor.com/privacy)
- [Terms](https://hopvisor.com/terms)
- Support: contact@hopvisor.com

This repository holds the documentation only. The server is hosted by HopVisor, so there is nothing to install.
