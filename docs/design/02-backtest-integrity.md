# 02 — Backtest Integrity

The parent plan's integrity rule — show the losses, guard against overfitting, never stamp
"winning" on a curve — is right, and it is won or lost in the details below. A backtester that
gets any one of these wrong produces beautiful equity curves that lose real money.

## 1. No lookahead

The single most common way a backtest lies.

- Signals for bar `t` use **only** data up to and including bar `t`'s close.
- Fills occur at bar `t+1`'s **open**, never at bar `t`'s close. If you signal on the close and
  fill at that same close, you are trading on a price you could not have acted on.
- Indicator warmup rows are dropped, not backfilled or zero-filled.
- The currently-forming bar is never visible to the engine. Store it separately from closed bars
  (see [04](04-data-model.md#candle-storage)) so this is structurally impossible, not a rule
  someone has to remember.

**Test it, don't assert it.** A property test: for random `t`, run the engine on data truncated at
`t` and on the full series; the signal at `t` must be identical. This catches lookahead introduced
by a future indicator change, which a code review will not.

## 2. Cost model, deliberately pessimistic

Configuration, never hardcoded — exchange fee schedules change, and yours is volume-tiered.

| Component | Model |
|---|---|
| Fee | Taker fee at your **lowest** volume tier, both sides. Read from config per exchange/symbol. |
| Spread | Half the spread at fill time. Use the recorded order-book snapshot where available; otherwise a per-symbol constant calibrated from live captures. |
| Slippage | A function of order size vs. available depth. Start with a linear model on order size as a fraction of the bar's volume; refine once you have live fills to calibrate against. |
| Funding / borrow | Only if you trade perps or margin. If so it is not optional — funding dominates PnL on carry-heavy strategies. |

**Report every result at 1× and 2× costs.** A strategy whose edge evaporates when costs double
never had an edge; it had a fee assumption. This single column kills more bad strategies than any
statistical test.

Fee schedules are a live number, not a constant to memorize — pull the current taker tier from the
exchange's fee endpoint at config-build time and record which schedule a backtest used.

## 3. Out-of-sample discipline

Split by time. Never shuffle: crypto returns are autocorrelated and volatility-clustered, so a
random split leaks tomorrow into today.

**Walk-forward, with a purge gap:**

```
|<-- train 12mo -->|gap|<-- test 3mo -->|
        |<-- train 12mo -->|gap|<-- test 3mo -->|
                |<-- train 12mo -->|gap|<-- test 3mo -->|
```

- Roll forward in 3-month steps.
- The **gap** is at least as long as the longest indicator lookback in the spec. Without it, a
  200-period EMA at the start of the test fold was computed partly from training data — a subtle
  leak that inflates every fold.
- **The headline number is the aggregate over test folds only.** In-sample results are shown
  separately, visually de-emphasized, and labeled as in-sample. They are diagnostic, not a result.

## 4. The search problem

This is the gap in the parent plan, and it matters most precisely because the AI-generation loop
works well.

"The AI generates a strategy → backtester scores it → AI iterates and refines" is a search over
strategy space. Search 200 variants against the same history and the best one looks excellent
whether or not any edge exists — that is what searching does. Reporting the winner without
reporting the search is the dishonest-backtest failure mode, arrived at honestly.

**Requirements:**

- **Count trials.** Every backtest run against a given `(user, goal, symbol, window)` increments a
  trial counter. The count is stored on the backtest record and **displayed next to the result.**
- **Never show "best of N" without N.** A leaderboard sorted by return with no trial count is
  a lie of omission.
- **Report the median fold, not just the mean.** A strategy carried by one spectacular fold is
  fragile in a way the mean hides.
- **Apply a multiple-testing haircut.** Deflated Sharpe Ratio (Bailey & López de Prado) adjusts the
  observed Sharpe for the number of trials, non-normal returns, and sample length. If you don't
  want to implement DSR in v1, the minimum viable version is: display the trial count, display the
  median fold, and state plainly that N variants were tried.
- **Reserve a holdout.** The most recent slice of history (say the last 3 months) is never touched
  by the generation loop. It is scored exactly once, when a strategy is proposed for promotion. If
  the loop can see it, it is not a holdout.

## 5. Metrics

Report all of these. Selective reporting is the whole problem.

**Return:** total return, CAGR, best/worst month, longest flat period.
**Risk:** max drawdown and its duration, Ulcer index, downside deviation, worst single trade.
**Risk-adjusted:** Sharpe, Sortino, Calmar. Deflated Sharpe where trials > 1.
**Trade stats:** count, win rate, profit factor, average win/loss, average holding period,
maximum consecutive losses, exposure %, turnover.
**Concentration:** share of total PnL from the single best trade. A strategy where one trade is
40% of profit is a lottery ticket with a backtest attached.

**And a benchmark, always: buy-and-hold the same asset over the same window, net of one entry
fee.** Most crypto strategies underperform holding. Showing it side by side is the most honest
thing the product does, and it is the number a user actually needs to decide whether to bother.

## 6. Regime breakdown

Directly satisfies the plan's "the market conditions where it underperforms." Bucket every bar,
then report per-bucket performance:

- **Trend:** sign and magnitude of the 200-period slope → up / down / sideways.
- **Volatility:** realized-vol quantile over a trailing window → low / normal / high.

A 3×3 grid of return, max drawdown, and trade count. Strategies that only work in one cell are
common, and that is exactly what a user should see before risking money.

## 7. Promotion gates

A strategy may not advance from `backtested` to `paper_pending` (see
[05](05-execution-and-risk.md#state-machine)) unless **all** hold. These are code, not guidelines:

- ≥ 100 total trades, and ≥ 20 per test fold. Fewer and the statistics mean nothing.
- Positive median test-fold return **net of 2× costs**.
- Max drawdown within the tier's configured ceiling.
- No single trade > 25% of total PnL.
- Beats buy-and-hold on the same window, net of costs. (Not strictly required for a market-neutral
  strategy — but then it must beat cash after costs, and be labeled as such.)
- Passes a **shuffled-returns null test**: re-run the strategy against block-bootstrapped return
  series that preserve volatility clustering. If it performs comparably on shuffled data, it is
  fitting noise.
- Scored on the untouched holdout, once, with the result recorded.

A strategy failing a gate is not hidden — show the user which gate it failed and by how much.
That is more useful than a pass/fail badge and it teaches them what matters.

## 8. Reproducibility

Every `backtests` record stores enough to reproduce itself exactly:

`spec_hash`, `data_window` (exchange, symbol, timeframe, start, end), `data_snapshot_id`,
`cost_model_hash`, `engine_version`, `trial_index`, `trial_count`, `created_at`.

Without `data_snapshot_id` you cannot reproduce anything, because the exchange revises history:
gaps get backfilled, bad prints get corrected. A backtest that can't be reproduced is an anecdote.

## 9. Language for the UI

Copy is part of integrity, and the parent plan's compliance checklist rules on it directly.

- Never "winning", "guaranteed", "profitable", "proven".
- "Past backtest performance does not predict future results" adjacent to every equity curve, not
  buried in a footer.
- Trial count adjacent to every reported result.
- In-sample and out-of-sample visually distinct and always labeled.
- Costs are shown as an assumption with its value, not hidden in the math.
