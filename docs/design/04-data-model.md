# 04 — Data Model & Storage

MongoDB Atlas is provisioned. Atlas encrypts at rest by default and enforces TLS in transit; those
are baseline, not the interesting decisions. The interesting decisions are where candles live and
which fields are encrypted above the storage layer.

## Candle storage

**Decision: two stores, one hot, one cold.**

| Store | Contents | Read pattern |
|---|---|---|
| Mongo **time-series collection** `candles` | Rolling hot window (~90 days, all supported timeframes) | Point and short-range reads for the dashboard and the live bot loop |
| **Parquet** on object storage, partitioned `exchange/symbol/timeframe/year/` | Full history archive | Bulk columnar scans for backtests |

The reason for the split: a walk-forward run over 5 years of 1h bars reads ~44,000 rows per symbol
per fold, across a dozen folds, and needs only 6 columns. Mongo returns that as BSON documents you
then reassemble into a DataFrame — it is the wrong shape and it will be one to two orders of
magnitude slower than `pyarrow` reading a partitioned Parquet dataset with column pushdown. Putting
all history in Mongo makes the backtester the slowest part of the product, which is the part users
iterate against.

Both stores hold **closed bars only**. The forming bar lives in a separate short-TTL cache
(`forming_bars`), which makes the lookahead rule from [02](02-backtest-integrity.md#1-no-lookahead)
structurally enforced rather than remembered.

Time-series collection definition:

```js
db.createCollection("candles", {
  timeseries: { timeField: "ts", metaField: "key", granularity: "minutes" },
  expireAfterSeconds: 60 * 60 * 24 * 100      // hot window, ~100 days
})
// key = { exchange, symbol, timeframe }
```

Parquet is the archive of record. A nightly job promotes closed bars out of Mongo into Parquet and
verifies the row counts match before the Mongo TTL reclaims them.

## Ingestion and data quality

- **Backfill** via `ccxt.fetch_ohlcv` with pagination; **live** via websocket where the exchange
  offers it, REST polling as fallback.
- On every ingest window, check: expected vs. actual bar count, duplicate timestamps, monotonicity,
  and price jumps beyond an N-sigma threshold.
- Write the result to `data_quality`, one document per `(exchange, symbol, timeframe, date)` with a
  status of `ok` / `gaps` / `suspect`.
- **A backtest whose window overlaps a non-`ok` day refuses to run** and tells the user which days
  are bad. Silently backtesting over a gap produces a fabricated result — the engine either has
  trustworthy data or it declines.

`data_snapshot_id` (referenced by [02](02-backtest-integrity.md#8-reproducibility)) is a monotonic
id bumped whenever the archive is revised — a backfilled gap, a corrected print. It is what makes a
stored backtest reproducible after the exchange rewrites history.

## Indicators: compute, don't persist

Indicators are cheap and deterministic; a stale or corrupt derived series is expensive and invisible.

- **Backtests** compute indicators on the fly from Parquet. Never read them from a store.
- **The dashboard** reads a short-TTL cached snapshot (`indicator_snapshots`, TTL ≈ one bar) keyed
  by `(exchange, symbol, timeframe, bar_ts, fn, args_hash)`. This snapshot's hash also keys the
  shared analysis cache in [03](03-ai-contract.md#cost-control-on-the-analysis-path).

No long-lived indicator tables. The only thing worse than recomputing an EMA is serving one that
was computed from data you later corrected.

## Collections

| Collection | Purpose | Key indexes |
|---|---|---|
| `users` | Account, auth, 2FA secret, tier | `email` unique |
| `sessions` | Server-side session records | `token_hash` unique; `expires_at` TTL |
| `connections` | Exchange/AI credential references, per user | `(user_id, exchange)` unique |
| `strategies` | `StrategySpec` documents + lifecycle state | `(user_id, created_at desc)`; `spec_hash` |
| `backtests` | Results + reproducibility keys | `(spec_hash, data_window_hash, cost_model_hash, engine_version)` unique; `(user_id, created_at desc)` |
| `strategy_runs` | A paper or live deployment of one strategy | `(user_id, status)`; `(strategy_id, status)` |
| `order_intents` | Intended orders, written **before** sending | `client_order_id` unique |
| `trades` | Fills, reconciled against the exchange | `(strategy_run_id, bar_ts)`; `exchange_order_id` |
| `positions` | Current position per run/symbol | `(strategy_run_id, symbol)` unique |
| `risk_state` | Daily loss counters, halt flags, peak equity | `(strategy_run_id, utc_date)` unique |
| `leases` | Single-writer locks | `resource` unique; `expires_at` TTL |
| `analysis_cache` | Shared LLM analyses | `cache_key` unique; `expires_at` TTL |
| `news` | Headlines + sentiment tags | `dedupe_hash` unique; `(published_at desc)` |
| `data_quality` | Per-symbol-per-day ingest status | `(exchange, symbol, timeframe, date)` unique |
| `subscriptions` | Stripe mirror | `user_id` unique; `stripe_subscription_id` |
| `stripe_events` | Webhook idempotency | `stripe_event_id` unique |
| `audit_log` | Append-only action record | `(user_id, ts desc)`; `(action, ts desc)` |

`users` holds no secrets beyond `password_hash` and the TOTP secret (encrypted). No API keys, and
never a private key or seed phrase — see [06](06-security.md).

## Field-level encryption

The parent plan calls for CSFLE. Two mechanisms, used for different things:

**1. Application-level envelope encryption — for exchange and model API keys.** This is the
recommendation for the secrets that matter.

```
connections: {
  user_id, exchange, key_label,
  ciphertext,            # AES-256-GCM(secret, DEK)
  wrapped_dek,           # KMS-wrapped data key
  kms_key_id, nonce, created_at, last_used_at,
  permissions_verified: { trade: true, withdraw: false, verified_at }
}
```

Per-secret DEK from `GenerateDataKey`, only the wrapped DEK stored, decryption in worker memory
only. Chosen over CSFLE here because these fields are never queried — only fetched by `user_id` —
and because the worker process must decrypt them anyway. App-level envelope encryption is portable,
auditable in one small module, and adds no driver-side operational surface.

**2. CSFLE or Queryable Encryption — optional, for PII.** Worth knowing before you commit: it
requires a KMS provider, a key-vault collection, and the automatic-encryption shared library
alongside the driver. Queryable Encryption supports equality and range queries on encrypted fields;
classic CSFLE largely does not. If you adopt either, keep encrypted fields non-queryable where
possible so you are not designing indexes around cryptographic constraints.

**Never encrypted, because they must never exist:** private keys, seed phrases, mnemonics.

## Atlas configuration

- IP access list restricted to your backend and worker egress addresses. Not `0.0.0.0/0`, not
  temporarily.
- One database user per service, least privilege. The API service does not need write access to
  `audit_log` beyond insert; the ingest worker does not need read access to `connections`.
- `audit_log` gets a dedicated insert-only user, so a compromised API process cannot rewrite the
  record of what it did.
- Separate clusters or at minimum separate databases for dev and prod, with distinct credentials.
