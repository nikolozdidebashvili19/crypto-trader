# 03 — AI Contract

All model calls go through the FastAPI backend. The browser never holds a model key, never sees a
raw model response, and never receives model output that failed validation.

## Model routing

| Job | Model | Why |
|---|---|---|
| Market analysis (Helper panel) | `claude-opus-5` | Needs to reason over indicator + news context and produce calibrated, hedged output. |
| Strategy generation & refinement | `claude-opus-5` | Hardest reasoning task in the product; also the one where a bad answer costs the user money. |
| Headline sentiment tagging | `claude-haiku-4-5` via the Batch API | High volume, simple classification, latency-insensitive. |
| Headline digest for the analysis prompt | `claude-haiku-4-5` | Compress 50 tagged headlines into a short digest before Opus sees them. |

Current first-party pricing, per million tokens:

| Model | Input | Output |
|---|---|---|
| `claude-opus-5` | $5.00 | $25.00 |
| `claude-sonnet-5` | $3.00 ($2.00 intro through 2026-08-31) | $15.00 ($10.00 intro) |
| `claude-haiku-4-5` | $1.00 | $5.00 |

Batch API is 50% off both directions. Prompt cache reads are ~0.1×; cache writes 1.25× (5-minute
TTL) or 2× (1-hour TTL).

**Documented cost lever, not a default:** `claude-sonnet-5` on the analysis panel is roughly 40%
cheaper than Opus and, until 2026-08-31, closer to 60%. Decide it with an eval set on your own
prompts, not by reading the price table — analysis quality is the product. Keep strategy
generation on Opus regardless.

## Request shape

Opus 5 specifics that change the code you'd otherwise write from memory:

- **Thinking is on by default.** Omitting the `thinking` parameter runs adaptive thinking; it is
  not off. Thinking tokens bill as output, and `max_tokens` caps thinking *plus* response text
  together — so size `max_tokens` with headroom or responses truncate mid-answer.
- **`temperature`, `top_p`, `top_k` are rejected with a 400.** Steer with the prompt. If you want
  determinism-ish behavior for analysis, use `output_config={"effort": "low"}` and a tighter prompt.
- **Effort** is `output_config={"effort": ...}`, default `high`. Sweep `low`/`medium`/`high` on your
  own eval set — on Opus 5 the low end is unusually strong, and it is the main cost/latency lever.
- **Stream anything with `max_tokens` above ~16000**, or you risk an SDK HTTP timeout.
- **Check `stop_reason` before reading `content`.** Safety classifiers can decline a request and
  return HTTP 200 with `stop_reason: "refusal"` and an empty or partial `content`. Indexing
  `content[0]` unconditionally will crash on a refusal.

## Response contracts

Two distinct schemas, because Helper output and Bot output have different jobs and different
regulatory framing.

### `MarketAnalysis` — Helper mode

Framed as market information and education. **Deliberately has no `buy`/`sell` field** — that
framing is what keeps Helper mode clear of personalized-investment-advice territory, per the
parent plan's compliance checklist.

```python
from typing import Literal
from pydantic import BaseModel, Field

class Observation(BaseModel):
    statement: str
    evidence_ids: list[str] = Field(min_length=1)   # must cite supplied figures

class MarketAnalysis(BaseModel):
    regime: Literal["trending_up", "trending_down", "ranging", "high_volatility", "unclear"]
    regime_confidence: Literal["low", "medium", "high"]
    indicator_reading: list[Observation]
    notable_levels: list[Observation]
    news_context: list[Observation]
    bias: Literal["mean_reversion_setup", "trend_continuation_setup",
                  "breakout_setup", "no_clear_setup"]
    disconfirming_evidence: list[Observation] = Field(min_length=1)   # always required
    risks: list[str] = Field(min_length=1)
    as_of: str
```

`disconfirming_evidence` being non-optional is a design choice: a model that must argue against its
own read produces better-calibrated output, and a UI that always shows the other side is harder to
mistake for a signal.

### `StrategyProposal` — generation mode

Wraps a `StrategySpec` ([01](01-strategy-spec.md)) plus the model's reasoning:

```python
class StrategyProposal(BaseModel):
    spec: StrategySpec
    hypothesis: str                  # the economic reason this might work
    expected_regime: str             # where it should do well
    expected_failure_mode: str       # where it should do badly — required
    changes_from_previous: list[str] # empty on first iteration
```

`expected_failure_mode` is required and is checked against the regime breakdown from
[02](02-backtest-integrity.md#6-regime-breakdown). A model that predicted its own failure mode
correctly is worth more trust than one that didn't.

### `TradeReview` — Bot mode, advisory only

```python
class TradeReview(BaseModel):
    assessment: Literal["consistent", "caution", "inconsistent"]
    reasons: list[Observation]
    evidence_ids: list[str]
```

Note the vocabulary: `consistent` / `inconsistent`, not `approve` / `veto`. The model is
commenting on whether current conditions match the strategy's stated assumptions. See below.

## The execution boundary

**Default: the model annotates. It does not gate.** Deterministic backtested rules produce the
order; `TradeReview` is recorded alongside it and shown to the user; the order proceeds either way.

The reason is not caution, it's arithmetic: **you cannot backtest an LLM veto.** If the model can
suppress trades in the live path, live results stop corresponding to the backtest that justified
the strategy — and every honesty guarantee in [02](02-backtest-integrity.md) becomes void, because
the thing you tested is no longer the thing that's running.

An opt-in `llm_veto_enabled` flag may be offered per strategy. If set:

- Every backtest for that strategy is re-labeled **"does not reflect LLM review — live behavior
  will differ from this result"** in the UI, permanently, not as a dismissible warning.
- The suppressed-trade counterfactual is logged so the user can see what the veto cost or saved.
- It is off by default and never on for a strategy in a promotion gate.

The model can never *create* an order. There is no code path from model output to order placement.

## Prompt assembly

Ordering is dictated by prompt caching: caching is a prefix match, and the render order is
`tools` → `system` → `messages`. Stable content must physically precede volatile content.

**Stable prefix (cached, `cache_control: {"type": "ephemeral"}` on the last system block):**

1. Role and boundary: reason only from supplied figures; cite the figure id behind every claim;
   you are producing market information, not investment advice.
2. The feature and predicate registries from [01](01-strategy-spec.md), generated from the same
   source as the validator.
3. The response schema description.
4. Definitions of every metric name that appears in the data block.

Roughly 3,000 tokens and byte-identical across every request — well above Opus 5's 512-token
minimum cacheable prefix.

**Volatile suffix (user turn, never cached):** the data block, then the question.

Every number in the data block carries an id and an as-of timestamp:

```json
{
  "as_of": "2026-07-25T14:00:00Z",
  "symbol": "BTC/USD", "timeframe": "1h",
  "figures": {
    "f1": { "name": "last_price",  "value": 61432.5, "as_of": "2026-07-25T14:00:03Z" },
    "f2": { "name": "rsi_14",      "value": 28.4,    "as_of": "2026-07-25T14:00:00Z" },
    "f3": { "name": "bb_20_lower", "value": 60890.1, "as_of": "2026-07-25T14:00:00Z" },
    "f4": { "name": "atr_14",      "value": 812.3,   "as_of": "2026-07-25T14:00:00Z" }
  },
  "recent_bars_summary": "...",
  "news_digest": [
    { "id": "n1", "headline_count": 4, "sentiment": "negative",
      "summary": "...", "oldest": "2026-07-25T09:12:00Z" }
  ]
}
```

### Silent cache invalidators to avoid

The plan's data layer makes all three of these easy to hit:

- **No timestamp in the system prompt.** `as_of` goes in the user turn. A clock in the prefix means
  a 0% cache hit rate, silently.
- **Canonical JSON serialization** — sorted keys. An unsorted `json.dumps` of a dict produces a
  different prefix per request on some Python versions and reorderings.
- **Deterministic registry order.** Build the feature registry from a sorted list, not a set.

Verify with `usage.cache_read_input_tokens`. If it's zero across repeated requests, one of the
above is happening — there is no error, just a bill.

## Hallucinated-number detection

The strongest integrity check in the AI layer, and it's mechanical:

1. Require every `Observation` to carry `evidence_ids`.
2. After parsing, assert every cited id exists in the figures you supplied.
3. Extract numeric literals from `statement` text and check each against the supplied figure
   values within a tolerance.

An analysis citing `f7` when you supplied `f1`–`f4`, or quoting an RSI of 31 when you supplied
28.4, is **rejected, not displayed.** This catches the failure mode that matters most here — the
model inventing a plausible number — programmatically rather than by hoping.

## Failure handling

Fail closed. "Analysis unavailable — try again" is an acceptable product state; unvalidated model
output rendered as analysis is not.

1. Validation fails → one repair attempt, feeding back the specific validation error.
2. Second failure → return unavailable, log the raw response for review, increment a metric.
3. `stop_reason == "refusal"` → surface as unavailable, do not retry the same prompt.
4. Rate limit / 5xx → the SDK retries with backoff by default; beyond that, unavailable.

Opt into server-side fallbacks on the interactive analysis path so a refusal is re-served rather
than lost — `fallbacks="default"` with the `server-side-fallback-2026-07-01` beta header. Note it
is **rejected on the Batch API**, so the sentiment pipeline handles refusals by skipping the item.

## Sentiment tagging via the Batch API

Tag headlines in bulk, cheaply, on `claude-haiku-4-5`. 50% discount, up to 100,000 requests per
batch, most complete within an hour.

- Batch 50 headlines per request; the classification prompt is trivial, per-request overhead is not.
- **Key results by `custom_id`.** Results come back in arbitrary order — indexing by position is a
  correctness bug that will silently mis-tag headlines.
- Poll `processing_status` until `"ended"`, then stream results. Handle `errored` / `expired` per
  item rather than failing the batch.
- Share the classification instructions across every request in the batch via a cached prefix.

Order-of-magnitude cost, 5,000 headlines/day at 50 per request:

```
100 requests × ~1,900 input tokens  = 190K input  → 0.19 MTok × $0.50 = $0.10
100 requests × ~1,250 output tokens = 125K output → 0.125 MTok × $2.50 = $0.31
                                                            ≈ $0.41/day, ~$12/month
```

Sentiment is not the cost driver. The analysis panel is.

## Cost control on the analysis path

A single Opus 5 analysis call, effort `high`, with thinking tokens billing as output, is roughly
5–8¢. Naively, that is 5–8¢ per user per dashboard refresh, and it will be the largest variable
cost in the product.

**The fix that matters most: a shared analysis cache keyed by bar, not by user.**

```
cache_key = (exchange, symbol, timeframe, bar_close_timestamp, indicator_snapshot_hash)
```

Every user asking about BTC/USD 1h during the same bar gets the same analysis from one model call.
On a 1h timeframe that is at most 24 calls per symbol per day regardless of user count. This is
the difference between a viable unit economic model and one that gets worse as you grow.

Layered on top:

- Per-tier monthly token budgets, enforced server-side before the call, not after.
- `max_tokens` sized to the schema — `MarketAnalysis` does not need 16K, but must leave room for
  thinking.
- An effort sweep per route on a saved eval set. Do not guess; measure.
- Batch the news digest step; only the analysis itself is latency-sensitive.

**Architectural fork — BYOK breaks the shared cache.** If users supply their own model keys, each
call bills to a different account and the cross-user cache is impossible: cost per analysis goes
back to per-user, and prompt caching only helps within one user's own requests. BYOK also loses you
control of the model version and effort settings that your evals were built on. See
[08](08-open-questions.md#byok-vs-platform-keys) — this decision changes the cost model, the tier
design, and the caching layer, so make it before building the AI service.
