# ABWatcher MCP server

[![ABWatcher MCP connector](https://glama.ai/mcp/connectors/com.abwatcher/abwatcher/badges/score.svg)](https://glama.ai/mcp/connectors/com.abwatcher/abwatcher)

Ask your AI agent what any of 1,000+ high-converting brands is A/B testing, which testing tools they run, and which conversion plays they use.

[ABWatcher](https://www.abwatcher.com/?utm_source=github&utm_medium=agent&utm_campaign=sf-agent-abwatcher-github) watches the public pages of 1,000+ brands, catches the A/B tests they run, and explains each one: what changed, the likely hypothesis and a takeaway. This is ABWatcher as a hosted MCP server, so Claude Code, Cursor, Codex and any MCP client can search that data. There is nothing to install.

- **Server URL:** `https://www.abwatcher.com/api/mcp`
- **Transport:** Streamable HTTP
- **Auth:** `Authorization: Bearer <your API key>`

## 1. Get an API key

Sign up at [abwatcher.com](https://www.abwatcher.com/signup?utm_source=github&utm_medium=agent&utm_campaign=sf-agent-abwatcher-github) (free), then open **Settings, API keys** and create a key. Every plan gets keys; a key sees what your plan sees.

## 2. Connect your agent

**Claude Code**

```sh
claude mcp add --transport http abwatcher https://www.abwatcher.com/api/mcp \
  --header "Authorization: Bearer $ABWATCHER_API_KEY"
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "abwatcher": {
      "url": "https://www.abwatcher.com/api/mcp",
      "headers": { "Authorization": "Bearer <your API key>" }
    }
  }
}
```

**Codex** (`~/.codex/config.toml`, with `ABWATCHER_API_KEY` exported in your shell)

```toml
[mcp_servers.abwatcher]
url = "https://www.abwatcher.com/api/mcp"
bearer_token_env_var = "ABWATCHER_API_KEY"
```

Any other client that speaks Streamable HTTP: use the server URL and send the key as a Bearer token.

## 3. Ask

- What is Ally testing on its home page right now?
- Which SaaS brands run Optimizely, and what are they testing on pricing pages?
- Give me five conversion plays for a signup page, with the brand behind each.

## Tools

All read-only.

| Tool | What it does |
|---|---|
| `search_tests` | A/B tests caught on brands' pages, newest first. Filter by brand, surface (hero, pricing, cta, form...), page type or testing tool. |
| `get_test` | One test: what changed, the likely hypothesis, the takeaway, the testing tools found, both screenshots. |
| `search_brands` | Brands watched, most detected tests first. Filter by name, domain or industry. |
| `get_brand` | One brand: its tags, the testing tools found on its pages (Optimizely, VWO, Adobe Target...) and its recent tests. |
| `who_uses_tool` | Brands where a testing tool was found. |
| `list_plays` | Conversion plays caught on brands' pages (social proof, urgency, calculators, signup flows...), rarest first. |

## Plans and limits

A key reads exactly what its ABWatcher workspace sees. On the Free plan, tests appear 30 days after they are detected and plays are capped; Basic and Pro see the live feed. 60 requests a minute per key. [Pricing](https://www.abwatcher.com/pricing).

## REST API

The same data is available over REST at `https://www.abwatcher.com/api/v1`. Full reference: [abwatcher.com/docs/api](https://www.abwatcher.com/docs/api).

## Support

hello@abwatcher.com
