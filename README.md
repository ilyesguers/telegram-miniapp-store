# Telegram Mini App E-Commerce Platform & React Admin Suite

A full-stack digital commerce platform built natively for **Telegram Mini Apps (WebApps)**, pairing a **Node.js / Express / MongoDB / Telegraf** backend with two dedicated mobile-first **React** Single-Page Applications (`miniapp/customer` and `miniapp/admin`), **Telegram Stars (`XTR`)** native payments, 12-language RTL/LTR localization, and defense-in-depth API security.

> **Documentation:** English (below) · [Release Notes & Changelog](CHANGELOG.md) · [الدليل الكامل بالعربية (Arabic Docs)](docs/README_AR.md)

---

## Engineering & Security Highlights

- **Dual Mobile-First React SPAs (`miniapp/`):**
  - **Customer Storefront (`miniapp/customer`):** Instant inline HTML boot skeleton (zero black-screen flash inside Telegram WebView), synthesized zero-asset WebAudio + Telegram Haptic feedback, `<canvas>` background renderer with `prefers-reduced-motion` & background-tab auto-pause, wallet top-ups, and automated digital key delivery.
  - **Admin Control Plane (`miniapp/admin`):** Mobile-friendly `Sheet` drawer UX covering inventory & duplicate-key detection, order fulfillment/refunds with automatic key revocation, RBAC permissions, user ledger auditing, coupon constraints, media uploads, and targeted broadcasts.
- **Native Telegram Stars (`XTR`) & Multi-Rail Checkout:** End-to-end Telegram Stars invoice generation, instant key fulfillment, and **atomic out-of-stock Stars refunding** directly via the Telegram Bot API, alongside wallet, Binance Pay, and PayPal top-up flows.
- **Defense-in-Depth API Hardening:**
  - Cryptographic Telegram `initData` HMAC signature validation with **replay-attack prevention**.
  - Ephemeral/strict JWT configuration (no hardcoded fallback secrets) and role-scoped admin middleware.
  - **ReDoS-safe** search query sanitization, strict field whitelisting on update routes, **binary magic-byte validation** on uploaded media, idempotent order confirmation locks (preventing double key delivery), and endpoint rate limiting on coupons and payment proofs.
- **Resilient Cloud Deployment (`railway.toml` / `nixpacks.toml`):** Non-blocking `/health` readiness endpoint that responds immediately during asynchronous MongoDB connection retries, paired with fingerprinted static asset caching (`Cache-Control` immutable JS/CSS + uncached HTML shell).
- **12-Language Bidirectional i18n:** Full localization across 12 languages (including RTL layout switching for Arabic and Urdu) synchronized between the Telegram bot and WebApp profile state.

---

## System Architecture

```mermaid
flowchart TD
    U["Telegram Client / WebView"] -->|WebApp initData HMAC| API["Node.js + Express API (src/index.js)"]
    U -->|Bot Webhooks & XTR Invoices| BOT["Telegraf Bot Layer (src/bot/)"]
    CUST["Customer React SPA<br/>(miniapp/customer)"] --> API
    ADM["Admin React SPA<br/>(miniapp/admin)"] --> API
    BOT --> DB[("MongoDB<br/>Users · Orders · Keys · Ledger")]
    API --> DB
```

---

## Repository Structure

```text
.
├── src/                         # Node.js / Express backend & Telegraf webhook/polling handlers
│   ├── index.js                 # HTTP server, /health readiness probe, auth & security middleware
│   ├── bot/                     # Web-first Telegram bot commands, XTR Stars payments & webhooks
│   └── utils/                   # Custom emoji fallback engine, UI config & crypto helpers
├── miniapp/
│   ├── customer/                # Customer storefront React SPA (Vite + Tailwind CSS)
│   │   └── src/                 # Store state, checkout sheets, i18n (12 locales), tabs & UI
│   └── admin/                   # Mobile-first Admin Dashboard React SPA
│       └── src/pages/           # Dashboard, Orders, Products, Inventory, Users, Coupons, Media
├── docs/README_AR.md            # Detailed Arabic feature & operator guide
├── CHANGELOG.md                 # Full engineering release history (v3.0 -> v5.1)
├── nixpacks.toml                # Automated multi-SPA build pipeline
└── railway.toml                 # Healthcheck & restart policy configuration
```

---

## Local Development

```bash
git clone https://github.com/ilyesguers/telegram-miniapp-store.git
cd telegram-miniapp-store

# Install root & SPA dependencies, build both React bundles, and start server
npm install
npm run build
npm start
```

For hot-reload frontend development across the Customer and Admin apps:

```bash
cd miniapp/customer && npm install && npm run dev
cd miniapp/admin && npm install && npm run dev
```

### Required Environment Variables (`.env.example`)

| Variable | Description |
| :--- | :--- |
| `BOT_TOKEN` | Telegram Bot token issued by `@BotFather` |
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` | Cryptographic secret for admin & session tokens |
| `ADMIN_IDS` | Comma-separated authorized Telegram admin user IDs |
| `BASE_URL` | Public HTTPS deployment URL hosting the Mini App SPAs |
