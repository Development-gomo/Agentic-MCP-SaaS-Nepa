# Nepa MCP server

Standalone MCP server exposing Nepa's agent REST API.

## Local development

```sh
npm ci
npm run build
npm start
```

## Render

Connect a Render Node web service to `Development-gomo/Agentic-MCP-SaaS-Nepa` with:

- Branch: `main`
- Root directory: leave blank (the MCP project is at the repository root)
- Build command: `npm ci && npm run build`
- Start command: `npm start`
- Health check path: `/health`

Environment variables:

- `NEPA_API_BASE`: defaults to `https://nepa.com/agent/v1`; set to the intended Nepa API URL if different.
- `NEPA_MCP_SHARED_SECRET`: optional shared secret matching the API's `NEPA_MCP_SHARED_SECRET` constant. Configure directly in Render, never commit it.
- `API_TIMEOUT_MS`: optional request timeout, defaults to `10000`.
- `PORT`: supplied by Render.

The MCP endpoint is `https://<your-render-host>/mcp`. The server also exposes `/health` and `/tools`.
