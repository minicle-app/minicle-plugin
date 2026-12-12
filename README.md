# Minicle Plugin & Remote MCP Connector (`minicle.app`)

**Minicle (미니클)** is a free AI mini-app marketplace offering 140+ official utilities, 30 persona dashboard packs, 5 interactive MCP Apps UI widgets (`ui://minicle/*`), shared rooms, and weather, exchange-rate, and public-holiday data connectors across **8 languages** (`ko`, `en`, `ja`, `es`, `zh-Hant`, `zh-Hans`, `pt-BR`, `fr`).

> 대화 속에서 바로 쓰는 AI 미니앱 무료 마켓플레이스 — 생활·육아·도구·돈관리·여행·업무 6개 분야의 공식 미니앱과 30종 대시보드 팩을 검색·실행하고, 내 보관함과 공유 방 요약, 상점 입점 신청까지 대화에서 바로 확인하세요.

---

## Endpoints & Metadata

| Item | URL |
|---|---|
| Homepage | `https://minicle.app` |
| Remote MCP Endpoint (`streamable-http`, consumer & creator tools + 5 `ui://` widgets) | `https://api.minicle.app/mcp` |
| Remote Commerce MCP Endpoint (`streamable-http`, keyless KR curated commerce) | `https://api.minicle.app/mcp/commerce` |
| OAuth Protected Resource Metadata | `https://api.minicle.app/.well-known/oauth-protected-resource` |
| OAuth Authorization Server Metadata | `https://api.minicle.app/.well-known/oauth-authorization-server` |
| Dynamic Client Registration (RFC 7591) | `https://api.minicle.app/oauth/register` |
| Privacy Policy | [https://minicle.app/privacy](https://minicle.app/privacy) |
| Terms of Service | [https://minicle.app/terms](https://minicle.app/terms) |
| Support | `support@minicle.app` |

---

## Quick Connect Across AI Clients

### Install in Claude Code

```text
/plugin install minicle --marketplace minicle-app/minicle-plugin
```

### Install as an Agent Skill (`skills.sh`)

```bash
npx skills add minicle-app/minicle-plugin
```

### Other AI clients

- **ChatGPT & Codex**: Upload the OpenAI plugin ZIP (`plugin.json` + `mcp.json` + `skills/` + `assets/`) or add Custom MCP `https://api.minicle.app/mcp` (`_meta["openai/outputTemplate"]` dual widget bridge supported).
- **Claude / Claude Desktop / Claude Code**: Add remote MCP `https://api.minicle.app/mcp` (SEP-1865 MCP Apps `text/html;profile=mcp-app` supported) or install the plugin with the Claude Code line above (`.claude-plugin/marketplace.json`).
- **Cursor**: Install via Cursor Marketplace (`.cursor-plugin/plugin.json`) or add `https://api.minicle.app/mcp` in `.cursor/mcp.json`.
- **Grok / Grok Bot**: Connect via `https://api.minicle.app/mcp` (Streamable HTTP, OAuth 2.1 + PKCE).
- **Manus**: Add Custom MCP `https://api.minicle.app/mcp` or load `skills/minicle/SKILL.md`.
- **VS Code / GitHub MCP Registry**: Search `app.minicle/minicle` (`server.json`) or add HTTP MCP `https://api.minicle.app/mcp`.
- **Gemini CLI**:
  ```bash
  gemini extensions install https://github.com/minicle-app/minicle-plugin
  ```
- **Perplexity, OpenClaw / ClawHub & Antigravity**: See [`llms-install.md`](./llms-install.md) for step-by-step setup.
- **Kakao PlayMCP & Meta Muse**: Connect remote MCP `https://api.minicle.app/mcp` with OAuth 2.1 (PKCE S256, `minicle:read` / `minicle:write`).

---

## Mixed Auth, Widget & Privacy Architecture

1. **9 Keyless Public Tools (`POST /mcp`)**: Search mini-apps, launch 390px runner widgets (`open_miniapp`, `open_dashboard_pack`), build custom 2–4 app packs (`build_custom_pack`), retrieve Design Kit tokens, query weather/FX/holiday connectors, and run dry-run PII safety + track checks (`validate_miniapp_draft`) with zero DB writes and zero login required.
2. **7 Personal OAuth 2.1 Tools (`POST /mcp`)**: View/save personal collection items (`get_my_library`, `save_to_my_library`), view or create shared rooms (designed to hold no personal data) with QR invite cards (`get_my_rooms`, `create_shared_room`), inspect maker & storefront KPIs (`get_my_maker_profile`), share/publish/remix/version apps (`publish_my_miniapp`), and complete 4-step merchant onboarding (`apply_seller_onboarding`). 6 more shared room tools let a connected account join a room and check in, cheer, share items or leave (`join_shared_room`, `get_room_state`, `checkin_shared_room`, `cheer_room_member`, `manage_room_items`, `leave_shared_room`). Verified merchants also receive 5 scoped Seller sync tools (`minicle:seller_write`).
3. **5 Separated KR Commerce Tools (`POST /mcp/commerce`)**: Korean curated product/board discovery (`search_curated_items`, `get_curated_board`, `match_contextual_offers`, `get_static_snapshot`, `request_keyword`) stays isolated from the global ad-free `/mcp` server and enforces leading `[광고]` disclosures.
4. **Read-Only Consent Downgrade & Revoke Anytime**: Users can downgrade write requests to `minicle:read` on `https://minicle.app/oauth/authorize` and revoke connected apps anytime at `https://minicle.app/me`.

## License

MIT — Copyright (c) 2026 Millab Archive Inc. (밀랍아카이브 주식회사)
