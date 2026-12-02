# Rivo EDI MCP

Rivo (Rivo EDI, [rivoedi.com](https://rivoedi.com)) is simple, self-serve agentic EDI. Set up once for unlimited trading partners — run it yourself, or let AI agents run it all for you. Works with NetSuite and your existing stack. Let your EDI flow.

This repository is listing and install metadata only. It does not contain Rivo product source. The MCP server is the hosted endpoint below.

Rivo at rivoedi.com is an EDI platform. It is not affiliated with rivo.io (a Shopify loyalty app).

## Connect

- MCP URL: `https://rivoedi.com/api/mcp`
- Transport: Streamable HTTP
- Auth: OAuth 2.0 (authorization code with S256 PKCE; dynamic client registration is supported)
- Docs: [rivoedi.com/mcp](https://rivoedi.com/mcp)
- Site: [rivoedi.com](https://rivoedi.com/)
- Official MCP Registry name: `com.rivoedi/rivo`

In an MCP client that supports remote Streamable HTTP and OAuth, add the server URL and sign in to Rivo. Approve only the workspace, environment, and scopes you intend to use.

### Cursor

This repo is a Cursor plugin. The root `mcp.json` points at the hosted server. After you install the plugin or add the URL, Cursor starts the OAuth sign-in flow. You can also add `https://rivoedi.com/api/mcp` by hand in Cursor MCP settings.

### Other clients

Use the same URL in any client that supports Streamable HTTP and OAuth, for example Claude, VS Code, Cline, or Docker Desktop's MCP Toolkit.

## What the server can do

After you approve a workspace, an agent can:

- Inspect orders and document status
- Validate and map X12 850 purchase orders, 855 acknowledgments, 856 advance ship notices, and 810 invoices
- Prepare outbound documents for review
- Help onboard trading partners by configuring and testing connections and document requirements
- Connect ERP orders, including NetSuite orders, to retail trading partners

Individual tool names are returned by the server after you sign in. Review those descriptions before calling a tool.

Scopes: `mcp:read` (inspect records and settings), `mcp:build` (build, preview, and validate maps or documents), `mcp:write` (save allowed changes), `mcp:live` (authorize permitted live operations such as sending a document). A connection is bound to the approved workspace and environment. Some actions also require explicit confirmation.

## Support

[support@rivoedi.com](mailto:support@rivoedi.com)

The files in this repository are licensed under MIT. That license covers this listing metadata only, not the hosted Rivo service.
