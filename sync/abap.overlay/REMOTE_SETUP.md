# ABAP MCP Self-Hosted Setup

This guide is for `abap-mcp-server` (ABAP-focused downstream repository).

Use a company-managed instance for internal searches and proprietary ABAP
code. Block `mcp-abap.marianzeis.de` and `mcp-sap-docs.marianzeis.de` over
HTTP and HTTPS where managed MCP clients make their connections.

The server runs `abap_lint` locally. Set `includeOnline=false` to search the
local index. Deny server runtime egress when all tools must stay offline.

## Cursor Configuration

```json
{
  "mcpServers": {
    "abap-mcp-local": {
      "url": "http://127.0.0.1:3124/mcp"
    }
  }
}
```

## Local Run

```bash
npm ci
npm run setup
npm run build
npm run start:streamable
```

Default ABAP streamable port:

- `3124`

## Available Tools

- `search`
- `fetch`
- `abap_feature_matrix`
- `abap_lint`

## Notes

- `abap-mcp-server` is synchronized from `mcp-sap-docs` upstream.
- Pushes to `abap-mcp-server/main` trigger its deployment workflow.
