# Self-Hosted Setup

This guide reflects the current upstream model:

- Upstream codebase: `mcp-sap-docs`
- Variant behavior: `sap-docs` or `abap`
- ABAP repository sync target: `abap-mcp-server`

## Self-Host From This Repository

```bash
npm ci
MCP_VARIANT=sap-docs npm run setup
MCP_VARIANT=sap-docs npm run build
MCP_VARIANT=sap-docs npm run start:streamable
```

Defaults for `sap-docs`:

- streamable MCP: `http://127.0.0.1:3122/mcp`
- health: `http://127.0.0.1:3122/health`

Run ABAP-focused profile from same codebase:

```bash
MCP_VARIANT=abap npm run setup
MCP_VARIANT=abap npm run build
MCP_VARIANT=abap npm run start:streamable
```

Defaults for `abap`:

- streamable MCP: `http://127.0.0.1:3124/mcp`
- health: `http://127.0.0.1:3124/health`

## Network Controls

Configure managed MCP clients to use the loopback endpoint or an approved
internal MCP URL. Block `mcp-sap-docs.marianzeis.de` and
`mcp-abap.marianzeis.de` over HTTP and HTTPS in the company proxy or firewall
where the MCP client makes its connections. Verify that the internal
`/health` endpoint responds and that the public hosts are denied from the
same client environment. Use synthetic ABAP for the internal lint smoke test.

`abap_lint` processes code in the self-hosted server. The `search` tool can
send query text to SAP Help, SAP Community, and Software Heroes by default.
Set `includeOnline=false` for local-index searches. To enforce offline
operation for all tools, deny runtime network egress for the server. Build
the image and documentation index before applying that control.

## PM2 Deployment

`ecosystem.config.cjs` is variant-aware and reads:

- `MCP_VARIANT` env var, then
- `.mcp-variant`

Then it configures process names, ports, and deploy path from `config/variants/<variant>.json`.

Example:

```bash
MCP_VARIANT=sap-docs pm2 start ecosystem.config.cjs
MCP_VARIANT=abap pm2 start ecosystem.config.cjs
```

## Docker Deployment

Build and run by variant:

```bash
# sap-docs
docker build --build-arg MCP_VARIANT=sap-docs -t mcp-sap-docs .
docker run --rm -p 127.0.0.1:3122:3122 -e MCP_VARIANT=sap-docs -e MCP_PORT=3122 mcp-sap-docs

# abap
docker build --build-arg MCP_VARIANT=abap -t abap-mcp-server .
docker run --rm -p 127.0.0.1:3124:3124 -e MCP_VARIANT=abap -e MCP_PORT=3124 abap-mcp-server
```

For an offline ABAP server, configure your MCP client to run this command
over stdio:

```bash
docker run --rm -i --network none --no-healthcheck \
  -e MCP_VARIANT=abap abap-mcp-server node dist/src/server.js
```

## SAP BTP Cloud Foundry Deployment

For the `sap-docs` variant on SAP BTP Cloud Foundry, deploy the maintained
prebuilt image with MTA:

```bash
cp mta-overrides.mtaext.example mta-overrides.mtaext
$EDITOR mta-overrides.mtaext
npm run btp:deploy:mta
```

If your organization requires its own registry or controlled build pipeline,
build and publish an equivalent image first, then set that image in
`mta-overrides.mtaext`.

For a fast trial without MTA:

```bash
cf push -f manifest-btp-cf-sap-docs.yml
```

See `docs/BTP-CF-DEPLOYMENT.md` for full guidance, including image options,
resource defaults, MTA deployment, manual refresh, and daily Job Scheduler
refresh setup.

## One-Way Sync to `abap-mcp-server`

Automated in upstream via:

- `.github/workflows/sync-to-abap-main.yml`
- `scripts/sync-to-abap.sh`

Set this secret in `mcp-sap-docs` repository settings:

- `ABAP_REPO_SYNC_TOKEN`

Behavior:

- On push to `main`, upstream syncs into `abap-mcp-server/main`
- Workflow skips if commit message contains `[skip-sync]`
- ABAP repo deploy-on-push workflow remains the deployment trigger

## Cursor MCP Config Example

```json
{
  "mcpServers": {
    "sap-docs-local": {
      "url": "http://127.0.0.1:3122/mcp"
    }
  }
}
```

For ABAP local variant, use `http://127.0.0.1:3124/mcp`.
