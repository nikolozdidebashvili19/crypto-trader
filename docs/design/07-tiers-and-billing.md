# 07 — Tiers & Billing

Stripe is provisioned. This is the easy part mechanically; the decisions worth writing down are
where the tier boundaries fall and what happens when a subscription lapses while a bot holds a
position.

## Tiers

| | Free | Pro | Premium |
|---|---|---|---|
| Helper analysis | 3 / day | 100 / day | 500 / day |
| Symbols | 3 fixed | Full universe | Full universe |
| Live indicators | Delayed | Real time | Real time |
| Backtests | 5 / day, 2y history | Unlimited*, full history | Unlimited*, full history |
| Walk-forward + regime breakdown | — | Yes | Yes |
| AI strategy generation | 2 / day | 30 / day | 100 / day |
| Paper strategies | 1 | 5 | 20 |
| Exchange connect | — | Read-only | Trade-enabled |
| Live execution (own funds) | — | — | Yes |
| Data export | — | CSV | CSV + API |

\* Rate-limited rather than quota'd, since a backtest is compute you own rather than tokens you buy.
The real ceiling is the analysis quota, because that is what costs money per call
([03](03-ai-contract.md#cost-control-on-the-analysis-path)).

**Live execution is gated by more than tier.** Premium is necessary but not sufficient: the strategy
must have reached `paper_passed`, the account must have 2FA, risk caps must be explicitly set, and
the risk disclosure must be acknowledged — see
[05](05-execution-and-risk.md#state-machine). And until the licensing gate in the parent plan's
compliance checklist is cleared, live execution is enabled for your own account only. The tier
exists so the plumbing is built and tested; the switch stays off.

## Entitlements

Resolve server-side from `subscriptions`, expose one dependency, never gate in the frontend only:

```python
async def require_entitlement(feature: Feature, user: User = Depends(current_user)) -> None: ...
```

The frontend hiding a button is a UX affordance. The check that matters is on the route.

- Entitlements are cached in-process with a short TTL, since a webhook may lag the user's action.
- **Cache misses fail toward "no new risk," not "no risk management."** If entitlement state is
  unknown, block opening a new position; never block a stop-loss, a cancel, or a reconciliation.
  Refusing to *manage* an existing position because billing state is ambiguous is how a billing bug
  becomes a trading loss.
- Never make trade availability depend on a webhook having arrived.

## Stripe objects

- **Products**: Pro, Premium. **Prices**: monthly and annual per product.
- **Checkout Session** for signup; **Customer Portal** for plan changes, payment method, and
  cancellation. Don't rebuild either UI.
- 14-day trial on Pro. No trial on Premium — a trial on the tier that can move real money is a bad
  idea for reasons that have nothing to do with revenue.
- One Stripe Customer per user, `user_id` in customer metadata, `stripe_customer_id` on the user.

## Webhooks

Subscribe to: `checkout.session.completed`, `customer.subscription.created`,
`customer.subscription.updated`, `customer.subscription.deleted`, `invoice.paid`,
`invoice.payment_failed`.

Handler requirements:

1. **Verify the signature** with the webhook secret before parsing. An unverified webhook endpoint
   lets anyone upgrade themselves.
2. **Idempotency**: insert `stripe_event_id` into `stripe_events` with a unique index first. A
   duplicate key means already processed — return 200 and stop. Stripe redelivers, and it will
   redeliver during exactly the incident where double-processing hurts.
3. **Ignore stale events**: compare the event's timestamp against the subscription state you hold
   and drop out-of-order deliveries. Webhooks do not arrive in order.
4. Return 2xx fast; do the work in a background task. A slow handler causes retries, which causes
   duplicates, which is why point 2 exists.
5. `subscriptions` is a **mirror**, not the source of truth. On any ambiguity, refetch from Stripe.

## Lapse and dunning

The decision that matters most in this document.

On `invoice.payment_failed`:

1. Enter a 3-day grace period with entitlements intact. Email the user; surface a banner.
2. During grace: everything continues normally.
3. On grace expiry or `customer.subscription.deleted`:
   - Live and paper runs stop **opening new positions**.
   - **Existing positions are left in place, with their stop-losses and take-profits still
     managed.** The run enters a `closing_only` state.
   - The user is notified explicitly that positions remain open and that they should either restore
     billing or close them manually.

**Never auto-liquidate for a billing event.** Force-closing a position because a card expired
converts an administrative problem into a realized loss, at a price the user did not choose, with
your name on it. It is also the kind of thing that reads very badly in a complaint. The
risk-management path keeps running because it protects the user; only the risk-*taking* path stops.

Downgrade Premium → Pro follows the same rule: live runs go `closing_only`, they do not liquidate.

## Marketing and copy review

The compliance checklist in the parent plan governs this, and it binds the pricing page too:

- No "guaranteed," "winning," "profitable," "risk-free," or implied return figures.
- No backtest equity curve in marketing without the trial count, the cost assumption, and the
  buy-and-hold benchmark alongside it ([02](02-backtest-integrity.md)).
- Tier names describe features, not outcomes. "Premium" is fine; "Profit" is not.
- Testimonials mentioning returns need substantiation you probably can't provide. Skip them.
