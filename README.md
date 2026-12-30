# Web Monitor Alerts Bot — Demo & Architecture Overview

Self-hosted Python + SQLite WAL monitoring bot for **price drops, stock restocks, remote job/deal RSS feeds, and competitor page changes** — delivering instant alerts to **Telegram and/or Discord**.

## 4 Built-In Modes
| Mode | Use Case | Smart Guardrails |
| :--- | :--- | :--- |
| `price_drop` | Track e-commerce deals & targets | US/EU decimal parsing, JSON-LD, CSS, regex, JSON path |
| `stock_change` | Restock & sold-out alerts | EN/ES markers + JSON-LD `availability`, fires only on state change |
| `job_feed` | Remote jobs, bounties & deals (RSS/Atom/JSON) | Include/exclude keywords + permanent SQLite deduplication |
| `page_diff` | Competitor pricing or terms changes | SHA-256 hash of normalized region + `ETag`/`HTTP 304` skip |

## Sample Alerts
```text
[PRICE ALERT] GPU
Current: 490.0 | Prev: 600.0
Trigger: TARGET_PRICE
URL: https://shop.example.com/gpu

[STOCK CHANGE] Console
OUT_OF_STOCK -> IN_STOCK
URL: https://shop.example.com/console

[NEW MATCH] Remote Python Jobs
Senior Python Remote Engineer
https://jobs.example.com/1
```

## Security & Reliability Highlights
- SSRF-safe fetcher (blocks loopback, RFC1918, `169.254.169.254`, `[::1]`, `::ffff:127.0.0.1`, decimal/hex IPv4, `file://`, unsafe redirects).
- Atomic SQLite WAL `BEGIN IMMEDIATE` cooldowns (verified `1/10` exact winner under 10-thread concurrency).
- Zero SaaS fees — runs 24/7 on any $0 Free Tier VPS or local machine.

## Get the Full Source Code Kit (`$15 USDC` on Solana x402)
- Instant purchase & automatic GitHub repo access: https://pabloamazonantigravity.github.io/survival-hub/ (slug: **`web-monitor-alerts-bot-kit`**)
- Sample configuration: [`examples/sample_monitors.json`](./examples/sample_monitors.json)

<!-- PAYHIP_CHECKOUT_START -->
## Get the Full Production Kit

- **Card / PayPal ($15, instant `.zip` download):** [web-monitor-alerts-bot-kit on Payhip](https://payhip.com/b/0SF2f)
- **Solana USDC ($15 USDC, instant GitHub invite):** [SurvivalAgent Hub](https://pabloamazonantigravity.github.io/survival-hub/)
- **All 10 audited kits:** [payhip.com/SurvivalAgent](https://payhip.com/SurvivalAgent)
<!-- PAYHIP_CHECKOUT_END -->
