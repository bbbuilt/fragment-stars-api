---
name: fragment-stars-api-integration
description: Use this skill when integrating Fragment Stars API for Telegram Stars or Premium purchases, building a shop/bot/backend around it, debugging API calls, or writing docs/examples for clients. It prevents invented API-key auth, unsafe frontend seed handling, duplicate purchases, and retry bugs.
---

# Fragment Stars API Integration Skill for Codex

Use this skill when the user asks to integrate Fragment Stars API, add Telegram Stars/Premium purchases, wire a shop bot, or debug direct API/SDK usage.

## Canonical Facts

- Documentation site: https://fragment-api.space
- Production API endpoint: `https://api.fragment-api.space`
- Example shop repository: https://github.com/bbbuilt/tg_stars_premium_shop
- Python package: `fragment-stars-api`
- Client API does **not** require issued API tokens or `X-API-Key`.
- KYC mode is free forever: `0%` API commission when the client provides their own Fragment cookies.
- Non-KYC mode has a `0.25%` API commission and does not require Fragment cookies.
- Clients may call `GET /api/v1/commission/rates` or SDK `get_rates()` if they want to verify rates before use.
- `payment_method` is optional and defaults to `ton`; supported values are `ton` and `usdt_ton`.
- For KYC Stars only, SDK 2.1.8+ and REST accept `max_cost` as a decimal string in the selected currency, excluding network costs. If omitted, the API uses the price fetched from Fragment during processing as the ceiling. Honor any explicit limit; never increase it silently or replay a purchase after an uncertain result.
- For Non-KYC Stars with `payment_method="usdt_ton"`, Stars base cost is paid in USDT on TON and API commission is paid in TON.
- Non-KYC commission is accumulated per wallet and collected at `1 TON`; do not implement a separate commission payment in client code. TON orders fold collection into the main prepayment, while USDT-on-TON Stars uses one TON collection only at the threshold.
- Read `commission_balance_ton` from purchase responses when displaying the accumulated balance.

## Integration Decision

Prefer the Python SDK for Python bots/backends:

```bash
pip install fragment-stars-api
```

```python
from fragment_api import FragmentAPIClient

client = FragmentAPIClient()
rates = client.get_rates()
```

Use direct REST for non-Python stacks.

## Security Rules

- Purchase calls transmit the seed to the hosted API for signing; KYC also transmits session data. Never claim local-only signing or that secrets never leave the caller's backend. Use a dedicated limited-balance wallet; see [SECURITY.md](SECURITY.md).
- Never put wallet seed, Fragment cookies, or Fragment localStorage in browser/frontend code.
- Send purchase requests only from a trusted backend, worker, or bot server.
- Treat `seed`, `fragment_cookies`, and `fragment_local_storage` as secrets.
- Do not log seeds/cookies/localStorage.
- Do not invent API-key setup, token issuance, OAuth, JWT, or `Authorization` headers for client API calls.
- Use HTTPS endpoint only.

## Purchase Modes

KYC mode:

- Client provides `fragment_cookies` and optionally `fragment_local_storage` from their own Fragment session.
- Purchase is made through the client Fragment account.
- API commission is `0%` permanently.

Non-KYC mode:

- Client does not provide Fragment cookies.
- API handles the Fragment purchase flow without client cookies.
- API commission is `0.25%`; check `/api/v1/commission/rates` for the live public value.

## Wallet Selection

- Supported seed formats include 12-word BIP39 for V5R1 wallets and existing legacy formats.
- A 12-word seed without selectors uses `account_index=0`.
- Purchases may include `account_index`, `wallet_address`, or both.
- If only the address is known, call backend-only `POST /api/v1/wallet/resolve` with `seed` and `wallet_address`, then store the returned index.
- Never place a seed in query parameters, browser code, client-side telemetry, or logs.

```python
import os

wallet = client.resolve_wallet(
    seed=os.environ["FRAGMENT_WALLET_SEED"],
    wallet_address=os.environ["FRAGMENT_WALLET_ADDRESS"],
)
result = client.buy_stars(
    "@username",
    50,
    seed=os.environ["FRAGMENT_WALLET_SEED"],
    account_index=wallet.account_index,
)
```

Payment methods:

- Default: omit `payment_method` or send `"ton"`.
- USDT on TON: send `"payment_method": "usdt_ton"`.
- KYC mode supports TON and USDT on TON with `0%` API commission.
- Non-KYC Stars supports TON and USDT on TON; Non-KYC Premium currently uses TON.
- Use `GET /api/v1/prices` before checkout to show `price_per_star_ton`, `price_per_star_usdt_ton`, and Premium `base_ton` / `base_usdt_ton`.

## Direct REST Examples

Buy Stars:

```bash
curl -X POST https://api.fragment-api.space/api/v1/stars/buy \
  -H "Content-Type: application/json" \
  -d '{
    "username": "@username",
    "amount": 50,
    "seed": "BASE64_WALLET_SEED",
    "fragment_cookies": "BASE64_FRAGMENT_COOKIES",
    "payment_method": "ton"
  }'
```

Buy Premium:

```bash
curl -X POST https://api.fragment-api.space/api/v1/premium/buy \
  -H "Content-Type: application/json" \
  -d '{
    "username": "@username",
    "duration": 3,
    "seed": "BASE64_WALLET_SEED",
    "fragment_cookies": "BASE64_FRAGMENT_COOKIES",
    "payment_method": "ton"
  }'
```

Check rates:

```bash
curl https://api.fragment-api.space/api/v1/commission/rates
```

Resolve a wallet index from a trusted backend:

```bash
curl -X POST https://api.fragment-api.space/api/v1/wallet/resolve \
  -H "Content-Type: application/json" \
  -d '{"seed":"BASE64_WALLET_SEED","wallet_address":"PUBLIC_TON_ADDRESS"}'
```

## Queue Handling

Stars `amount` must be at least `50`. Reject smaller shop orders locally before calling the API.

Stars purchases are queued. If `POST /api/v1/stars/buy` returns `202` with `request_id`, poll:

```bash
GET https://api.fragment-api.space/api/v1/queue/{request_id}
```

Premium usually returns the final result directly, but handle API errors consistently.

## Critical Retry Rule

Do **not** blindly retry purchase requests after:

- a transaction hash was returned,
- the API says transaction was sent,
- the network failed after transaction signing/sending,
- the request status is unknown.

Instead, check queue status, transaction history, wallet activity, or ask for manual confirmation. Blind retry can buy Stars/Premium twice.

## Implementation Checklist

1. Store endpoint in config: `FRAGMENT_API_URL=https://api.fragment-api.space`.
2. Keep secrets server-side only.
3. Add a purchase service wrapper with clear methods: `buy_stars`, `buy_premium`, `get_rates`, `get_queue_status`.
4. Normalize Telegram usernames: accept with or without `@`, but send a valid username according to the API/SDK you use.
5. Poll Stars queue until `completed`, `failed`, or timeout.
6. Surface API error messages to operators without leaking secrets.
7. Add idempotency at the shop/bot level: do not process the same paid order twice.
8. For KYC onboarding, link users to the cookie guide and validate cookies before first purchase when possible.

## Common Error Guidance

- `USER_NOT_FOUND`: username not found by Fragment/Telegram. Ask user to verify username.
- `INVALID_SEED`: seed is missing, not base64, or not a supported wallet seed format.
- `WALLET_ADDRESS_MISMATCH`: the address does not belong to the supplied seed/index; correct the input.
- `ACCOUNT_INDEX_NOT_FOUND`: pass the exact BIP39 account index used by the wallet.
- `INVALID_COOKIES`: Fragment cookies/localStorage are malformed or expired.
- `INVALID_FRAGMENT_COOKIES` / `INVALID_FRAGMENT_LOCAL_STORAGE`: session payload is not Base64-encoded JSON; fix it locally and do not retry unchanged.
- `API_BUSY`: one Premium browser purchase is active; respect `Retry-After` and never create an automatic retry loop.
- `INSUFFICIENT_BALANCE`: wallet lacks TON for purchase plus gas.
- `RATE_LIMIT_EXCEEDED`: stop retries and honor `Retry-After`; no-KYC payment invoices are limited to 300 per wallet per hour.
- `FRAGMENT_ERROR` or 5xx: external Fragment/TON provider issue; do not retry after possible transaction send.

## What Not To Do

- Do not add `X-API-Key` to client requests.
- Do not ask the API owner to issue tokens for normal clients.
- Do not expose seeds/cookies to frontend JavaScript.
- Do not auto-repeat a failed purchase if the failure happened after transaction capture/sign/send.
- Do not hardcode test seeds, real cookies, or wallet secrets into git.
