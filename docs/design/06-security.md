# 06 — Security

The parent plan's security posture is sound. This resolves the parameters, fixes one omission
(CSRF), and resolves one contradiction (whether exchange keys are stored).

## Password hashing

`argon2id` via `argon2-cffi`. Starting parameters:

```
memory_cost = 65536      # 64 MiB
time_cost   = 3
parallelism = 4
hash_len    = 32
salt_len    = 16
```

Tune on your actual hardware to land in **100–250 ms** per hash. Faster means weak against
offline cracking; slower makes login a denial-of-service vector against yourself. Store the full
encoded hash (it carries its own parameters) and re-hash on next successful login when you raise
the cost — `PasswordHasher.check_needs_rehash` does that check for you.

Minimum length 12, no composition rules, and check against a breached-password list. Composition
rules produce `Password1!` and nothing else.

## Sessions and CSRF

**Opaque server-side sessions, not JWTs.** A JWT cannot be revoked without a blocklist, at which
point you have server-side sessions with extra steps. For an application that can place trades,
instant revocation — on password change, on suspicious activity, on the user clicking "sign out
everywhere" — is worth more than statelessness.

- 256 bits of CSPRNG randomness as the token.
- Store only `sha256(token)` in `sessions`. A database leak then does not yield live sessions.
- Cookie: `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`, host-only (no `Domain` attribute).
- Sliding idle expiry 7 days, absolute maximum 30 days, then re-auth.
- TTL index on `expires_at` for cleanup.

**CSRF protection — the plan omits this, and cookie-based auth requires it.** Three layers:

1. `SameSite=Lax`, which blocks the basic cross-site POST.
2. **Origin/Referer check on every state-changing request.** Reject when `Origin` is absent or not
   in your allowlist. This is the cheapest effective control and it belongs in middleware.
3. **Double-submit token** for state-changing requests: a random value in a readable cookie, echoed
   in an `X-CSRF-Token` header, compared server-side.

`SameSite=Lax` alone is not sufficient — it does not cover every browser or every request shape,
and "place a trade" is not an endpoint to be relaxed about.

## Two-factor authentication

- TOTP (RFC 6238), 30-second step, ±1 window tolerance, secret encrypted at rest.
- **Mandatory** for any account with live trading enabled. Not optional, not a nag — a gate on the
  `paper_passed → live_eligible` edge in [05](05-execution-and-risk.md#state-machine).
- Single-use recovery codes, hashed like passwords, shown once.
- Rate-limit verification attempts and reject a code already consumed in this step.

### Step-up authentication

Re-prompt for TOTP (and password for the first two) regardless of session age before:

- Enabling live trading on a strategy
- Adding or replacing exchange API keys
- Raising any risk cap
- Changing email or password
- Disabling 2FA

A stolen session cookie should not be enough to point someone's bot at bigger positions.

## Exchange key custody

**The contradiction in the plan:** it offers "don't persist keys at all — accept for the session,
use, forget" as the safest option, and separately specifies a 24/7 bot. Those are incompatible. A
bot that trades while the user is asleep must have access to a credential the user is not present
to supply.

**Resolution — custody depends on mode:**

| User mode | Custody |
|---|---|
| Helper only (no bot) | **Session-scoped.** Key held in the request/session context, used, discarded. Never written to disk or database. Genuinely nothing to leak. |
| Paper trading | **No exchange key needed at all** for simulated fills — read-only market data suffices. Optionally a read-only key for portfolio display. |
| Live bot | **Must be persisted.** KMS envelope encryption per [04](04-data-model.md#field-level-encryption). |

Make this visible in the UI: enabling a live bot is the moment the user consents to their key
being stored, and it should say so plainly rather than being a consequence they discover.

### Reducing blast radius on stored keys

Storage is unavoidable for bot users, so shrink what a leaked key can do:

1. **Trade permission only, withdrawals disabled.** Verify programmatically at connect time by
   inspecting the key's permissions, store the verification result and timestamp, and re-verify
   periodically. Do not take the user's word for it — the whole safety argument rests on this.
2. **IP-allowlist the key to your worker's egress addresses.** Both Coinbase and Kraken support
   restricting an API key by IP; verify the current mechanism for your venue. This is the single
   highest-leverage control here: a key that only functions from your egress IPs is close to
   worthless to an attacker who exfiltrates the ciphertext and the wrapping key.
   It also means your worker needs **stable egress IPs**, which constrains hosting — see
   [08](08-open-questions.md#hosting-for-the-247-worker).
3. Decrypt in worker memory only, for the duration of the call. Never into a log, a template, an
   exception payload, or an error-reporting service.
4. Per-key `last_used_at`, and a user-facing revoke that takes effect immediately (halt the run,
   drop the credential).

## Private keys and seed phrases: never

Not collected, not stored, not transmitted, not logged, not accepted in a support ticket. The plan
is right that asking for them is phishing architecture.

Enforce it mechanically so it cannot happen by accident through a text field someone added later:

- **A validator on every free-text input, client and server, that rejects submissions containing
  12+ tokens from the BIP-39 wordlist**, or anything matching a private-key or xprv/extended-key
  pattern.
- On rejection: discard without logging the value, and show the user an explanation of why no
  legitimate service asks for this. Do not log the rejected content — that would put the phrase in
  your logs, which is the outcome you were preventing.
- Same validator on support-form and chat inputs, which is where it will actually get pasted.

## On-chain / WalletConnect

Non-custodial by construction: the user signs in their own wallet, your app never sees a key. Two
things to be honest about in the UI rather than discover later:

- Gas makes small position sizes uneconomic; show the estimated cost before signing.
- True hands-off automation is not possible without delegated signing authority, which is a
  different (and much heavier) trust and legal model. Realistically this path is "AI suggests →
  user taps to sign," and it should be labeled that way.

## Your own secrets

Stripe keys, Atlas credentials, KMS access, model keys: a secrets manager, injected at runtime.
Never committed, never in a `.env` that git tracks, never baked into an image layer.

- Add a pre-commit secret scanner and enable push protection on the remote.
- Distinct credentials per environment. A dev key that works in prod is a prod key.
- Document a rotation procedure and run it once before launch, so the first rotation isn't during
  an incident.

## Rate limiting

| Surface | Limit |
|---|---|
| Login | 5 attempts / 15 min per account **and** per IP; exponential backoff; notify the account owner on lockout |
| Registration | Per-IP cap; email verification required before any feature |
| Password reset | Per-account cap; single-use, short-lived, constant-time token compare |
| TOTP verify | 5 attempts / 5 min |
| AI endpoints | Per-account, per-tier — these cost real money per call ([03](03-ai-contract.md)) |
| Trading endpoints | Per-account, plus the per-key exchange budget in [05](05-execution-and-risk.md#rate-limits) |

## Audit log

Append-only. Every credential change, risk-cap change, strategy state transition, order intent,
order result, halt, and admin action.

```
{ ts, actor_id, actor_type, action, target_type, target_id,
  before, after, request_id, ip, user_agent, result }
```

- **Never contains secrets** — record that a key was rotated, never any part of the key.
- Written by a database user with insert-only rights on this collection
  ([04](04-data-model.md#atlas-configuration)), so a compromised API process cannot edit history.
- Retention set deliberately, and consistent with what your privacy policy says you keep.

## Data protection

GDPR/CCPA obligations follow from the personal data you hold, not from where you are incorporated.
Before launch: a documented data inventory, a stated retention period per collection, a working
export, and a working deletion path.

Deletion needs a real answer for two conflicts you will hit: audit records you may be required to
retain, and trade history tied to financial recordkeeping. Decide it with counsel as part of the
parent plan's compliance work, then implement what you decided — don't let "delete my account"
silently mean "set a flag."
