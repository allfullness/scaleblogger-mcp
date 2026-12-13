# ScaleBlogger MCP

[![AllMCPs](https://allmcps.com/api/badge/scaleblogger?style=directory)](https://allmcps.com/mcp/scaleblogger?verify=93cc5854-36dd-47d6-9b16-61662082d953)

Public connection documentation and registry metadata for the hosted ScaleBlogger MCP server.

The ScaleBlogger application and hosted MCP service are closed source. This repository intentionally contains only public integration documentation and machine-readable metadata; it contains no application source code, secrets, credentials, or customer data.

## Hosted server

- MCP endpoint: `https://app.scaleblogger.com/api/mcp`
- Transport: Streamable HTTP
- Server card: `https://app.scaleblogger.com/.well-known/mcp.json`
- Public guide: `https://app.scaleblogger.com/mcp-guide.txt`
- Developer documentation: <https://scaleblogger.com/developers>

The endpoint uses dynamic tool discovery. Available tools depend on the authenticated customer, website access, plan, and credential scopes.

## Authentication

ScaleBlogger supports two customer authentication methods:

1. OAuth 2.1 with PKCE, dynamic client registration, refresh-token rotation, and protected-resource metadata.
2. Customer-scoped bearer API keys created in ScaleBlogger Developer Settings.

Do not embed access tokens or API keys in client configuration files committed to source control.

## Generic client configuration

For MCP clients that support remote Streamable HTTP servers, configure:

```json
{
  "mcpServers": {
    "scaleblogger": {
      "type": "streamable-http",
      "url": "https://app.scaleblogger.com/api/mcp"
    }
  }
}
```

Client-specific configuration shape varies. Use the public guide at `https://app.scaleblogger.com/mcp-guide.txt` for current setup instructions.

## Registry metadata

[`server.json`](./server.json) is the machine-readable MCP server card for this hosted server. The production server also serves the same discovery metadata at `https://app.scaleblogger.com/.well-known/mcp.json`.

## License

The documentation and metadata in this repository are MIT-licensed. This repository license does not license the closed-source ScaleBlogger application or hosted service.

## Security and maintainer contact

Report security or integration concerns to `mcp@scaleblogger.com`. Do not include secrets, access tokens, customer data, or exploit payloads in public issues.
