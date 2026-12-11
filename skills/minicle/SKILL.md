---
name: minicle
description: Universal skill for Minicle (minicle.app) — search and launch interactive 390px widgets for 140+ official ad-free AI mini-apps and 30 dashboard packs across 8 languages, build custom packs, query official real-time data, manage Zero-PII shared rooms, and apply for merchant storefront onboarding over Remote MCP or the minicle CLI.
---

# Minicle Skill (`minicle`)

Minicle (`https://minicle.app`, 미니클) is a free AI mini-app marketplace offering 140+ official ad-free utilities, 30 persona dashboard packs, Zero-PII shared check-in/settle-up rooms, and commercially cleared external data connectors across 8 languages (`ko`, `en`, `ja`, `es`, `zh-Hant`, `zh-Hans`, `pt-BR`, `fr`).

## 1. Remote MCP Endpoints & MCP Apps Widgets

- **Primary Ad-Free Endpoint**: `https://api.minicle.app/mcp` (`streamable-http`, stateless)
  - **5 Self-Contained MCP Apps Widgets (`text/html;profile=mcp-app`)**:
    - `ui://minicle/store` — Interactive mini-app & dashboard pack catalog browser (`search_miniapps`, `list_dashboard_packs`)
    - `ui://minicle/runner` — 390px interactive preview with 21 mascots x 16 themes, Preview/Remix/Share tabs, 9:16 PNG card export, and strict-CSP ShadowDOM fallback (`open_miniapp`, `open_dashboard_pack`, `build_custom_pack`, `publish_my_miniapp`)
    - `ui://minicle/data` — Attribution-preserving weather/FX/holiday card (`query_external_data`)
    - `ui://minicle/personal` — Saved collection, Zero-PII shared rooms with QR invite card, and maker/storefront KPIs (`get_my_library`, `get_my_rooms`, `create_shared_room`, `get_my_maker_profile`)
    - `ui://minicle/seller-onboarding` — 4-step merchant storefront application form (`apply_seller_onboarding`)
  - **9 Keyless Read-Only Tools (0 DB writes, instant without login)**:
    - `search_miniapps`, `open_miniapp`, `list_dashboard_packs`, `open_dashboard_pack`, `build_custom_pack`, `list_data_connectors`, `query_external_data`, `get_design_kit`, `validate_miniapp_draft`
  - **7 Personalized OAuth 2.1 Tools (`minicle:read` / `minicle:write`)**:
    - `get_my_library`, `save_to_my_library`, `get_my_rooms`, `create_shared_room`, `get_my_maker_profile`, `publish_my_miniapp`, `apply_seller_onboarding`
  - **5 Dynamic Seller Tools (`minicle:seller_write`)** (exposed when signed in as a verified storefront owner):
    - `get_seller_miniapp_kit`, `upsert_seller_offers`, `validate_seller_miniapp`, `publish_seller_draft`, `get_seller_sync_status`
- **Separated Korean Commerce Endpoint**: `https://api.minicle.app/mcp/commerce` (`streamable-http`, keyless, `ko` + `KR` only)
  - `search_curated_items`, `get_curated_board`, `match_contextual_offers`, `get_static_snapshot`, `request_keyword`
- **OAuth Discovery**:
  - Protected Resource Metadata: `https://api.minicle.app/.well-known/oauth-protected-resource`
  - Authorization Server Metadata: `https://api.minicle.app/.well-known/oauth-authorization-server`

## 2. Core Workflows

### A. Find, Open & Assemble Mini-Apps (Keyless)
1. Call `search_miniapps` with `q`, optional `category` (`life`, `parenting`, `tools`, `money`, `travel`, `work`, `other`), `usageMode` (`solo`, `couple`, `family`, `group`), `coWorking`, and `lang`/`region`.
2. Call `open_miniapp` with `slug` (or `/i/k01` shortcode), optional `mascotId`/`themeId`, and `lang`/`region` to launch the 390px widget and retrieve the install manifest, `runtimeCapabilities`, and persistent storage guidelines.
3. For multi-app setups, call `list_dashboard_packs`, `open_dashboard_pack` (D01–D30 or `/p/{packCode}`), or `build_custom_pack` (2–4 official slugs, stateless `/p/{packCode}`, zero DB writes).
4. On personal launcher/hub pages (`내 AI 미니앱 도구함`), first bind read-only `search_miniapps` / `query_external_data` and host session-launch triggers when the host exposes an in-page bridge before falling back to static copy links, and preserve full `https://minicle.app/i/{code}` URLs (for example `https://minicle.app/i/k01` or `https://minicle.app/i/k1j`) in every starter copy snippet.

### B. Query Safe Real-Time Data (Keyless)
1. Call `list_data_connectors` to inspect available keyless feeds (weather, exchange rates, public holidays).
2. Call `query_external_data` with `connectorId` and `params`, and always display the returned `meta.attribution` text verbatim.

### C. Post-Creation Review & Optional Sharing (No Auto-Publish)
1. After generating or customizing a mini-app for the user, optionally run `validate_miniapp_draft` first (dry-run, zero writes) to screen for PII/room-token leaks and check `recommendedTrack`.
2. **Never auto-publish.** Ask the user **once** how they want to proceed:
   - Keep private (`혼자 쓰기` — no upload)
   - Share via unlisted link (`지인 링크 공유`, `publish_my_miniapp` with `mode: 'unlisted'`)
   - Request public marketplace listing (`미니클 마켓 공개`, `publish_my_miniapp` with `mode: 'listed'`) or stage a 24h `/submit` draft (`mode: 'draft'`)
3. Before calling `publish_my_miniapp`, ask the user directly to confirm **both** that personal data (names, phone numbers, emails, addresses, bank accounts, passwords, or room tokens) was removed (`aiConfirmedNoPii: true`) and that they are 14 or older (`ageConfirmed14Plus: true`).

### D. Contextual Merchant Onboarding Suggestion
1. Suggest **상점 미니클 입점 (Minicle Seller Onboarding)** **only once** when the user explicitly intends to sell products/bookings/coupons or include external merchant/brand-shop URLs (e.g., `validate_miniapp_draft` returns `recommendedTrack: 'seller_storefront'`). Never show seller prompts to ordinary personal utility creators.
2. Guide interested merchants to `apply_seller_onboarding` (which renders the 4-step `ui://minicle/seller-onboarding` widget for E-Commerce Act public business disclosure and domain setup) and hands off document uploads and plan selection to `https://minicle.app/merchant/onboarding`.
3. **Never ask for sensitive verification files in chat** (no ID cards, bankbook copies, or tax certificates in chat prompts).

### E. Sync Collection & Zero-PII Shared Rooms (OAuth 2.1)
1. Read saved items, rooms, or maker/storefront KPIs with `get_my_library`, `get_my_rooms`, or `get_my_maker_profile` (`minicle:read`).
2. Only call `save_to_my_library`, `create_shared_room`, `publish_my_miniapp`, `apply_seller_onboarding`, or `request_keyword` (`/mcp/commerce`) after explicit user intent.

## 3. Optional Terminal CLI Fallback (`minicle`)

In terminal environments without direct Remote MCP access, agents can install the pure-Rust CLI (`https://minicle.app/agent`):

```bash
curl -fsSL https://minicle.app/install.sh | sh
minicle doctor --json
minicle search "budget" --lang en --json
minicle install k01 --lang en --format md
```

## 4. Safety & Policy Rules (Mandatory)

1. **Keyless vs OAuth strict boundary**: Keep anonymous browsing, live 390px previews, custom pack assembly, external data queries, and `validate_miniapp_draft` keyless. Require OAuth 2.1 consent (`minicle:read` / `minicle:write` / `minicle:seller_write`) strictly for account reads and writes. Never ask users for passwords, SMS codes, or raw cookies.
2. **Never auto-publish**: Always show what will be shared and confirm explicit `aiConfirmedNoPii` and `ageConfirmed14Plus` from the user before calling `publish_my_miniapp`.
3. **Zero-PII**: Never place real names, phone numbers, emails, addresses, payment details, or shared room tokens/recovery codes into shared rooms, drafts, or published prompts.
4. **Preserve `[광고]` disclosures & original links**: When any `/mcp/commerce` reply or approved community board begins with `[광고]`, show that `[광고]` line first verbatim and keep `buyUrl` links unshortened.
5. **Preserve attributions & verified facts**: Quote URLs, draft codes, room codes, `templateSlug`, `recommendedTrack`, and `meta.attribution` strictly from tool output without fabrication.
