# Sway MCP server

Connect [Sway](https://getsway.ai/) to Claude, ChatGPT, Cursor or Claude Code, and run your AI visibility work from the AI you already use.

Sway asks your buyers' questions on ChatGPT, Google AI Overviews and AI Mode, Claude, Gemini and Perplexity, and shows which brands they name. Then it writes the fix for each gap and tests each fix on the prompts it targeted, with a range. Some fixes do not move anything. Sway says so.

With the MCP server, your agent can:

- pull the fix list, most valuable first
- ship a text fix to your site, or make the change in your site's code itself
- mark a fix done so Sway measures it
- ask the engines a buyer question and read who they name
- read the pages AI answers cite, and draft a pitch to get listed on them

The MCP server is on every plan. [Pricing](https://getsway.ai/pricing) · [All agent guides](https://getsway.ai/agents)

## Server address

```
https://app.getsway.ai/api/mcp
```

Chat apps sign in with your Sway account (OAuth). Coding agents use a private link from **Settings, MCP** in Sway, which needs no sign-in step.

## Claude

1. In Claude, open Customize, then Connectors.
2. Click + and choose Add custom connector.
3. Name it Sway, paste `https://app.getsway.ai/api/mcp` as the URL, and click Add.
4. Click Connect, sign in to Sway and click Allow.

Guide: [Sway in Claude](https://getsway.ai/agents/claude)

## ChatGPT

Plus, Pro, Business or Enterprise.

1. Open Settings, then Apps & Connectors, then Advanced settings, and turn on Developer mode.
2. Back in Apps & Connectors, click Create.
3. Name it Sway, paste `https://app.getsway.ai/api/mcp` as the MCP server URL, choose OAuth, and click Create.
4. Sign in to Sway and click Allow.

Guide: [Sway in ChatGPT](https://getsway.ai/agents/chatgpt)

## Cursor

Make a private link in Sway (Settings, MCP), then click Add to Cursor there, or paste this into your Cursor `mcp.json`:

```json
{
  "mcpServers": {
    "sway": { "url": "<your private link>" }
  }
}
```

Guide: [Sway in Cursor](https://getsway.ai/agents/cursor)

## Claude Code

```
claude mcp add --transport http sway <your private link>
```

Guide: [Sway in Claude Code](https://getsway.ai/agents/claude-code)

## Things to ask

- "What should I fix first to show up in ChatGPT answers?"
- "Which pages do AI answers cite for my main buyer question, and am I on them?"
- "Ship the top fix, then tell me when Sway can measure it."
- "Did last month's fixes move anything, with the range?"

## Read more

- [How Sway measures a fix](https://getsway.ai/methods)
- [Every AI visibility number needs a range](https://getsway.ai/blog/ai-visibility-numbers-need-a-range)
- [How to tell which fix worked](https://getsway.ai/blog/which-fix-worked)
- [AI visibility tool or dashboard: what separates one that ships fixes?](https://getsway.ai/blog/ai-visibility-tool-vs-dashboard)
- [Sway vs Profound](https://getsway.ai/vs/profound) · [Sway vs Peec AI](https://getsway.ai/vs/peec) · [Sway vs Otterly](https://getsway.ai/vs/otterly)

Start free for 7 days, no card: [getsway.ai](https://getsway.ai/)
