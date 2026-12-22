# PhantomHubs — shared engineering handoff

This document is the entry point for any new AI agent or engineer. User language is Persian (fa-IR). The project is a live commercial subscription system; preserve customer links, balances, settings and service entitlements. This is a local-source snapshot, not a fresh production audit.

## Repositories and snapshot

| Repository | Branch | Local snapshot before handoff | Role |
|---|---|---|---|
| https://github.com/Ehsoon05/Phantom | WIP | 224dced | Telegram sales/admin/payment bots, FastAPI, admin web, Telegram Mini App |
| https://github.com/Ehsoon05/Phantom_SubscriptionPanel | main | 960daa0 | public subscription gateway, admin UI, metadata and device limits |
| https://github.com/Ehsoon05/Seller_Panel | main | d038ca2 | reseller frontend/backend and accounting |
| https://github.com/Ehsoon05/Alien-Config-Creator | main | 7f8c37c | private Telegram bulk/manual provisioning bot |

Local directories are siblings under `~/Documents/Codex/2026-05-24/`; the Phantom directory is `ehsoon05-phantom-https-github-com-ehsoon05`. The export includes tracked source snapshots and commit histories. Run `git fetch` and compare current revisions before acting. Do not assume production is identical: emergency cherry-picks and uncommitted server fixes have existed.

## Architecture and runtime

- Main app: Python, python-telegram-bot, async SQLAlchemy, SQLite, FastAPI; `bot_package/`, `webapi/`, `admin-panel/`, `webapp/`. The React web apps use the package manifests in their own directories.
- Subscription gateway: `phantom_subscription_panel/app.py`, `database.py`, `panel_settings.py`, `admin-ui/` (Next.js). Public `https://api.phantomhubs.shop/token/<token>` exposes raw configs to clients and a branded usage page to browsers. Admin: `/admin`. The original provider URL is stored separately from the public token.
- Seller: `backend/service.py`, `panels.py`, `models.py`, `admin_routes.py`, `seller_routes.py`, `frontend/`; FastAPI/React, Docker. Reads the main DB's enabled provisioning panels, maintains independent seller offers, services and ledger.
- Creator: `alien_creator/bot.py`, `marzban.py`, `config.py`, `storage.py`, `naming.py`; independent Telegram bot and settings DB.
- Last known main host `178.104.184.223`: `/opt/phantom`, `/opt/phantom-subscription-panel`, `/opt/seller-panel`, `/opt/alien-config-creator`. Services `phantom-api`, `phantom-bot`, `phantom-subscription-panel`, `alien-config-creator`; seller Docker container `phantom-seller-panel`, port 8087 loopback. Main SQLite `/opt/phantom/vpn_shop.db`; seller container `/data/seller_panel.db`. Creator systemd env `/etc/alien-config-creator.env`. Main env `/opt/phantom/.env`. Check unit files and mounts for actual paths.
- Public hosts: `admin.phantomhubs.shop`, `webapi.phantomhubs.shop`, `app.phantomhubs.shop`, `sellers.phantomhubs.shop`, `api.phantomhubs.shop`. Cloudflare DNS/CDN previously used; verify current DNS and origin before changing. Stockholm `172.232.147.121` was shut down at user's request, not a valid new target. Historical Netherlands relay `172.235.168.144` and Iran host `193.93.169.244` are not confirmed active. Historical relay domain `*.api.bahrevari01.shop`; do not re-enable without explicit need.
- Auto-update exists in main/creator deployment scripts and gateway GitHub workflow; main auto-update previously failed. Inspect actual systemd timers, workflow runs, branches and dirty worktrees before deployment. Never reset live edits blindly.

## Panel registry

`ProvisionPanel` in main DB (`provision_panels`): key, title, type, URL, credentials, API key, group IDs, inbounds, protocols, HWID, enabled. `ensure_env_panels` seeds missing only; database edits authoritative. Seller reads registry; Creator has independent env/config and panel selections. Provider URLs below are last known, not a health guarantee.

| Key | Provider/type | Last known URL |
|---|---|---|
| alien | Pasarguard | https://0alien.khodeimobile.com:2087 |
| easy | Easy panel | read runtime config; PhantomHubs account |
| mexico_hajmi | Pasarguard, metered | https://my.mexicosenter.ir:8000 |
| mexico_namahdod | Pasarguard, unlimited commercial plan | same host, separate account |
| svn | Marzban-compatible | https://youpanel.temas-arvha.ir:2053 |
| mmd | Marzban | https://mmd-panel.serendpiti.ir |
| mmd_germany | Marzban | https://germany-nex.serendpiti.ir |
| phantom_tunnel | Marzban | https://panel.serendpiti.ir |
| hyper | Hyper, dedicated API | https://home.cyberpower.space |

Mexico historical aliases include my.litegames.ir, panel.mexicosenter.ir and my.api.novexgroup.ir. Changing a host may require fetching new upstream subscription tokens by verified user ID; never just blindly substitute URLs. Keep the two Mexico accounts isolated. Metered quota stays the purchased amount; never assign 300 GB to hajmi by mistake. Unlimited Mexico historically uses 300 GB provider quota and displays unlimited; auto reset and admin notification requested. Verify current behavior and commercial disclosure before changes. HWID for unlimited was requested to follow 1/2 device plans; do not impose it on metered services accidentally. Device limit 0 means no local tracking/enforcement.

Hyper docs https://home.cyberpower.space/docs/index.html (Swagger `/docs/doc.json`), X-API-Key, assigned service ID 1, subscription host dash.cyberpower.space. API uses `/api/subscriptions` bulk create/update/delete, `/reset`, `/enable`, `/disable`; GET filter `usernames`. Username lowercase ASCII letters/digits/underscore, 3–30 chars. API key stored securely via env/DB. Last live test created `phantomhypertest1`, 104857600 bytes, enabled true, activated true, limit_expire 0, on_hold_timeout_days 1. **Do not infer a 24h hard expiry**: timestamp was zero, timing semantics need verification. No Hyper plan/category/bridge/seller offer/service was assigned at last verification. Hyper bridge support and real renew/delete/timing still need dedicated validation before selling. Full link is a bearer credential, intentionally omitted here.

## Critical product requirements and invariants

- Purchases and renewals require sufficient wallet balance; provider creation failure must not charge or count as successful sale. Renewal is a real purchase, not a free reset. Preserve independent renewal switches. Existing transactions, referrals and balances are immutable except audited corrections. Referral commission on successful wallet charge, configurable percentage/toggle, idempotent single credit and notification; do not confuse with purchases.
- Plans/categories and all configurable messages/buttons/options remain DB-owned. Deleted defaults must not resurrect on deploy. Preserve premium emoji entities, button colors (default is Telegram uncolored), ordering, action, stable message key and media. Separate category selection text from plan selection. Persian RTL, Tehran clock, separate Jalali/Gregorian/date/time placeholders; do not break mixed-direction text. Main menu and start/referral/tracking links must work without Mini App.
- Payments: manual card-to-card remains separate from HooshPay and crypto. Receipt bot is admin-only; customer messages always go via main bot. Capture next receipt message (photo/text), 2h validity, optional source card, approval/rejection with optional reason, idempotent balance update. HooshPay has separate button, split fee default, HP numeric tracking, expiration/reissue, configurable copy and RTL Mini App. Crypto label requested `گرام(تون)`. Keep user-defined card/settings; do not reseed. Reports and payment history independent of service deletion.
- Provisioning: plans can choose provider, volume, days, date/on-hold mode, group/inbound/protocol, HWID, local device cap and gateway visibility settings. Zero days = unlimited time. Preserve suffix numbering (VIP1 -> VIP2), exact name for one manual config when no numeric suffix. Keep absolute upstream subscription URL. Free trial has independent settings, reset eligibility, no renewal button, expiry cleanup. Real services notify at volume 20/10%, time 3/1 days, 2/1 hours as appropriate; 3-day renewal grace then deletion with warnings. Verify actual scheduler and dedupe before altering.
- Gateway: public token stable through upstream migration, explicit client display title separate from canonical web/provider username. No `Subscription Information`/`Upgo` suffix. Per-link settings include header, config visibility, support URL, info proxies, device cap, revoke/reset, upstream replacement, QR and quick connect order. Unlimited metadata displays unlimited, not unknown when genuinely unlimited. Cache upstream failure with stale markers; never delete/expire based solely on stale or failed metadata. Local device cap should use stable identifiers/aliases where available; IP/UA changes alone cannot prove another physical device. No unrequested spoofing of provider HWID. Rate-limit warnings and avoid false claims of blocking.
- Provider bridge: source/target rules may match provider/category/plan and selected inbounds. Only gateway subscriptions receive supplemental configs. Create equivalent account on target, maintain mapping, sync updates/deletion, keep purchased total fixed and sum usage across providers. Example 25 GB on each backend but aggregate entitlement remains 25 GB; do not repeatedly subtract consumption from displayed or purchased quota. Suppress duplicate upstream informational configs, generate gateway information entries for username/remaining volume/days. Never delete unrelated same-name accounts; verify ownership. Rules apply to new bot and manually registered gateway links. Historical Mexico MMD supplements and Phantom Tunnel only hajmi/trials; Express was MMD then SVN, latest request switched Express to SVN. Check actual DB rules before modifying; no automatic mass migration on handoff.
- Seller: per-seller offers, fixed/per-GB pricing, fractional volume, minimum volume/days, independent locks on duration and date mode, negative-wallet permission, confirmations, update/renew/delete/revoke/reset local device cap, cached usage with explicit refresh, no refund on deletion unless explicit policy; reductions cannot exceed remaining quota. Failed creation must not appear as paid purchase. Admin access control; do not expose plaintext credentials. Responsive UI, compact mobile cards, no focus zoom. Creation notification to payment-admin bot.
- Security: secrets are not in this export intentionally. Tokens/passwords were shared in historical chat; rotate as practical and store in root-readable env or secret manager. Internal gateway `PANEL_SYNC_TOKEN` is distinct from limited `PANEL_INTEGRATION_SYNC_TOKEN`; use least privilege and never disclose internal token to external integrators. No customer subscription tokens, database rows, or payment receipts in public handoff.

## High-value code paths

Main: `services/provisioning_service.py`, `purchase_service.py`, `panel_bridge_service.py`, `panel_bridge_jobs.py`, `subscription_link_service.py`, `service_reminder_service.py`, `shop_customization_service.py`, `rial_payment_service.py`, `hooshpay_service.py`, `referral_service.py`, `wallet_notification_service.py`, `schema_service.py`; handlers `user_handlers.py`, `admin_handlers.py`; API routers `admin_catalog`, `admin_bridges`, `admin_users`, `admin_payments`, `shop`, `wallet`. Models include Config, Purchase, Transaction, BotSetting, ProvisionPanel, PanelBridgeRule/Assignment, ShopPlan, ShopMessage/Button, payment invoices. Seller and gateway own separate DBs.

Gateway: `app.py` contains metadata fetching/caching, carryover, supplemental merging, info proxy generation, display title and device fingerprint enforcement. Tests cover sync auth, device identity, address rewriting, Mexico migration and carryover. Creator and seller have their own provider adapters; changes to providers normally require reviewing all three adapters and gateway URL/metadata handling.

## Verification and release checklist

1. Read current git status, branches, remote commits and this handoff. Inspect production read-only first when task involves live state. Back up SQLite with SQLite backup API (WAL-safe), DB settings and affected files before migrations; avoid exporting customer data to arbitrary models.
2. Locate existing tests, add regression for changed contracts; use repo venv Python, `pytest -q`, compileall, frontend build via package manager defined in repo. Test with isolated DB and test bot. Do not run live payment or mass mutation as a smoke test.
3. Perform minimal changes, preserve unrelated user edits, run tests. Deploy only authorized scope; inspect systemd status/logs, Docker health, API and real user workflow as relevant. For provider tests use uniquely named disposable account only with user authorization; report exact response and clean up only if asked.
4. Record commit SHAs, tests, deploy status, data migrations, outstanding risks in shared `PROJECT_STATE.md`. Commit/push to agreed branch; do not claim remote success without verification. Re-read state on every handoff. Last Hyper focused suite: main 8, seller 4, creator 23 passed; earlier full seller 24 passed; main purchase suite had 2 unrelated default-layout/category failures (not independently baseline verified). No current full audit.

## Multiple-agent collaboration

Use the central Phantom Git repository as the canonical knowledge source, `docs/PROJECT_HANDOFF.md` and `docs/PROJECT_STATE.md`. Each model gets this archive or repository access. Use one task owner per file/feature, separate branches/worktrees per agent, fetch before starting, merge through review, record actual changes in state. Only one deploy/migration operator at a time; don't let several models independently mutate the production DB or provider accounts. State is shared through Git, **not automatically through chat memory**. See PROJECT_STATE for workflow and handoff format.
