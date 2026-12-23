# MediaOS MCP Server — Facebook / Meta Ads, Per-Account Mobile SOCKS5 & CPA Tracker Attribution (`Keitaro` / `Skro`)

[![Website](https://img.shields.io/badge/Docs_%26_Spec-mediabuyingos.com%2Fmcp-111315)](https://mediabuyingos.com/mcp/)
[![Cloud Workspace](https://img.shields.io/badge/Cloud_App-app.mediabuyingos.com-16a34a)](https://app.mediabuyingos.com/signup)
[![Glama MCP connector](https://glama.ai/mcp/connectors/com.mediabuyingos.app/media-os-facebook-meta-ads-and-cpa-tracker-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.mediabuyingos.app/media-os-facebook-meta-ads-and-cpa-tracker-mcp)
[![AI Playbook SOP](https://img.shields.io/badge/AI_SOP-mediabuyingos.com%2Fai--playbook-0f766e)](https://mediabuyingos.com/ai-playbook/)

**MediaOS MCP** connects AI agents (**Claude**, **Cursor**, **Google Antigravity**, **ChatGPT**, **Codex**) to a cloud **Facebook / Meta Ads** autolaunch and **CPA tracker attribution** workspace (`Keitaro` & `Skro`) built specifically for multi-account affiliate and performance media buyers.

Unlike local open-source Graph API wrappers that send requests from a single machine or shared datacenter IP—causing instant cross-account linkage and checkpoints—**MediaOS** enforces per-account **mobile SOCKS5 / 4G modem IP rotation**, **2-phase `PAUSED → ACTIVE` launches**, and **ad-level `{{ad.id}}` spend vs. confirmed call-center approval reconciliation**.

- **Live 56-second unedited AI autolaunch & 4G modem rotation demo:** https://youtu.be/3EkUK1B_lw8
- **Full interactive specification:** https://mediabuyingos.com/mcp/
- **Machine-readable AI Media-Buying SOP:** https://mediabuyingos.com/ai-playbook.md

---

## Why MediaOS MCP Exists

1. **Strict Network Isolation (`1 Ad Account = 1 Mobile SOCKS5`):**
   Every Meta Marketing API call executes strictly through the encrypted `SOCKS5` route bound to that specific ad account (sticky gateway port or dedicated 4G/LTE mobile modem). Before switching accounts on a shared modem, `mbos_rotate_modem_ip` triggers the modem's IP-change URL and verifies `afterIp != beforeIp`.
2. **2-Phase `PAUSED → ACTIVE` Budget Safety:**
   AI agents compile and build campaigns, ad sets, and ads strictly in `PAUSED` state (`$0.00` spend) via `mbos_create_launch_plan` and `mbos_prepare_launch_plan` (validating `fbpx={{fbpx}}`, `ad_id={{ad.id}}`, zero manual `fbclid`, and `EU DSA` fields). Campaigns switch to `ACTIVE` or `04:00` scheduled start only in Phase 2 (`mbos_activate_launch_run`) under server-enforced budget step caps (`mbos_get_write_guardrails`).
3. **True CPA Profit Attribution (`Keitaro` & `Skro`):**
   `mbos_ad_funnel_report` joins real-time Meta spend with deduplicated tracker leads, pending/hold queue, confirmed call-center approvals, and net ROI by `{{ad.id}}`—preventing AI agents from scaling "cheap" `$5` leads that have `0%` call-center approval. Pausing an ad set via `mbos_pause_adset` leaves the tracker stream open so delayed S2S postbacks are never lost.

---

## Quick Start (HTTP MCP Configuration)

1. Create a free workspace at **[app.mediabuyingos.com](https://app.mediabuyingos.com/signup)** (72 hours of full `Pro` free with no credit card; browser-agent SOP via [/ai-playbook/](https://mediabuyingos.com/ai-playbook/) works from day 1).
2. Request an HTTP MCP beta token via **[@mediaos_support](https://t.me/mediaos_support)** and add the `mediaos` server to your MCP client (`claude_desktop_config.json`, `.cursor/mcp.json`, or Antigravity `mcp_config.json`):

```json
{
  "mcpServers": {
    "mediaos": {
      "type": "http",
      "url": "https://app.mediabuyingos.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MEDIAOS_MCP_BETA_TOKEN"
      }
    }
  }
}
```

Optional local antidetect profile bridge (`mediaos-adspower`, distributed to closed-beta workspaces as a standalone local Node.js `.mjs` script—never auto-fetched via public `npx`) for refreshing `EAAB` tokens locally without exposing browser cookies to third parties: see [`examples/cursor_mcp.json`](./examples/cursor_mcp.json).

---

## 30 Typed MCP Tools (`28` Cloud + `2` Local Bridge)

### 1. Read-Only Analytics & Discovery (`11` tools)
| Tool | Mode | Description |
| --- | --- | --- |
| `mbos_list_ad_accounts` | Read-only | Lists connected Meta ad accounts, SOCKS5 proxy topology (sticky session vs dedicated 4G modem), and token health. |
| `mbos_list_creatives` | Read-only | Lists cloud video/image creatives (`<50 MB`), aspect ratios, hashes, and launch readiness. |
| `mbos_list_tracker_campaigns` | Read-only | Fetches tracker campaigns & UUIDs from connected `Skro` and `Keitaro` integrations. |
| `mbos_list_infra_profiles` | Read-only | Lists cloaking/gateway infrastructure profiles for automatic pixel & passkey injection. |
| `mbos_list_launch_presets` | Read-only | Returns saved ABO / GEO / EU-DSA targeting presets and COD postal exclusions. |
| `mbos_list_launch_plans` | Read-only | Lists drafted, prepared (`PAUSED`), and active launch plans across workspaces. |
| `mbos_get_launch_run_status` | Read-only | Streams step-by-step Graph API execution journal and live Meta object statuses. |
| `mbos_campaign_summary` | Read-only | Pulls real-time Meta spend, CPC, CTR, and `daily_budget` directly via the account's SOCKS5. |
| `mbos_ad_funnel_report` | Read-only | Joins Meta ad spend with confirmed CPA tracker approvals, pending hold, and net ROI by `{{ad.id}}`. |
| `mbos_attribution_preview` | Read-only | Pre-validates tracking URL macros (`fbpx={{fbpx}}`, `ad_id={{ad.id}}`, zero manual `fbclid`). |
| `mbos_get_write_guardrails` | Read-only | Reads server-enforced max budget caps, step-increase limits (e.g. `<= +30%`), and modem locks. |

### 2. Two-Phase Autolaunch (`4` tools)
| Tool | Mode | Description |
| --- | --- | --- |
| `mbos_create_launch_plan` | 2-Phase Write | Compiles a validated ABO launch plan (GEO, creatives, tracker links, EU DSA) with `$0` spend. |
| `mbos_prepare_launch_plan` | 2-Phase Write | **Phase 1:** Creates Campaign, Ad Sets, and Ads in Meta strictly in `PAUSED` state via the account's SOCKS5. |
| `mbos_activate_launch_run` | 2-Phase Write | **Phase 2:** Switches verified `PAUSED` entities to `ACTIVE` or scheduled `04:00` start after buyer confirmation. |
| `mbos_bind_ad_creative_lineage` | 2-Phase Write | Links newly created Meta Ad IDs to creative hook/script lineage for cross-account ROI tracking. |

### 3. OPSEC, Modem Rotation & Budget Guardrails (`5` tools)
| Tool | Mode | Description |
| --- | --- | --- |
| `mbos_rotate_modem_ip` | Guarded Write | Triggers 4G/5G mobile modem IP rotation and verifies `afterIp != beforeIp` before switching ad accounts. |
| `mbos_pause_adset` | Guarded Write | Pauses an underperforming Meta ad set while keeping tracker streams open for delayed call-center postbacks. |
| `mbos_pause_launch_run` | Guarded Write | Safely pauses all Meta entities of a launch plan through the isolated SOCKS5 route. |
| `mbos_adjust_adset_budget` | Guarded Write | Adjusts ad set daily budget within server-enforced step limits (prevents `10x` fat-finger errors). |
| `mbos_reconcile_buyer_action` | Guarded Write | Idempotent state check if a mobile proxy drops mid-request—prevents duplicate campaigns. |

### 4. Unit Economics, Rules & Multi-Agent Council (`8` tools)
| Tool | Mode | Description |
| --- | --- | --- |
| `mbos_upsert_bundle_economics` | Guarded Write | Stores CPA payout, approval guarantee threshold, and break-even CPL rules per GEO/offer. |
| `mbos_upsert_hypothesis` | Guarded Write | Logs structured creative/prelander test hypotheses and stop-loss thresholds. |
| `mbos_list_policies` | Read-only | Lists active workspace stop-loss and scaling policies. |
| `mbos_list_proposals` | Read-only | Lists AI-generated pause/scale proposals awaiting buyer sign-off. |
| `mbos_council_open_session` | Guarded Write | Opens a multi-agent decision log for media-buying audits. |
| `mbos_council_post_turn` | Guarded Write | Appends a structured analyst/operator turn to a council session. |
| `mbos_council_read_session` | Read-only | Reads full multi-agent audit transcript and agreed action plan. |
| `mbos_council_list_sessions` | Read-only | Lists historical audit sessions for the workspace. |

### 5. Local Antidetect Bridge (`2` tools)
| Tool | Mode | Description |
| --- | --- | --- |
| `mbos_adspower_list_profiles` | Local Bridge | Lists local antidetect browser profiles via local API without exporting cookies. |
| `mbos_adspower_sync_connection` | Local Bridge | Refreshes an expired `EAAB` token directly from the local antidetect profile into encrypted MediaOS storage. |

---

## Краткое описание на русском (RU)

**MediaOS MCP** — облачный сервер протокола `Model Context Protocol` для безопасного управления рекламными кабинетами **Facebook / Meta Ads** и сквозной сверки профита с трекерами **Keitaro** и **Skro** через ИИ-агентов (`Claude`, `Cursor`, `Antigravity`, `GPT`) и со смартфона (`Web PWA` / [Telegram Mini App](https://t.me/mediaos_app_bot/app)):

- **Сетевая изоляция `1 кабинет = 1 мобильный SOCKS5`:** поддержка персональных sticky-сессий и выделенных 4G-модемов с обязательной проверкой смены IP (`mbos_rotate_modem_ip`: `afterIp != beforeIp`) перед переключением между аккаунтами.
- **Двухфазный запуск `PAUSED → ACTIVE`:** агент сначала собирает связки на паузе (`$0` расхода), проверяет макросы `fbpx={{fbpx}}` и `ad_id={{ad.id}}`, поля `EU DSA` и лимиты бюджета, а запуск открутки или отложку на `04:00` включает только после подтверждения байера.
- **Бесплатные инструменты без регистрации:** [калькулятор оборотки, холда и гаранта апрува на 1–4 ПП](https://mediabuyingos.com/tools/media-buyer-cashflow-calculator/), [калькулятор Break-Even CPL/ROI](https://mediabuyingos.com/tools/nutra-roi-calculator/) и [интерактивный Spy-тулкит по 16 ГЕО](https://mediabuyingos.com/guides/fb-ads-spy-tools/).
- **Тарифы без автосписаний с карт:** первые **72 часа (3 дня)** — полный `Pro` за `$0` без карты; далее вечный `Free` (`$0` — 256 МБ облака, сборка в `PAUSED`, CSV-сверка) либо `Solo Pro` от **`$3 / сутки`** только в дни активных заливов (`Pay-As-You-Go`) или `$39` за первый месяц (`USDT` / `@CryptoBot`). Партнёрская программа: [30% пожизненный RevShare в USDT](https://mediabuyingos.com/referrals/).

---

## Links & Support

- **Portal & Free Calculators:** https://mediabuyingos.com/
- **Cloud Workspace (`Web PWA`):** https://app.mediabuyingos.com/
- **Telegram Mini App:** https://t.me/mediaos_app_bot/app
- **MCP Specification:** https://mediabuyingos.com/mcp/
- **AI Media-Buying Playbook:** https://mediabuyingos.com/ai-playbook/
- **Support & MCP Beta Access:** [@mediaos_support](https://t.me/mediaos_support)
- **Founder's Telegram Channel:** [@mediabuyingos](https://t.me/mediabuyingos)
