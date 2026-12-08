# Rubric by GoGoChimp: MCP server

Rubric audits how ready each page of your website is for AI search (ChatGPT, Perplexity, Google AI Overviews, Gemini, Copilot and Claude). This hosted MCP server lets your AI assistant read your Rubric audits, pull the ranked fixes, start a re-crawl and check a draft before you publish.

This repository documents the server. The server itself is hosted by GoGoChimp; there is nothing to install or run.

- **Endpoint:** `https://rubric.gogochimp.com/api/mcp` (Streamable HTTP)
- **Registry name:** `com.gogochimp/rubric`
- **Docs:** https://rubric.gogochimp.com/docs/mcp
- **Website:** https://rubric.gogochimp.com

## What it does

Rubric crawls each page twice: as raw HTML, the way most AI assistants read it, and fully rendered, the way Google does. It scores each page from 0 to 100 and shows readiness separately for each AI engine. The score is an estimate from on-page, structural and technical signals.

Through MCP, your assistant can:

- list your audits and open a scorecard, a single page or the full page list
- get the ranked action plan, optionally re-ranked for one AI engine, and the pages each fix applies to
- compare two crawls and see what improved or regressed
- start a crawl and check its progress
- check a draft before you publish it
- get the exact change for one failing check, then re-crawl the changed pages to confirm the fix

Rubric's engine computes every number. Your assistant reads them and does not make up scores. The server only reaches your own data. It cannot change your account, settings or billing, and it cannot delete anything.

## Tools

| Tool | What it does |
|---|---|
| `list_audits` | List your audits |
| `get_audit` | Scorecard for one audit |
| `list_pages` | Pages in an audit with their scores |
| `get_page` | One page in detail |
| `get_action_plan` | Ranked fixes, optionally for one AI engine |
| `get_affected_pages` | Pages a fix applies to |
| `compare_audits` | Compare two audits side by side |
| `what_changed` | Page-by-page changes between two audits of a site |
| `get_history` | Score history for a site or one page |
| `get_benchmark` | Rubric's target score and the typical scores of checked sites |
| `start_crawl` | Start a new crawl |
| `crawl_status` | Progress of a crawl |
| `check_draft` | Check draft content before publishing |
| `explain_answer` | Compare your page with the pages an AI answer cited, passage by passage |
| `explain_check` | What one check means, how it is scored and how to fix it |
| `get_fix` | The exact change for one failing check |
| `verify_fix` | Re-crawl changed pages to confirm a fix |
| `rubric_help` | Help on using Rubric |

## Connect

You need a Rubric account. A free account works and needs no card: https://rubric.gogochimp.com

**Claude and ChatGPT:** add `https://rubric.gogochimp.com/api/mcp` as a custom connector and sign in with your Rubric account (OAuth).

**Clients without OAuth:** create an API key on the MCP page in your Rubric account and send it as `Authorization: Bearer <key>`.

### VS Code and GitHub Copilot (`.vscode/mcp.json`)

```json
{
  "inputs": [
    { "type": "promptString", "id": "rubric_api_key", "description": "Rubric API key", "password": true }
  ],
  "servers": {
    "rubric": {
      "type": "http",
      "url": "https://rubric.gogochimp.com/api/mcp",
      "headers": { "Authorization": "Bearer ${input:rubric_api_key}" }
    }
  }
}
```

### Cursor and other JSON clients

```json
{
  "mcpServers": {
    "rubric": {
      "url": "https://rubric.gogochimp.com/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_RUBRIC_API_KEY" }
    }
  }
}
```

### Claude Code

```
claude mcp add --transport http rubric https://rubric.gogochimp.com/api/mcp
```

Claude Code opens the sign-in page. To use an API key instead, add `--header "Authorization: Bearer YOUR_RUBRIC_API_KEY"`.

## Example prompts

- "List my Rubric audits and show the scorecard for the latest one."
- "What are the top five fixes for Perplexity on my site, and which pages do they affect?"
- "Check this draft before I publish it."
- "I fixed the FAQ markup on /pricing. Verify the fix."

## Support

info@gogochimp.com · Privacy: https://rubric.gogochimp.com/legal/privacy · Terms: https://rubric.gogochimp.com/legal/terms