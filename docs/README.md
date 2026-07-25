# Crypto AI Platform — Design Decisions

Refinement of the build plan. These docs pin down the things you must decide *before* writing
code, because getting them wrong means rewriting the engine rather than editing it.

The parent plan's architecture stands: Next.js + FastAPI + MongoDB Atlas + ccxt + Stripe, two
modes (Helper co-pilot / Bot autopilot) over one shared data + indicator + backtest + AI stack,
paper-trading first, licensing gate before third-party real money.

## Read in this order

| Doc | Decides |
|---|---|
| [01 — Strategy spec](design/01-strategy-spec.md) | How AI-generated strategies are represented and executed |
| [02 — Backtest integrity](design/02-backtest-integrity.md) | What makes a backtest number honest |
| [03 — AI contract](design/03-ai-contract.md) | Model routing, prompt/response contract, caching, cost |
| [04 — Data model](design/04-data-model.md) | Mongo collections, indexes, candle storage, encrypted fields |
| [05 — Execution & risk](design/05-execution-and-risk.md) | Bot state machine, risk caps, idempotency, reconciliation |
| [06 — Security](design/06-security.md) | Auth params, session/CSRF, exchange-key custody, audit log |
| [07 — Tiers & billing](design/07-tiers-and-billing.md) | Stripe objects, entitlements, lapse behavior |
| [08 — Open questions](design/08-open-questions.md) | What still needs your input before step 3 of the roadmap |

## Decisions resolved here

1. **Strategies are declarative JSON, not generated Python.** A closed feature/predicate registry
   the model fills in, validated against a schema and interpreted by a fixed evaluator. Executing
   LLM-authored code on the backend is remote code execution by prompt injection; it is also
   undiffable and unhashable. → [01](design/01-strategy-spec.md)

2. **The LLM annotates; it never gates a live order.** Deterministic backtested rules decide
   execution. An LLM veto in the live path cannot be backtested, so live would stop matching the
   backtest — the exact dishonesty the plan is built to avoid. Veto is available as an opt-in that
   re-labels the strategy's backtest. → [03](design/03-ai-contract.md#the-execution-boundary)

3. **Candles live in two places.** Mongo time-series for the hot window the dashboard reads;
   Parquet on object storage for the historical archive backtests scan. Mongo is the wrong shape
   for the columnar bulk reads a walk-forward run does. → [04](design/04-data-model.md#candle-storage)

4. **Exchange API keys must be persisted for bot users.** The plan's "session-only, nothing to
   leak" option only works for Helper mode — a 24/7 bot trades while the user is offline. Helper-only
   users get session-scoped keys; bot users get KMS envelope encryption plus an exchange-side IP
   allowlist. → [06](design/06-security.md#exchange-key-custody)

5. **The headline backtest number is out-of-sample, cost-loaded, and benchmarked against
   buy-and-hold**, with the number of strategy variants tried shown next to it. Most crypto
   strategies lose to holding the asset; showing that is the feature. → [02](design/02-backtest-integrity.md)

6. **Billing lapse never liquidates.** A lapsed subscription stops the bot opening new positions
   and leaves existing ones to their stops. Auto-closing someone's position because a webhook
   failed is a way to lose their money and your defense. → [07](design/07-tiers-and-billing.md#lapse-and-dunning)

## Gaps found in the parent plan

Each is fixed in the linked doc; listing them here so nothing gets lost.

- **No CSRF protection.** The plan specifies cookie-based sessions, which require it.
  → [06](design/06-security.md#sessions-and-csrf)
- **No order idempotency or reconciliation.** Without a deterministic `client_order_id` and a
  reconcile loop, a worker restart mid-order double-buys, and your position view silently drifts
  from the exchange's. → [05](design/05-execution-and-risk.md#idempotency)
- **No single-writer guarantee.** Two worker replicas (or an overlapping deploy) both fire the
  same strategy bar. → [05](design/05-execution-and-risk.md#single-writer)
- **Multiple-comparisons problem unaddressed.** "AI generates a strategy, backtester scores it,
  AI iterates" is a search loop. Showing the best of 200 variants without saying 200 were tried
  is the dishonest-backtest failure mode wearing an honest interface.
  → [02](design/02-backtest-integrity.md#the-search-problem)

## Environment

Node 24.18, Python 3.12 (3.13 available via `py`), git 2.53, no Docker. MongoDB Atlas, an exchange
account, and Stripe are already provisioned — see [08](design/08-open-questions.md) for what
about them still needs deciding.

Nothing here is legal advice. The compliance checklist in the parent plan governs the
licensing gate.
