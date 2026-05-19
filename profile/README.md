# Syncopy

**Local-first trade copier for Tradovate.** One leader account fills,
multiple followers mirror — running entirely on the trader's own
machine, no cloud relay in the execution path.

Built for prop firm traders who hold multiple evaluation, funded, or
live accounts on Tradovate-routed firms (Apex Trader Funding,
MyFundedFutures, Tradeify, Take Profit Trader, Lucid Trading) and want
to apply the same trading decisions across those accounts without a
subscription-based cloud copier in between.

🌐 **[syncopy.app](https://syncopy.app)** — full product info, FAQ,
and waitlist signup.

---

## Why local-first

| | Cloud copiers (Tradesyncer / Tradecopia / Replikanto) | Syncopy |
|---|---|---|
| Execution path | Tradovate → cloud → cloud-provider → Tradovate | Tradovate → your machine → Tradovate |
| Failure modes | Cloud outage, thundering-herd reconnect, ghost orders, mystery glitches | Single dependency: Tradovate itself |
| Pricing model | $39–149 / month subscription | **$99 one-time** (Core) + optional subscription tiers |
| Data ownership | Trades transit a third-party server | Stays on your machine |
| State after a crash | Often lost; orders go silent | Persisted to local SQLite, recovers on restart |
| Reliability if cloud provider is down | Stops working | Keeps working |
| Reliability if your machine is down | Keeps working (cloud takes over) | Stops working until you're back online |

Different trade-offs, neither strictly better. Syncopy is the right
choice if you'd rather have predictable latency, no third party in
your execution path, and a one-time price.

---

## Pricing

- **Core** — **$99 one-time purchase**, lifetime updates included.
  1 leader → 5 followers, per-follower multipliers, basic risk rules
  (daily loss cap, drawdown cascade stop), single machine. Hard caps
  enforced — no soft limits, no surprise upsells mid-session.
- **Pro** — optional subscription, post-launch. Adds advanced
  configuration for traders running more complex multi-account setups.
  Pricing and feature list announced closer to release.
- **Elite** — optional subscription, post-launch. Builds on Pro with
  additional power-user features. Pricing and feature list announced
  closer to release.

Pro and Elite pricing finalised closer to public release. If a
subscription tier is ever cancelled, the software falls back to Core
— not to a disabled state. Core stays working forever once purchased.

---

## Supported prop firms

| Firm | Status | Source |
|---|---|---|
| Apex Trader Funding | ✅ Supported (V1 lead firm) | Written support confirmation (May 2026) + User Agreement clauses |
| MyFundedFutures | ✅ Supported | Written support confirmation (May 2026) — same-firm and cross-firm both permitted |
| Tradeify | 🔍 Validation pending | Pre-build outreach planned |
| Take Profit Trader | 🔍 Validation pending | Pre-build outreach planned |
| Lucid Trading | 🔍 Validation pending | Pre-build outreach planned |
| Topstep | ⏸ Lower priority | Restrictive policies, partial migration to TopstepX |

**Cross-trader copying is prohibited by design.** Apex and
MyFundedFutures both prohibit copying trades between accounts of
different users, and Syncopy is architected for single-trader
multi-account use only. The software enforces single-email-per-firm;
it has no mechanism to copy between accounts of two different people.

---

## How Syncopy compares

|                          | Syncopy             | Tradesyncer             | Tradecopia              | Copilink                          |
|--------------------------|---------------------|-------------------------|-------------------------|-----------------------------------|
| Architecture             | Local desktop app   | Cloud (browser)         | Local desktop app       | NinjaTrader 8 add-on              |
| Requires NinjaTrader 8   | No                  | No                      | No                      | Yes                               |
| Tradovate support        | Native              | Cloud relay             | Native                  | Via NT8's Tradovate connector     |
| Pricing model            | One-time + tiers    | Subscription            | Subscription            | One-time + sub options            |
| Price (May 2026)         | **$99 one-time** (Core) + optional tiers | $49 / $99 / $149 per month | $49.99 / $149.99 per month (Pro Desktop / Pro+ Web) | $226.88 (Basic) / $397.88 (Risk) one-time |
| Works with TradingView   | Via Tradovate broker integration | Pine Script + manual | Pine Script + manual | Pine Script + manual (via NT8) |
| Free trial / refund      | 30-day money-back   | 7-day free trial        | 7-day free trial        | 7-day free trial                  |

Verified on each vendor's pricing page in May 2026.

---

## FAQ

**What is Syncopy?**
A local trade copier for Tradovate. It mirrors manually-placed
trades from one account (the leader) to multiple other accounts
(followers) under the same prop firm login, or across the trader's
own accounts at different Tradovate-routed prop firms.

**Is Syncopy cloud-based?**
No. It runs entirely on the user's own machine, with a direct
WebSocket connection to Tradovate. No data passes through Syncopy
servers — there are no Syncopy servers in the execution path.

**How does pricing work?**
Core is a one-time $99 purchase with lifetime updates. Optional Pro
and Elite subscription tiers add advanced features post-launch. If a
subscription is cancelled, the software falls back to Core.

**Which prop firms work with Syncopy?**
Apex Trader Funding and MyFundedFutures are supported for V1 — both
have confirmed in writing that copying trades between a trader's own
accounts is permitted (same-firm and cross-firm). Tradeify, Take
Profit Trader, and Lucid Trading are on the validation list.

**Is there a one-time-payment alternative to Tradecopia?**
Syncopy. Same local-first approach (both run as desktop apps), but
Syncopy is Tradovate-native (no NinjaTrader dependency) and uses a
one-time purchase model for the Core version, vs. Tradecopia's
$49.99–149.99 / month subscription.

**Do I need NinjaTrader 8?**
No. Syncopy is a standalone Windows application that connects
directly to Tradovate. NinjaTrader-based copiers like Replikanto and
Copilink require NT8 as a host platform; Syncopy doesn't.

**When will Syncopy launch?**
When 1,000 traders are on the waitlist at
[syncopy.app](https://syncopy.app). There's no fixed date — the
threshold is a demand signal before shipping a product that handles
real money.

---

## Status

**Pre-launch, not yet usable with real money.** All copier logic is
implemented and unit-tested. End-to-end testing against a live Apex
evaluation account is in progress (May 2026).

Source code is developed in a private repository for now. The launch
track — commercial binary release vs source-available — will be
decided based on waitlist signal. This profile is the public-facing
entry point.

For product updates and beta access:
**[syncopy.app](https://syncopy.app)**

---

## Roadmap (public summary)

**Now → Beta release**
- Waitlist demand signal (1,000 signups before beta ships)
- End-to-end live testing against real Tradovate accounts
- Code signing certificate for Windows installer
- Payment processor + license key system
- Terms of service + privacy policy review

**After V1 ships**
- More prop firms (Tradeify, Take Profit Trader, Lucid Trading)
- TradingView webhooks as a trade source
- Exploring Rithmic-direct integration for NinjaTrader, Quantower, and
  standalone Rithmic users

---

## Contact

- 🌐 Website: **[syncopy.app](https://syncopy.app)**
- 𝕏 / Twitter: [@Syncopy_app](https://x.com/Syncopy_app)
- 📧 Email: hello@syncopy.app

For waitlist signup with a 3-question qualifying form (prop firm,
account count, current copier in use), visit the waitlist on
[syncopy.app](https://syncopy.app).
