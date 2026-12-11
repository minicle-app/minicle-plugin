# Installing Minicle Remote MCP (`api.minicle.app`)

Minicle exposes a public, stateless Streamable HTTP MCP server at `https://api.minicle.app/mcp` (16 ad-free consumer/creator tools + 5 self-contained `ui://minicle/*` interactive widget resources).
No local runtime, Docker container, Python package, or API key is required for the 9 keyless read-only public tools.
Optional personal & merchant tools (`get_my_library`, `save_to_my_library`, `get_my_rooms`, `create_shared_room`, `get_my_maker_profile`, `publish_my_miniapp`, `apply_seller_onboarding`) use OAuth 2.1 Authorization Code + PKCE (S256) with RFC 7591 Dynamic Client Registration and HTTPS Client ID Metadata Documents (CIMD).
Korea-only affiliate discovery tools are served separately on `https://api.minicle.app/mcp/commerce`.

## Configuration

Add the following entry to your MCP settings (`mcpServers`):

```json
{
  "mcpServers": {
    "minicle": {
      "type": "streamableHttp",
      "url": "https://api.minicle.app/mcp"
    }
  }
}
```

Or for clients using `"type": "http"`:

```json
{
  "mcpServers": {
    "minicle": {
      "type": "http",
      "url": "https://api.minicle.app/mcp"
    }
  }
}
```

## Verification

1. List resources (`resources/list`) and confirm all 5 `ui://minicle/*` shells (`store`, `runner`, `data`, `personal`, `seller-onboarding`) return `text/html;profile=mcp-app`.
2. List tools (`tools/list`) and confirm `search_miniapps`, `open_miniapp`, `list_dashboard_packs`, `open_dashboard_pack`, `build_custom_pack`, `list_data_connectors`, `query_external_data`, `get_design_kit`, and `validate_miniapp_draft` are available keyless.
3. Test a read-only query: call `search_miniapps` with `{"q": "budget", "lang": "en", "region": "GLOBAL", "limit": 3}`.
4. No environment secrets or API keys are needed. Users only sign in via OAuth 2.1 consent (`https://minicle.app/oauth/authorize`) when invoking a personal or seller tool.
