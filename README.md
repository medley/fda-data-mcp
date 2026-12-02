# FDA MCP server by RegDataLab (fda-data-mcp)

RegDataLab is an [FDA MCP server](https://www.regdatalab.com/fda-mcp-server) for public FDA compliance records (inspections, Form 483s, warning letters, recalls) linked by company and site, for Claude, ChatGPT, any MCP client or API.

Independent; not affiliated with or endorsed by the U.S. FDA.

This is the public install and discovery repo for **RegDataLab – FDA Compliance Data**, the hosted MCP server at https://www.regdatalab.com/mcp. Its read-only tools cover 35 public FDA datasets, including a supplier document check that compares the fields of a supplier's GMP or ISO certificate with public FDA records for the site. A free `submit_feedback` tool sends a note to the RegDataLab team and does not change FDA records. The live tool list is at https://www.regdatalab.com/api. Every FDA record links back to its FDA source. The npm package keeps the name `fda-data-mcp`. The private backend, ingestion system, and production data pipeline are not open-sourced here.

[![Website](https://img.shields.io/badge/website-regdatalab.com-0f172a?style=flat-square)](https://www.regdatalab.com)
[![Connect Guide](https://img.shields.io/badge/docs-connect.md-0369a1?style=flat-square)](https://www.regdatalab.com/connect.md)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-io.github.medley%2Ffda--data-334155?style=flat-square)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.medley/fda-data)

## One question, the whole company family

Ask about a supplier by the name you know. RegDataLab finds the subsidiaries FDA files under other names, then answers across all of them, with a link to the FDA source on every record.

> **You ask:** "Check Baxter as a supplier."

One call to `fda_manufacturing_risk_summary` searches Baxter and 21 linked companies, including Hillrom and Welch Allyn:

| | Across the Baxter family |
|---|---|
| **Sites** | 65 FDA-registered or inspected sites |
| **Inspections** | 201 on record: 103 NAI, 72 VAI, 26 OAI. Latest OAI: Round Lake, IL, April 2026 |
| **Warning letters** | 15, most recent [September 29, 2026](https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/baxter-international-inc-733231-09292026) |
| **Form 483s** | Latest published: [Baxter Healthcare, Round Lake](https://www.fda.gov/media/195554/download) and [Baxter Oncology GmbH](https://www.fda.gov/media/190881/download) |
| **Recalls** | 703 distinct recalls, 324 in the last 5 years |
| **Import alerts** | 1 red-list entry on [Import Alert 66-40](https://www.accessdata.fda.gov/cms_ia/importalert_189.html) (2014) |

From a real answer on November 12, 2026. Searching FDA's own sites for "Baxter" would miss the Hillrom and Welch Allyn records. NAI, VAI and OAI are FDA's inspection outcomes: no action, voluntary action, official action indicated.

## Try it now, no signup

Paste this into a terminal with Claude Code. It uses the shared demo key from the [regdatalab.com](https://www.regdatalab.com) home page:

```bash
claude mcp add regdatalab-demo https://www.regdatalab.com/mcp \
  --transport http \
  --header "Authorization: Bearer fda_demo_GKNDjUOjPbhLZZVPvRHDlY3zP_H3HXzTMRbHVD_I5rg"
```

Then ask: "Check Baxter as a supplier." The shared demo key on the homepage allows 3 credits per IP address (1 live supplier check). For your own account, [sign up free](https://www.regdatalab.com/signup) for 6 free credits (2 supplier checks) after you verify your email (one-time, no monthly refill, no card), or add the URL `https://www.regdatalab.com/mcp` and sign in with your email as shown under [Quick Start](#quick-start).

The same question in ChatGPT, from question to sourced answer:

![A question about Pfizer answered in ChatGPT with RegDataLab: inspections, Form 483s, recalls and warning letters, each with its source](./assets/regdatalab-chatgpt-demo.gif)

Full walkthrough (4 minutes): [regdatalab-chatgpt-review-walkthrough.mp4](https://www.regdatalab.com/videos/regdatalab-chatgpt-review-walkthrough.mp4). No terminal? Look up any company at [regdatalab.com](https://www.regdatalab.com).

![RegDataLab homepage screenshot](./assets/fda-data-mcp-homepage.png)

## Quick Links

- Website: [regdatalab.com](https://www.regdatalab.com)
- MCP endpoint: `https://www.regdatalab.com/mcp`
- Discovery metadata: [`https://www.regdatalab.com/.well-known/mcp.json`](https://www.regdatalab.com/.well-known/mcp.json)
- Connect guide: [regdatalab.com/connect.md](https://www.regdatalab.com/connect.md)
- Product docs: [regdatalab.com/docs](https://www.regdatalab.com/docs)
- Pricing: [regdatalab.com/pricing](https://www.regdatalab.com/pricing)
- Signup: [regdatalab.com/signup](https://www.regdatalab.com/signup)
- Changelog: [CHANGELOG.md](./CHANGELOG.md)
- Current tool list: [regdatalab.com/api](https://www.regdatalab.com/api)
- Postman workspace with ready-made calls: [RegDataLab FDA Compliance Data](https://www.postman.com/regdatalab-3864502/regdatalab-fda-compliance-data)
- Free CSV dataset (FDA warning letters and OAI inspections, 2021-2026, CC0): [Hugging Face](https://huggingface.co/datasets/regdatalab-org/fda-warning-letters-oai-inspections) and [Kaggle](https://www.kaggle.com/datasets/regdatalab/fda-warning-letters-and-oai-inspections-2021-2026)
- Wrapper package source: [`package.json`](./package.json)
- Prompt library: [prompts/](./prompts/)

## What It Does

RegDataLab gives AI agents structured access to FDA data for questions like:

- Which facilities does this company operate?
- Has FDA inspected them recently?
- Were those inspections `NAI`, `VAI`, or `OAI`, and what did the Form 483s cite?
- Are there warning letters, recalls, import alerts, import refusals or debarments?
- What does FDA show for 510(k), PMA, Drugs@FDA, NDC, and related regulatory records?

The strongest current use case is **manufacturing and compliance intelligence** for pharma, biotech, and medtech teams.

## Quick Start

The hosted endpoint is `https://www.regdatalab.com/mcp`. Pick the first path your client supports:

1. **OAuth sign-in** (claude.ai, Claude Desktop, Claude Code, ChatGPT, Cursor, VS Code, Codex and other OAuth-capable clients): add the URL `https://www.regdatalab.com/mcp` and sign in with your email on the RegDataLab page. No API key needed.
2. **Authorization header** (CI, scripts, the OpenAI API, Cline and other clients without sign-in): send `Authorization: Bearer YOUR_API_KEY`. Cline also needs `"type": "streamableHttp"`. See [Cline](#cline).
3. **npx wrapper** (stdio-only clients): set `FDA_DATA_API_KEY`.

Never put an API key in a URL: the server refuses a key in the query string. The canonical, current client steps are in the [connect guide](https://www.regdatalab.com/connect.md).

### Plugin with workflow skills (Claude Code, Cursor)

The [RegDataLab plugin](plugins/regdatalab) bundles this connector with five workflow skills: supplier due diligence, facility inspection brief, recall and warning letter check, changes since last review, and company match check. In Claude Code:

```
/plugin install regdatalab --marketplace medley/fda-data-mcp
```

### claude.ai, Claude Desktop and Cowork

RegDataLab is listed in Claude's connector directory.

1. Open **Customize > Connectors** and search for RegDataLab under **Discover**, or choose **Add custom connector** and enter only `https://www.regdatalab.com/mcp`. On Team and Enterprise plans an owner adds it in **Organization settings > Connectors**, then members click **Connect**.
2. Sign in with your email on the RegDataLab page and approve read-only access. No API key needed.
3. Turn it on in a chat under **+ > Connectors**.

### ChatGPT

RegDataLab is not in ChatGPT's app directory yet, so add it as a custom MCP server: on chatgpt.com open **Plugins**, click **Add**, choose **Add custom MCP server**, enter only `https://www.regdatalab.com/mcp` with Authentication set to **OAuth**, and sign in with your email on the RegDataLab page (no API key needed). Your plan or workspace must allow custom MCP servers. Then type `@RegDataLab` in a chat.

### Claude Code

```bash
claude mcp add --transport http --scope user regdatalab https://www.regdatalab.com/mcp
```

Run `/mcp`, pick `regdatalab` and choose **Authenticate**. For CI or a machine with no browser, send the key as a header instead:

```bash
claude mcp add regdatalab https://www.regdatalab.com/mcp \
  --transport http \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --scope user
```

### Cursor

Add to `~/.cursor/mcp.json`, then open **Settings > MCP** and click **Connect**:

```json
{
  "mcpServers": {
    "regdatalab": {
      "url": "https://www.regdatalab.com/mcp"
    }
  }
}
```

To use an API key instead of signing in (Cursor expands `${env:VAR}`):

```json
{
  "mcpServers": {
    "regdatalab": {
      "url": "https://www.regdatalab.com/mcp",
      "headers": { "Authorization": "Bearer ${env:REGDATALAB_API_KEY}" }
    }
  }
}
```

### VS Code

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_MCP-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=regdatalab&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fwww.regdatalab.com%2Fmcp%22%7D)

Or add to `.vscode/mcp.json` or your user `mcp.json` (the key is `servers`):

```json
{
  "servers": {
    "regdatalab": {
      "type": "http",
      "url": "https://www.regdatalab.com/mcp"
    }
  }
}
```

### Codex CLI, Codex IDE extension and ChatGPT desktop

```bash
codex mcp add regdatalab --url https://www.regdatalab.com/mcp
codex mcp login regdatalab
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "regdatalab": {
      "serverUrl": "https://www.regdatalab.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### Cline

Get a key at [regdatalab.com/signup](https://www.regdatalab.com/signup). Add this to `~/.cline/data/settings/cline_mcp_settings.json`, or open Cline's MCP Servers UI, choose **Streamable HTTP** on the Remote Servers tab, and enter the same URL and header:

```json
{
  "mcpServers": {
    "regdatalab": {
      "type": "streamableHttp",
      "url": "https://www.regdatalab.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Set `"type": "streamableHttp"` explicitly. Cline defaults to the legacy SSE transport when `type` is missing, and an SSE GET to `https://www.regdatalab.com/mcp` returns 405. Write the key in the header as plain text, `Bearer YOUR_API_KEY` with your key in place of `YOUR_API_KEY`. If the file already has other servers, add `regdatalab` under `mcpServers` and leave those entries in place.

From a shell (`--transport http` is the flag in Cline's current docs, and it saves `"type": "streamableHttp"`):

```bash
cline mcp add regdatalab https://www.regdatalab.com/mcp \
  --transport http \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --yes
```

Then ask: "Check Baxter as a supplier." You should see facility and compliance records with FDA source links.

### OpenAI API (Responses)

```python
from openai import OpenAI

client = OpenAI()
response = client.responses.create(
    model="gpt-4.1",
    tools=[{
        "type": "mcp",
        "server_label": "regdatalab",
        "server_url": "https://www.regdatalab.com/mcp",
        "require_approval": "never",  # tools are read-only
        "headers": {"Authorization": "Bearer YOUR_API_KEY"},
    }],
    input="Give me a manufacturing risk summary for Pfizer",
)
print(response.output_text)
```

### Generic MCP clients

- URL: `https://www.regdatalab.com/mcp` (Streamable HTTP)
- Auth: OAuth 2.1 with PKCE S256 and dynamic client registration (scope `fda:read`), or the header `Authorization: Bearer YOUR_API_KEY` (or `x-api-key`)
- Persist the `Mcp-Session-Id` returned by `initialize`
- Discovery file: `https://www.regdatalab.com/.well-known/mcp.json`

### npx wrapper (stdio-only clients)

For clients that can only start a local command (needs Node.js 18 or later). In Claude Desktop, the connector you add in claude.ai already appears with nothing to install; use this only for a local stdio setup, such as `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "regdatalab": {
      "command": "npx",
      "args": ["-y", "fda-data-mcp"],
      "env": {
        "FDA_DATA_API_KEY": "YOUR_API_KEY"
      }
    }
  }
}
```

Config file location:
- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`

Or from a shell: `FDA_DATA_API_KEY=YOUR_API_KEY npx -y fda-data-mcp`

The wrapper is a zero-dependency stdio-to-HTTP proxy:

- source: [`bin/fda-data-mcp.js`](./bin/fda-data-mcp.js)
- proxy: [`lib/stdio-proxy.js`](./lib/stdio-proxy.js)

The version on npm can lag this repo; see [CHANGELOG.md](./CHANGELOG.md) for what each published version contains.

If you do not have an API key yet, sign up at [regdatalab.com/signup](https://www.regdatalab.com/signup). Free plan: 6 free credits (2 supplier checks) after you verify your email. One-time, no monthly refill. No card.

## Example Prompts

- `Give me a manufacturing risk summary for Pfizer.`
- `Show recent VAI and OAI inspections for Moderna.`
- `Summarize recalls, compliance actions, and import refusals for Thermo Fisher.`
- `What does FDA have on this company across facilities, inspections, and enforcement?`

## Data Coverage

RegDataLab reads 35 public FDA datasets, including:

- FDA inspections and inspection classifications (NAI, VAI, OAI)
- Form 483 citations by CFR section
- warning letters, untitled letters and other compliance actions
- recalls and enforcement reports
- import alerts and import refusals
- debarments
- facility registrations and product listings (drugs and devices)
- 510(k) clearances, De Novo grants and PMA approvals
- Drugs@FDA, NDC directory, NSDE and drug labels
- device classification and UDI records
- drug and device shortages
- adverse event reports
- MES, QMS and LIMS software vendor evidence (`software_*` tools)

`submit_feedback` is separate from those FDA and data tools. It lets a user or their assistant send feedback to the RegDataLab team (`bug`, `data_issue`, `feature_request`, `praise`, or `other`), costs 0 credits, and does not change FDA records.

Company lookups match legal names, former names and common short names (for example "Philips"), and can widen to a company's corporate family.

For the current tool list and dataset freshness, use:

- [API page](https://www.regdatalab.com/api) (authoritative tool list)
- [Docs](https://www.regdatalab.com/docs)
- [Status](https://www.regdatalab.com/status)

## Auth and Pricing

- Sign up for an API key at [regdatalab.com/signup](https://www.regdatalab.com/signup)
- OAuth-capable clients (including claude.ai and ChatGPT): add the URL `https://www.regdatalab.com/mcp` and sign in with your email on the RegDataLab page. No API key needed
- Other HTTP clients: send the `Authorization: Bearer YOUR_API_KEY` header
- The npx wrapper: set `FDA_DATA_API_KEY=YOUR_API_KEY`
- Never put a key in a URL or in an issue report
- A supplier risk summary (`fda_manufacturing_risk_summary`) costs 3 credits; most tools cost 1. `submit_feedback` is free (0 credits), and calls that fail on bad input or a server error are free
- Free plan: 6 free credits (2 supplier checks) after you verify your email. One-time, no monthly refill. No card
- Paid plans are listed at [regdatalab.com/pricing](https://www.regdatalab.com/pricing)

## Why This Repo Exists

This repo is intentionally public and lightweight so it can serve as:

- the GitHub landing page for the hosted MCP
- a stable place for setup examples
- the home of the official MCP Registry entry ([`server.json`](./server.json), see [REGISTRY.md](./REGISTRY.md)) and the `fda-data-mcp` npm wrapper

The production backend and ingestion engine live separately.

## Data source and independence

RegDataLab is an independent data product, not affiliated with, endorsed by, or sponsored by the U.S. Food and Drug Administration. Data provided by the U.S. Food and Drug Administration, through openFDA and other public FDA sources. RegDataLab does not provide medical advice. RegDataLab is operated by Wasatch Crest Holdings LLC.

## Support

- Docs: [regdatalab.com/docs](https://www.regdatalab.com/docs)
- Connect: [regdatalab.com/connect.md](https://www.regdatalab.com/connect.md)
- Email: [hello@regdatalab.com](mailto:hello@regdatalab.com)

## Security

If you find a security issue, do not open a public issue. Use the policy in [SECURITY.md](./SECURITY.md).
