# 05 — Execution & Risk

Covers the paper and live bot loop. Everything here applies to paper mode too — paper that behaves
differently from live teaches users the wrong thing.

## State machine

A strategy advances only through these states, and only by passing the gate on each edge:

```
draft ──▶ backtested ──▶ paper_pending ──▶ paper_running ──▶ paper_passed
                                                                  │
                                                                  ▼
                                                          live_eligible ──▶ live_running
                                                                                 │
                                                       halted ◀─────────────────┘
                                                          │
                                                          ▼
                                                       stopped
```

| Edge | Gate |
|---|---|
| `draft → backtested` | Spec validates; backtest completes over an `ok` data window |
| `backtested → paper_pending` | All promotion gates in [02](02-backtest-integrity.md#7-promotion-gates) |
| `paper_running → paper_passed` | Minimum wall-clock duration **and** minimum trade count in paper. Weeks, per the parent plan — a strategy that hasn't traded 30 times in paper hasn't been observed. |
| `paper_passed → live_eligible` | Account has 2FA enabled, risk caps explicitly set, risk disclosure acknowledged with a recorded timestamp |
| `live_eligible → live_running` | Entitlement check ([07](07-tiers-and-billing.md)) plus, until the licensing gate is cleared, the account is yours |
| `* → halted` | Any risk breach, stale data, or reconciliation mismatch |

`halted` requires an explicit human reset. It does not time out back into `live_running` — a bot
that un-halts itself defeats the point of halting.

## Risk controls

Enforced in a single `check_risk()` gate that every order passes through. Not advisory, not
per-strategy code: one chokepoint, so there is exactly one place to audit.

| Control | Default | Notes |
|---|---|---|
| Per-order notional cap | min(2% equity, configured absolute) | Both bounds, always |
| Max position per symbol | 10% equity | |
| Max total gross exposure | 30% equity | Across all runs for the user |
| Max concurrent positions | 3 | Per user, not per strategy |
| Daily loss cap | 3% of start-of-day equity | Realized + unrealized. Breach → halt for the UTC day |
| Max drawdown from peak | 15% | Breach → halt pending manual reset |
| Max orders per hour | 20 | Runaway/loop protection |
| Mandatory stop-loss | required | Spec without one is rejected at validation ([01](01-strategy-spec.md)) |
| Stale-data kill | 60s | If the last tick is older than this, place no orders |
| Price sanity | 3% | Reject if the fill reference deviates from the cached mid by more than this |
| Kill switch | — | Single flag, checked before every order, plus a "flatten all" action |

Defaults are starting points for your own account. Every one is per-user configurable within
tier-enforced ceilings, and changing them requires step-up re-authentication
([06](06-security.md#step-up-authentication)).

Counters live in `risk_state`, keyed `(strategy_run_id, utc_date)`. Peak equity is persisted, not
recomputed from trade history at startup — recomputing means a restart resets the drawdown
counter, which is the one thing that must survive a restart.

## Idempotency

The parent plan has no order-idempotency story. Without one, a worker that crashes between "send
order" and "record order" re-sends on restart and double-buys.

**Every intended order gets a deterministic id:**

```python
client_order_id = b58(sha256(f"{strategy_run_id}:{bar_ts}:{symbol}:{side}:{seq}")[:16])
```

Deterministic in the inputs, so a retry after a crash produces the *same* id and the exchange
rejects it as a duplicate rather than filling it twice.

**Write the intent before sending:**

1. Insert into `order_intents` with `status: "pending"` and the `client_order_id`. The unique index
   on `client_order_id` means a duplicate attempt fails here, before any network call.
2. Send to the exchange with the id attached.
3. Update the intent with the exchange's response.
4. If step 2 or 3 fails or times out, leave it `pending` — reconciliation resolves it. **Never
   assume a timeout means the order didn't reach the exchange.**

**Verify your exchange supports client order ids** before relying on this — ccxt exposes it via
`params` and coverage varies by venue. If yours doesn't, the fallback is: write the intent, then on
restart scan recent orders via `fetch_orders` within a bounded time window and match on
`(symbol, side, amount, timestamp)` before placing anything new. Slower and fuzzier, so prefer a
venue that supports the id.

## Reconciliation

**The exchange is the source of truth. Always.** Your database holds a cache of the exchange's
state, and caches drift.

Every 30 seconds per active run:

1. Fetch open orders, balances, and recent fills.
2. Resolve every `pending` intent to `filled`, `partial`, `cancelled`, or `never_placed`.
3. Diff exchange positions against `positions`.
4. On mismatch: **halt the run, alert, do not self-correct.** An unexplained position is either a
   bug in your code or activity you don't control; guessing which and adjusting is how a small bug
   becomes a large loss.

Handle partial fills explicitly. A half-filled order is a real position with a real stop-loss
requirement, and treating it as either "filled" or "not filled" is wrong in different expensive ways.

## Single-writer

Two worker replicas — or a rolling deploy where old and new overlap for thirty seconds — will both
process the same bar for the same strategy and place two orders. `client_order_id` catches the
identical case; it does not catch two workers computing slightly different `seq` values.

**A run may only be acted on by the holder of its lease:**

```
leases: { resource: "run:<strategy_run_id>", holder: <worker_id>,
          fencing_token: <int>, expires_at: <ts> }
```

- Acquire by conditional upsert on an expired or absent lease; increment `fencing_token`.
- Renew every few seconds; a worker that cannot renew **stops trading immediately** rather than
  finishing its cycle.
- Include the fencing token on every order intent. An intent bearing a stale token is rejected at
  the risk gate — this catches the paused-then-resumed worker that still believes it holds the lease.

TTL index on `expires_at` handles cleanup.

## Broker interface and paper parity

One interface, two implementations:

```python
class Broker(Protocol):
    def place(self, order: OrderIntent) -> OrderAck: ...
    def cancel(self, client_order_id: str) -> None: ...
    def open_orders(self) -> list[Order]: ...
    def positions(self) -> list[Position]: ...
    def balances(self) -> Balances: ...
```

`CcxtBroker` talks to the exchange. `PaperBroker` simulates fills at real prices.

**`PaperBroker` uses the identical cost model as the backtester**
([02](02-backtest-integrity.md#2-cost-model-deliberately-pessimistic)) — same fee tier, same spread
assumption, same slippage function, and fills at the next bar's open. If paper uses a cheaper cost
model than the backtest, paper looks better than the backtest, live looks worse than both, and the
user learns that your numbers don't mean anything.

Use the exchange's sandbox/testnet for `CcxtBroker` integration tests where one exists — verify
availability for your specific venue, since sandbox offerings change and some have been
discontinued.

## Rate limits

- Enable ccxt's built-in limiter (`enableRateLimit`), and add your own token bucket **per API key**
  — exchange limits are per key, so a user's key is their own budget, not a global pool.
- Back off on 429 and on venue-specific ban codes; a repeated 429 escalates to a temporary halt for
  that connection rather than a tight retry loop.
- Websocket reconnects use exponential backoff with jitter. A reconnect storm across users looks
  like an attack to the exchange and gets your IPs banned.

## The engine loop

```
per bar, per active run:
  renew lease ─────────────────── else stop
  check kill switch ───────────── else halt
  load closed bars + compute features
  evaluate entry / exit predicates
  size position, derive stop-loss and take-profit
  (optional) request TradeReview — logged, advisory only by default
  check_risk() ────────────────── else skip + log the reason
  place via Broker with deterministic client_order_id
  audit-log everything, including skips
```

**Log the skips.** "The bot did nothing today" needs an answer, and "daily loss cap reached at
11:04 UTC" is that answer.

## Observability

- Structured JSON logs with a request/run correlation id on every line.
- Metrics: orders placed, rejected by which risk control, reconciliation mismatches, lease
  losses, data staleness, model call latency and validation-failure rate.
- Alert on: any reconciliation mismatch, any halt, staleness beyond threshold, a lease flapping
  between workers.
- Never log a secret. Scrub credential fields from exception payloads and error reports at the
  logging-handler level, not at each call site.
