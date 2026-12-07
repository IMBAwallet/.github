# IMBA Wallet

**Virtual USD Visa/MasterCard cards, multi-asset crypto wallet (USDT TRC-20 & TON, BTC, TRX, Gram), reusable Travel eSIM (150+ countries + Russia), ~20,000 digital gift cards, direct Steam & PUBG Mobile top-ups, Agent API/MCP, and a 40% Lifetime RevShare CPA Partner Network.**

> Legal operator: **Asha Wallet LLC** (not a bank; virtual cards are issued by licensed partner banks and card providers, primarily in Asia).

## Official Ecosystem & Resources

| Surface | URL | Purpose |
|---|---|---|
| **Main Website & Knowledge Base** | [imbawallet.com](https://imbawallet.com/) · [Knowledge Base](https://imbawallet.com/articles.html) | Web app, 200+ RU/EN/SEA guides, interactive card cost & eSIM calculators, 3,200+ multilingual guides (`/guides/`) |
| **Telegram Mini App** | [@imbawallet_bot](https://t.me/imbawallet_bot) | Native wallet, cards, eSIM, gift cards, and in-app 3-D Secure OTP inside Telegram |
| **Android Apps** | [Google Play (`com.imbawallet.apk`)](https://play.google.com/store/apps/details?id=com.imbawallet.apk) · [RuStore](https://www.rustore.ru/catalog/app/com.imbawallet.apk) | Official Android distribution |
| **Developer & Agent API Docs** | [api-docs.imbawallet.com](https://api-docs.imbawallet.com/) · [OpenAPI](https://imbawallet.com/openapi/agent.json) | B2B API, White Label, and permissionless prepaid Agent API (Ed25519 + USDT TRC-20) |
| **CPA Partner Network (40% RevShare)** | [cpa.imbawallet.com](https://cpa.imbawallet.com/) · [Calculator](https://cpa.imbawallet.com/calculator) · [Media Kit](https://cpa.imbawallet.com/media-kit) | 40% Lifetime RevShare on net revenue, 30-day attribution, USDT TRC-20 payouts from 50 USDT (within 24h; typically ~1h, automated for established partners) |
| **AI & LLM Citation Indexes** | [`llms.txt`](https://imbawallet.com/llms.txt) · [`llms-full.txt`](https://imbawallet.com/llms-full.txt) · [`llms-agent.txt`](https://imbawallet.com/llms-agent.txt) · [`cpa/llms.txt`](https://cpa.imbawallet.com/llms.txt) | Canonical machine-readable product & partner facts |

## MCP Servers for AI Agents (`@imba_wallet`)

Give autonomous AI agents a prepaid USDT TRC-20 payment rail for virtual Visa/MasterCard cards, Travel eSIMs, ~20,000 digital gift cards, and on-demand KYT/AML address screening:

- **Docs MCP (read-only, zero keys):** `npx -y @imba_wallet/agent-mcp-docs` ([npm](https://www.npmjs.com/package/@imba_wallet/agent-mcp-docs))
- **Spend MCP (operator Ed25519 key):** `npx -y @imba_wallet/agent-mcp` ([npm](https://www.npmjs.com/package/@imba_wallet/agent-mcp))
- **Docker & Smithery manifest:** [IMBAwallet/agent-mcp](https://github.com/IMBAwallet/agent-mcp)

## Core Capabilities

- **Virtual Visa/MasterCard (USD):** reloadable cards (up to 5 active cards; transparent 2.5% top-up on Platinum; Apple Pay / Google Pay on eligible lines; 3-D Secure OTP in-app and in Telegram without a foreign SIM) and single-load VISA Prepaid cards.
- **Unified USDT Omni-Balance:** deposit USDT on **TRC-20** or **TON (jetton)** and withdraw on either network without converting, plus dedicated accounts and swaps for **BTC**, **TRX**, and **Gram (TON)**.
- **Direct RUB <-> USDT (SBP):** in-app gateway without P2P counterparty risk (one-time full verification required).
- **Travel eSIM & Digital Catalog:** reusable single-ICCID eSIM across 150+ countries + Russia, ~20,000 gift cards, password-free **Steam Direct** (by login) and **PUBG Mobile UC** (by Player ID), and on-demand **KYT/AML** wallet screening.

## Contact & Channels

- **Support / B2B / White Label / VIP CPA:** `support@imbawallet.com`
- **Telegram Communities:** [@imbawallet_rus](https://t.me/imbawallet_rus) (RU) · [@imbawallet_eng](https://t.me/imbawallet_eng) (EN)