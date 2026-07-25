# 08 — Open Questions

These need your answer before the corresponding roadmap step. Ordered by how much rework a late
answer causes.

## 1. Which exchange, and spot or derivatives?

**Blocks:** data layer (roadmap step 3), cost model, risk controls.

You have an exchange account; which venue, and what instruments? The consequences differ a lot:

| | Spot | Perpetuals / margin |
|---|---|---|
| Cost model | Fees + spread + slippage | Also **funding rates**, which frequently dominate PnL |
| Risk | Position can go to zero | Liquidation, so max-drawdown caps become load-bearing rather than prudent |
| Backtest | As specified in [02](02-backtest-integrity.md) | Must model funding and margin, or results are fiction |
| Regulatory | Simpler | Materially heavier in most jurisdictions |

**Recommendation: spot only for v1.** Perps triple the backtester's surface area and add a loss mode
(liquidation) that no amount of good software prevents. Add them once the spot path has run
honestly for a while.

Also needed: does your venue support **client order ids** ([05](05-execution-and-risk.md#idempotency))
and **API key IP allowlisting** ([06](06-security.md#reducing-blast-radius-on-stored-keys))? Both
are assumed by the design. If the answer is no to either, tell me and I'll design the fallback.

## 2. Jurisdiction

**Blocks:** the compliance checklist, and therefore anything touching third-party money.

Where are you, and where do you intend to serve users? This determines whether auto-trading user
funds makes you an investment adviser, a money transmitter, both, or something else; which exchange
APIs are even available to you; and what KYC/AML you owe. It also changes the tier design if some
features can't be offered in some markets.

Nothing in these docs is legal advice. This is the question to take to a securities/fintech lawyer
before building anything that touches someone else's real money.

## 3. Hosting for the 24/7 worker

**Blocks:** deployment, and the IP allowlist in [06](06-security.md).

The parent plan lists Vercel for the frontend and Render/Fly/Railway for the backend. Two
constraints that narrow it:

- **The worker must be a persistent process**, not serverless. Vercel cannot host the bot loop;
  the ingest and execution loops run continuously and hold leases.
- **You need stable egress IPs** for exchange API key allowlisting. Verify static-egress support on
  whichever platform you choose — it is often a paid add-on and occasionally unavailable.

You need at least three deployables: the Next.js frontend, the FastAPI API, and the worker. The
worker should be separately scalable and separately deployable from the API, because a frontend
deploy should never restart something holding a position.

No Docker locally right now, which is fine for development but means you'll be testing the
container build in CI rather than on your machine.

## 4. BYOK vs. platform keys

**Blocks:** the AI service (roadmap step 5) and the tier design.

Whether users supply their own model API key, or you supply one and bill for usage through tiers.
This is a bigger architectural decision than it looks:

| | Platform keys | BYOK |
|---|---|---|
| Shared analysis cache | **Works** — one call serves every user on that bar | **Impossible** — each user bills separately |
| Cost per analysis | Amortized across users | Full cost per user, every time |
| Prompt caching | Effective across all traffic | Only within one user's own requests |
| Model/effort control | Yours; your evals stay valid | User's; quality varies unpredictably |
| Your COGS | Real, needs tier limits | Near zero |
| Secret handling | One secret you control | A stored secret per user ([06](06-security.md)) |

**Recommendation: platform keys, with the shared bar-keyed cache.** It is what makes the analysis
panel affordable at scale, keeps quality reproducible, and avoids storing another per-user
credential. Offer BYOK later as an enterprise option if someone asks — but design the caching layer
for platform keys now, because retrofitting a cross-user cache onto BYOK is not possible.

## 5. Symbol universe and timeframes

**Blocks:** data layer sizing, ingest cost, storage layout.

How many symbols and which timeframes? This sets your ingest volume, Parquet partition count, and
the per-bar cost of the analysis cache. 10 symbols × 4 timeframes is a very different system from
200 × 8.

**Suggested v1:** 5–10 liquid pairs, timeframes `15m`, `1h`, `4h`, `1d`. Enough for real strategies,
small enough that the archive and the cache stay cheap. Illiquid pairs also make the slippage model
the dominant term in every backtest, which is a bad place to start.

## 6. News and sentiment source

**Blocks:** the news half of the data layer.

Which headlines API? Cost, rate limits, historical coverage, and licensing terms all matter — in
particular, whether the terms permit you to store headlines and derive sentiment from them, and
whether you may show the text to users or only link to it. Historical coverage matters separately:
without it you cannot include news-derived features in a backtest at all, which is worth knowing
before you design around them.

## 7. Deletion policy for trade and audit history

**Blocks:** the deletion path in [06](06-security.md#data-protection).

"Delete my account" conflicts with financial recordkeeping and with an append-only audit log. The
resolution is a legal question with a technical implementation, so it needs answering before you
build the deletion path rather than after — retrofitting selective retention into an append-only
log is unpleasant.

---

## Answered already

Recorded so they don't get re-litigated:

- **Database:** MongoDB Atlas, provisioned. Storage layout in [04](04-data-model.md).
- **Payments:** Stripe, provisioned. Design in [07](07-tiers-and-billing.md).
- **Exchange access:** account exists; ccxt is the abstraction. Venue-specific questions in §1.
- **Model:** `claude-opus-5` for analysis and generation, `claude-haiku-4-5` batched for sentiment
  ([03](03-ai-contract.md#model-routing)).
- **Strategy representation:** declarative `StrategySpec`, not generated code
  ([01](01-strategy-spec.md)).
- **LLM in the execution path:** advisory by default, never gating
  ([03](03-ai-contract.md#the-execution-boundary)).
