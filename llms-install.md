# Installing Minicle Remote MCP (`api.minicle.app`)

Minicle exposes a public, stateless Streamable HTTP MCP server at `https://api.minicle.app/mcp`. `tools/list` returns **31 tools** — the 9 keyless read-only tools plus 22 OAuth 2.1 tools (11 personal/merchant + 2 mini-app state + 9 shared room) — alongside 5 self-contained `ui://minicle/*` interactive widget resources.
No local runtime, Docker container, Python package, or API key is required for the 9 keyless read-only public tools.
Optional personal & merchant tools (`get_my_library`, `save_to_my_library`, `remove_from_my_library`, `get_my_rooms`, `create_shared_room`, `get_my_maker_profile`, `publish_my_miniapp`, `update_my_miniapp`, `get_seller_onboarding_form`, `validate_seller_onboarding`, `submit_seller_onboarding`), the 2 mini-app state tools (`get_miniapp_state`, `save_miniapp_state`), and the 9 shared room tools (`join_shared_room`, `get_room_state`, `checkin_shared_room`, `cheer_room_member`, `list_room_items`, `add_room_item`, `toggle_room_item`, `delete_room_item`, `leave_shared_room`) use OAuth 2.1 Authorization Code + PKCE (S256) with RFC 7591 Dynamic Client Registration and HTTPS Client ID Metadata Documents (CIMD).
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

## Client-Specific Setup

All clients use the same server URL, `https://api.minicle.app/mcp`. Keyless tools work right away; a client opens the Minicle OAuth consent page (`https://minicle.app/oauth/authorize`) the first time a personal tool is used. Never paste passwords, API keys, or tokens into a chat.

### Claude (Web, Desktop, Claude Code)

- **Claude Web / Desktop**: Settings -> Connectors -> Add custom connector -> URL `https://api.minicle.app/mcp`.
- **Claude Code plugin** (MCP server + skill):
  ```text
  /plugin install minicle --marketplace minicle-app/minicle-plugin
  ```
- **Claude Code MCP only**:
  ```bash
  claude mcp add --transport http minicle https://api.minicle.app/mcp
  ```

### ChatGPT

Open `https://chatgpt.com/plugins`, choose Add -> Custom MCP server, enter `https://api.minicle.app/mcp`, and sign in when asked. The directory listing uses the plugin ZIP built from this pack (`plugin.json` + `mcp.json`).

### Cursor

Install from the Cursor Marketplace (`.cursor-plugin/plugin.json`) or add this to `.cursor/mcp.json`:

```json
{ "mcpServers": { "minicle": { "url": "https://api.minicle.app/mcp" } } }
```

### VS Code (GitHub Copilot Chat)

Search `app.minicle/minicle` in the MCP server gallery, or add this to `.vscode/mcp.json`:

```json
{ "servers": { "minicle": { "type": "http", "url": "https://api.minicle.app/mcp" } } }
```

### Google Gemini (Web and CLI)

- **Gemini Web**: Open `https://gemini.google.com/customize/connectors`, choose + Custom, and enter `https://api.minicle.app/mcp`. Gemini runs the OAuth sign-in when you connect.
- **Gemini CLI extension** (MCP server + skill context):
  ```bash
  gemini extensions install https://github.com/minicle-app/minicle-plugin
  ```
- **Gemini CLI MCP only**:
  ```bash
  gemini mcp add --transport http minicle https://api.minicle.app/mcp
  ```

### Antigravity

Add the server to `~/.gemini/config/mcp_config.json` (Antigravity uses `serverUrl`, not `httpUrl`):

```json
{ "mcpServers": { "minicle": { "serverUrl": "https://api.minicle.app/mcp" } } }
```

### Perplexity

Open Plugins -> Add custom -> Connector -> Remote, enter `https://api.minicle.app/mcp` with the Streamable HTTP transport, and complete the OAuth sign-in. Perplexity registers itself through Dynamic Client Registration, so no client ID or secret is needed. Minicle replies are text and links in Perplexity, because it does not render `ui://` widgets.

### Kakao PlayMCP

Minicle (미니클) is being registered on PlayMCP (`https://playmcp.kakao.com`). Once the listing is live, search for 미니클 on PlayMCP, add it to your tools, and sign in with the Minicle consent page when you use a personal tool.

### OpenClaw / ClawHub

- **Skill**: once the `minicle` skill is listed on ClawHub (`https://clawhub.ai`), install it with:
  ```bash
  clawhub install minicle
  ```
  The ClawHub copy is generated from `skills/minicle/SKILL.md` by `node scripts/build-plugin-pack.mjs --clawhub-out <dir>` and is published under MIT-0.
- **MCP**: add `https://api.minicle.app/mcp` as a remote Streamable HTTP MCP server in your OpenClaw configuration. The keyless tools need no sign-in.

### Agent Skills (`skills.sh`)

```bash
npx skills add minicle-app/minicle-plugin
```

## Verification

1. List resources (`resources/list`) and confirm all 5 `ui://minicle/*` shells (`store`, `runner`, `data`, `personal`, `seller-onboarding`) return `text/html;profile=mcp-app`.
2. List tools (`tools/list`) and confirm `search_miniapps`, `open_miniapp`, `list_dashboard_packs`, `open_dashboard_pack`, `build_custom_pack`, `list_data_connectors`, `query_external_data`, `get_design_kit`, and `validate_miniapp_draft` are available keyless.
3. Test a read-only query: call `search_miniapps` with `{"q": "budget", "lang": "en", "region": "GLOBAL", "limit": 3}`.
4. No environment secrets or API keys are needed. Users only sign in via OAuth 2.1 consent (`https://minicle.app/oauth/authorize`) when invoking a personal or seller tool.
