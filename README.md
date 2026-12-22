# AssessorSearch MCP Server

U.S. property records for AI assistants: owners, taxes, deeds, mortgages, permits and comps by address or APN.

Connect to the hosted server at **https://mcp.assessorsearch.com/mcp** using Streamable HTTP. There is no server package to install or run locally.

Sign in with your AssessorSearch account through OAuth. MCP access is included with Pro (300 credits a month) and every Property Data API plan. MCP stops at your included credits and never adds charges. [See plans and pricing](https://assessorsearch.com/pricing).

[Setup guide](https://assessorsearch.com/mcp) · [Property Data API](https://assessorsearch.com/property-data-api) · [API documentation](https://assessorsearch.com/property-data-api/docs)

## Tools and credits

The server provides eight read-only tools. It retrieves property records and account usage; property queries can consume credits.

| Tool | What it returns | Credits |
| --- | --- | --- |
| `get_account_usage` | Your active API plan and current-period credit usage | 0 |
| `resolve_property` | A core property record from an address or APN plus county FIPS; uncertain matches return candidates for clarification | 1 for a confident match; 0 for candidates or no match |
| `get_property_core` | The core assessor record for a confirmed property ID | 1 when a record is returned |
| `get_property_transactions` | Recorded deeds and transfers for a confirmed property ID | 3 when rows are returned; otherwise 0 |
| `get_property_mortgages` | Mortgages and liens for a confirmed property ID | 3 when rows are returned; otherwise 0 |
| `get_property_permits` | Building permits for a confirmed property ID, where county coverage exists | 3 when rows are returned; otherwise 0 |
| `get_property_comparable_sales` | Comparable sales for a confirmed property ID | 3 when rows are returned; otherwise 0 |
| `get_property_comparable_rentals` | Comparable rentals for a confirmed property ID | 3 when rows are returned; otherwise 0 |

Core records include available owner and mailing-address fields, APN, assessed value, property taxes, beds, baths, square footage and last sale. Field availability and record dates vary by county and property.

Start with `resolve_property`. An APN lookup also needs the five-digit county FIPS code. If the result contains candidates, clarify the property before requesting more data. Request deeds, mortgages, permits or comps only when you need that category; each successful detail request has its own credit charge. On API plans, MCP and REST API requests share one credit pool. MCP stops at your included credits and never adds charges.

## Connect your client

These instructions use each client's documented remote-MCP setup. Client versions, account plans and workspace policies can affect availability. Complete OAuth sign-in with AssessorSearch when prompted.

### Claude Code

```bash
claude mcp add --transport http assessorsearch https://mcp.assessorsearch.com/mcp
```

Run `/mcp` inside Claude Code, select AssessorSearch and follow the sign-in flow. [Claude Code MCP documentation](https://code.claude.com/docs/en/mcp).

### Claude Desktop

Add a custom remote connector through **Customize → Connectors** in your Claude account. Enter:

```text
Name: AssessorSearch
Remote MCP server URL: https://mcp.assessorsearch.com/mcp
Authentication: OAuth
```

Choose sign-in and, if prompted for an OAuth client method, automatic registration. Connect your AssessorSearch account, then enable the connector for your conversation. Team and Enterprise workspaces may require an owner to add it first. [Claude remote-connector instructions](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

### ChatGPT

In [ChatGPT Plugins](https://chatgpt.com/plugins), choose **+ → Add custom MCP server**, then enter:

```text
Name: AssessorSearch
Description: Look up U.S. property owners, taxes, deeds, mortgages, permits and comps.
MCP server URL: https://mcp.assessorsearch.com/mcp
Authentication: OAuth
```

Complete sign-in, review the discovered tools and create the plugin. Install it and select it with `@` in a new conversation. Account and workspace policies apply. [OpenAI's custom MCP setup instructions](https://developers.openai.com/plugins/deploy/connect-chatgpt).

### Cursor

Add this entry to `.cursor/mcp.json` in your project, or `~/.cursor/mcp.json` for all projects:

```json
{
  "mcpServers": {
    "assessorsearch": {
      "url": "https://mcp.assessorsearch.com/mcp"
    }
  }
}
```

Open Cursor's MCP settings and complete OAuth sign-in. [Cursor MCP documentation](https://cursor.com/docs/mcp).

### Gemini CLI

Add this entry to `~/.gemini/settings.json`, merging it with any existing settings:

```json
{
  "mcpServers": {
    "assessorsearch": {
      "httpUrl": "https://mcp.assessorsearch.com/mcp"
    }
  }
}
```

Start Gemini CLI and run `/mcp auth assessorsearch` to sign in. This configuration is for Gemini CLI. [Gemini CLI MCP documentation](https://geminicli.com/docs/tools/mcp-server/).

## Example questions

- “Who owns 123 Main St, Raleigh, NC? If there are multiple matches, ask me to confirm the property.”
- “Show the deed history for APN [parcel number] in county FIPS [five-digit code].”
- “Pull comparable sales for [full street address, city, state and ZIP].”

Replace bracketed text with the property you want to research. These are example requests, not claims about a particular property's records.

## Authentication

The server uses OAuth with PKCE. It advertises the `profile` scope and Clerk as its authorization server at `https://clerk.assessorsearch.com`. Clients can discover the settings through [protected-resource metadata](https://mcp.assessorsearch.com/.well-known/oauth-protected-resource/mcp).

Tool discovery and tool calls currently require authentication. A Pro or Property Data API plan is required to use the tools. You do not need to copy an API key into these configurations.

## About this repository

This repository contains connection instructions and tool reference for AssessorSearch's hosted MCP server, version **0.3.0**. It does not contain the server implementation or property datasets.

The documentation and configuration files in this repository are available under the [MIT License](LICENSE). The hosted service and property data remain subject to [AssessorSearch's terms](https://assessorsearch.com/terms).

Questions or corrections: [hello@assessorsearch.com](mailto:hello@assessorsearch.com).
