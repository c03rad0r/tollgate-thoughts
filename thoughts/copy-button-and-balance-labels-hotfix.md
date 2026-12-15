---
title: "Why the Copy button said Failed — and the Lightning errors behind it"
description: "A v0.6.0 captive portal made Lightning invoice copying fail on every device, left raw keys on the balance page, kept failing mints in the offer, and hid invoice errors behind a generic message. What caused each bug, how the fixes work, and how to verify them on a GL-MT3000."
status: "lab-validated / manual verification pending"
date: 2026-12-15
---

# Why the TollGate Copy button said Failed! — and how we fixed it

A user testing TollGate v0.6.0 on a GL-MT3000 sent us feedback that looked like two separate cosmetic problems:

- the Lightning invoice **Copy** button showed `Failed!` on every laptop and phone they tried;
- the balance page displayed what looked like variable names: `balance_active_label`, `balance_active_message`, `balance_remaining`, and so on.

Both were real bugs, and both affected every v0.6.0 portal we checked. Here is what went wrong, how the fix works, and how you can verify it yourself on an MT3000.

## Two bugs behind one bug report

### 1. The clipboard API is missing on plain-HTTP captive portals

The Lightning invoice screen called the browser API directly:

```js
await navigator.clipboard.writeText(invoice)
```

That works on HTTPS sites and on `localhost`, but browsers only expose `navigator.clipboard` in a **secure context**. A captive portal is normally served over plain HTTP on a private LAN address, such as `http://192.168.99.1:2051` or `http://192.168.50.1`. On that origin `navigator.clipboard` is `undefined`.

The call threw:

```text
TypeError: Cannot read properties of undefined (reading 'writeText')
```

The portal's `catch` block turned any copy error into the localised label `clipboard_error`, which in English is `Failed!`. Because the portal is served over HTTP on every normal deployment, the button failed everywhere — desktop and mobile alike.

### 2. The balance page shipped without its new translation keys

The balance page was added just before v0.6.0, and its template used twelve new translation keys. Those keys were never added to the English locale file (`public/locales/en.json`) at the portal revision v0.6.0 pinned.

When i18next cannot find a key, it renders the key itself. That is why the UI showed `balance_active_label` and `balance_metric` instead of readable text. It also meant the metric value rendered `balance_data` rather than `Data`.

The wording behind one existing key was misleading too. The active-session green box was using the message "This token is valid and has not been redeemed yet." The balance page only shows that box for an **active session**, so the sentence was simply wrong. The user's suggestion — calling it "Remaining active balance" — was a better fit.

## How we reproduced it

We reproduced both issues on the lab MT3000 running `tollgate-wrt-0.6.0-r1`:

- The installed portal bundle was `index-YkGiQMp2.js`, the same bundle hash visible in the user's browser console screenshot.
- We loaded the router's real portal HTML, JS and locale files over a non-loopback HTTP origin (not `localhost`, which would have hidden the clipboard bug), using an SSH tunnel to the router's portal port.
- Because the lab router's backend was in its "no reachable mints" degraded state, we mocked only the `:2121` API responses to reach the invoice and balance screens in Playwright.
- The real portal immediately reproduced the report:
  - `window.isSecureContext === false` and `typeof navigator.clipboard === "undefined"`;
  - clicking **Copy** changed the label from `Copy` to `Failed!` and logged the exact `writeText` TypeError;
  - `/balance.html` showed `balance_active_label`, `balance_active_message`, `balance_remaining`, `balance_metric`, `balance_data`, `refresh_balance`, `return_to_portal`, and the rest as raw keys.

## The fix

The fix is deliberately small and stays on the v0.6.0 inputs instead of pulling in unrelated portal changes.

### Clipboard copy that works on HTTP

The portal's clipboard helper now:

1. uses `navigator.clipboard.writeText()` only when the browser exposes it in a secure context;
2. otherwise falls back to the classic selection-copy technique that works on plain HTTP:
   - create an off-screen readonly `<textarea>`,
   - put the invoice in it,
   - select it (with an iOS-compatible selection range),
   - call `document.execCommand("copy")` synchronously inside the click gesture,
   - remove the textarea and restore focus/selection;
3. shows `Copied!` only when one of those paths succeeds, and `Failed!` only when both fail;
4. handles the success/error CSS classes and rapid double-clicks properly.

The important detail is that the fallback runs **synchronously in the click handler**. If the browser loses the user activation before `execCommand("copy")` runs, the copy is refused. On a plain-HTTP portal we never await the missing modern API first.

The paste button's capability check was also tightened to require a secure context, so it continues to hide itself where clipboard reading is not available.

### Complete, clearer balance page labels

All twelve missing keys were added to `public/locales/en.json`:

- `balance_active_label`: **Remaining active balance**
- `balance_active_message`: **Your session is active.**
- `balance_no_session_message`: **No active session found for this device.**
- `balance_remaining`: **Remaining**
- `balance_used`: **Used**
- `balance_total`: **Total**
- `balance_metric`: **Metric**
- `balance_data`: **Data**
- `balance_time`: **Time**
- `balance_started_at`: **Started {{value}}**
- `refresh_balance`: **Refresh balance**
- `return_to_portal`: **Back to portal**

### Tests that would have caught both bugs

- Unit tests for the clipboard helper cover insecure HTTP (no `navigator.clipboard`), secure context success, and fallback after a rejected async write.
- A Playwright test serves the portal from a non-loopback HTTP origin, checks that `window.isSecureContext` is false and that the Copy button produces `Copied!` with the actual invoice value instead of `Failed!`.
- A locale coverage test scans the guest portal source for every literal translation key and fails if a key is missing from `en.json`. The previous locale test only checked that locale files agreed with each other, so missing keys in English passed silently.
- The module packaging pin was updated to the fixed portal commit and the portal bundle was rebuilt.

## The other errors in the same report: invoice creation and mint filtering

Two more failures appeared in the user's screenshots and were fixed in a separate follow-up branch so the copy/i18n hotfix stayed small:

- **`#LN003 failed to create lightning invoice` / `POST /ln-invoice 400`**: a mint can answer the health probe (`GET /v1/keysets`) successfully yet fail the actual invoice request (`POST /v1/mint/quote/bolt11`). In v0.6.0 the mint therefore stayed advertised. The user picked the "first" mint, it failed, and the backend collapsed every failure into the same generic `400 {"error":"failed to create lightning invoice"}`. The portal turned that into `#LN003`.
- **`429 Too Many Requests` with "holding as many unpaid invoices"**: this is the local quote table's backpressure working as designed. Each client may hold three active unpaid quotes, and quotes are evictable only after five minutes, so generating several invoices without paying can hit the cap. The protection is right; the message needed to say what was actually happening.

### What changed

- **Mint health now hears quote failures.** A failure from the mint's invoice endpoint is fed back into mint health:
  - a mint that returns 400 or otherwise fails invoice creation is marked unreachable and removed from the advertisement;
  - a mint that returns 429 to invoice creation stays reachable and registered (stored e-cash remains usable) but is removed from the customer-facing mint list until a quote succeeds again.
- **Structured invoice refusals.** The backend now returns distinct, sanitized codes instead of one generic 400:
  - `502` + `mint-invoice-failed` when the mint cannot create an invoice;
  - `429` + `mint-rate-limited` when the mint rate-limits quote creation;
  - `429` + `quote-table-full` with a clearer message: "Too many unpaid invoices are already waiting. Pay an existing invoice or retry in a few minutes."
  The full error detail still goes to the server log, never to the browser.
- **The portal maps those codes to actionable UI.** `mint-invoice-failed` becomes `#LN005 Mint could not create invoice`, `mint-rate-limited` becomes `#LN006 Mint is rate limiting requests`, and `quote-table-full` becomes `#LN007 Too many unpaid invoices`. Non-JSON error bodies no longer throw a parse error; they fall back safely to the generic message. The generic `#LN003` remains only for unclassified failures.

### Tests

- Go unit tests pin that a 400 quote failure marks the mint unreachable and removes it from the advertisement, a 429 quote failure demotes it while keeping it reachable, and a successful quote re-admits it.
- Go handler tests pin the structured status, code and `retry_after` values and verify no internal error detail leaks into the response.
- Portal unit tests pin the mapping from each backend code to its UI label/message and the non-JSON fallback.

## Lab A/B verification

Before handing the build over for manual testing, we ran browser checks on two lab TollGate routers served over plain HTTP: a GL-MT3000 (OpenWrt 25.12.6) and a D-Link COVR-X1860 (OpenWrt 25.12.5). For the invoice-error work the routers were pointed at four controlled Cashu mint stubs: one healthy, one failing invoice creation with 400, one rate-limiting with 429, and one recovery mint.

| Check | Before (v0.6.0) | After (fixes) |
| --- | --- | --- |
| Copy button over plain HTTP | `Failed!` + `writeText` TypeError | `Copied!` with the invoice text |
| Balance page | raw `balance_*` keys | readable labels and active-session wording |
| Failing mint (400) offered? | yes, stays advertised | removed from the offer after its failed quote |
| Failing mint error UI | generic `#LN003` | `#LN005` with "Mint could not create invoice" and guidance |
| Rate-limited mint (429) | generic error, mint stays offered | `#LN006` with rate-limit guidance; mint demoted from the offer |
| Healthy mint | works | still works; invoice, QR and Copy all pass |
| Fourth unpaid invoice | generic/holding message | `#LN007` "Too many unpaid invoices" explaining the unpaid-invoice cap |

The Playwright suite lives in `physical-router-test-automation/tests/browser/tollgate-lightning-errors.spec.mjs` with its config and the controlled mint stub in `scripts/bench/lightning_mint_stub.py`. On the old v0.6.0 build the suite fails on the first invoice-error expectation (`#LN003` instead of `#LN005`); on the fixed build all five tests pass on both lab routers. Playwright video is recorded for every run.

Both lab routers now serve the fixed portal and backend in the lab. No release tags were created yet; the fixes are waiting for final manual confirmation before being tagged and published.

## Real-mint validation (the six mints from the report)

The deterministic lab tests use controlled stubs, so we also tested against
Yakiv's exact six default mints on a GL-MT3000 (via the router's normal WiFi
uplink): `mint.coinos.io`, `mint.minibits.cash/Bitcoin`,
`mint.macadamia.cash`, `mint.westernbtc.com`, `kashu.me`, and
`mint.cubabitcoin.org`.

Results from a clean quote state per mint:

| Mint | Result |
| --- | --- |
| `mint.coinos.io` | Quote request returns HTTP 400 ("This mint is closing. Deposits and Lightning withdrawals are off..."). UI now shows **`#LN005 Mint could not create invoice`** and removes coinos from the offer after reload. |
| `mint.minibits.cash/Bitcoin` | Invoice generated; Copy shows `Copied!` with full `lnbc...` value. |
| `mint.macadamia.cash` | Invoice generated; Copy shows `Copied!`. |
| `mint.westernbtc.com` | Invoice generated; Copy shows `Copied!`. |
| `kashu.me` | Invoice generated; Copy shows `Copied!`. |
| `mint.cubabitcoin.org` | Invoice generated; Copy shows `Copied!`. |
| Fourth unpaid invoice on a working mint | **`#LN007 Too many unpaid invoices`**. |

This also explains the earlier 429 screenshots for `kashu.me` and
`mint.cubabitcoin.org`: from clean state both create invoices normally; the
HTTP 429 was the local quote-table cap after three unpaid quotes, which used to
be shown as `#LN003` and is now `#LN007`. Coinos genuinely fails its quote
request (keysets still answer 200), and the fixed backend now surfaces it as
`#LN005` and filters it instead of leaving it in the mint list.

The opt-in real-mint suite lives in
`physical-router-test-automation/tests/browser/tollgate-real-mints.spec.mjs`
with `scripts/bench/real_mint_probe.py`; the deterministic stub suite remains
the CI regression.

## How to test the fixes manually on a GL-MT3000

You need:

- a GL-MT3000 running a TollGate build that includes the hotfix (the v0.6.1 hotfix package, or the updated portal bundle on a lab router);
- a laptop and, ideally, a phone;
- a Lightning wallet that can open or paste a Lightning invoice;
- a way to get a small Lightning invoice from the portal (a 1 sat test amount is enough).

### 1. Connect as a guest

Join the MT3000's TollGate guest WiFi network from your phone or laptop. Do not test from the router's admin or private network, and do not open the portal through `localhost` — `localhost` is a secure context and would not exercise the fix.

If the captive portal does not open automatically, browse to the portal address shown for your guest bridge, for example:

```text
http://192.168.99.1:2051/splash.html
```

### 2. Check the Lightning Copy button

1. On the portal, open the **Lightning** tab.
2. Choose a small amount and press the purchase button to generate an invoice.
3. When the QR code and invoice actions appear, click **Copy**.
4. Expected result on the fixed build:
   - the button briefly changes to **Copied!**, not **Failed!**;
   - pasting into a text editor, browser address bar, or your Lightning wallet's "paste invoice" field gives the full `lnbc...` invoice string.
5. Repeat on a phone if you can. On mobile browsers this fallback is especially important.

Optional developer check: open the browser's developer console before clicking Copy. On the old v0.6.0 build you would see `Cannot read properties of undefined (reading 'writeText')`; on the fixed build there should be no clipboard error.

### 3. Check the balance page

1. With an active session (or while the balance endpoint reports an active session), open:

   ```text
   http://<portal-address>:2051/balance.html
   ```

2. Expected result on the fixed build:
   - the green status box reads **Remaining active balance**, shows the remaining amount, and says **Your session is active.**;
   - the four cards are labelled **Remaining**, **Used**, **Total**, and **Metric**, with the metric reading **Data** or **Time**;
   - the start line reads **Started …**;
   - the buttons read **Refresh balance** and **Back to portal**;
   - no `balance_*`, `refresh_balance`, or `return_to_portal` text appears anywhere.

### 4. Check mint filtering and invoice error messages

On a normal deployment, wait until a mint is failing or rate-limiting its invoice endpoint. On the lab rig, the controlled stub exposes `fail400` and `fail429` mint options alongside `healthy`.

1. Open the portal, switch to **Lightning**, and select the failing mint.
2. Press the purchase button to request an invoice.
3. Expected result on the fixed build:
   - a failing mint shows **`#LN005 Mint could not create invoice`** with a message telling you to choose another mint or try again later — not generic `#LN003`;
   - a rate-limited mint shows **`#LN006 Mint is rate limiting requests`** with similar guidance;
   - reload the portal. The failing/rate-limited mint is no longer listed in **Select access option**, while the healthy mint(s) are still offered.
4. Select a healthy mint and generate an invoice. The QR code appears, and the invoice can be copied and paid normally.

### 5. Check quote-table backpressure

1. On a healthy mint, generate an invoice and cancel it without paying. Repeat until you have three unpaid invoices for the same device.
2. Wait about ten seconds for the quote-creation rate limit to replenish a token, then request another invoice.
3. Expected result on the fixed build: the portal shows **`#LN007 Too many unpaid invoices`** with the message that unpaid invoices are already waiting and to pay an existing one or retry in a few minutes.
4. This is intentional protection: paying an invoice, waiting for the local quote eviction window (about five minutes), or allowing the old quotes to expire lets new invoices be created again.

### 6. Send feedback and debugging output

If something does not work, or you want to confirm a check, send the
following back. Enough detail to reproduce the issue is more useful than a
polite "still broken".

**From your phone/browser**

- router model and installed TollGate package version;
- browser and operating system (for example, iPhone Safari or Android Chrome);
- whether you were on the guest WiFi and opened the portal on the router's
  plain-HTTP address (not `localhost`);
- which mint you selected (`healthy`, `fail400`, `fail429`, or a named mint
  from the list);
- the exact error code and message shown in the portal (for example
  `#LN005 Mint could not create invoice` or `#LN007 Too many unpaid invoices`);
- whether reloading the page removed the failing mint from **Select access
  option**;
- whether **Copy** changed to `Copied!` and whether pasting into a text editor
  or Lightning wallet gave the full `lnbc...` invoice;
- a screenshot of the error state and the balance page.

On a laptop browser you can also open DevTools before repeating the failed
invoice request:

- **Network** tab → the `POST /ln-invoice` request → HTTP status and response
  JSON body (`status`, `error`, `code`, `retry_after`);
- **Console** tab → any error after clicking **Copy**.

**From the router over SSH** (safe copy-paste block; `uci`/`ip` reads and logs
only — nothing here changes your configuration or exposes wallet secrets):

```sh
# 1. Software/model
apk list -I | grep -i tollgate
cat /etc/openwrt_release
cat /tmp/sysinfo/model 2>/dev/null || cat /tmp/sysinfo/board_name
tollgate --version 2>/dev/null || tollgate version 2>/dev/null

# 2. Current offer: kind 10021 = healthy full mode; 21023 = degraded notice.
#    The mints listed here are the ones customers can select.
curl -s http://127.0.0.1:2121/ | jq '{kind, content, mints: [.tags[] | select(.[0]=="price_per_step") | .[4]]}'

# 3. Configured mints
cat /etc/tollgate/config.json | jq '.accepted_mints[].url'

# 4. Recent backend logs around mint/invoice/quote errors
logread | grep -Ei 'tollgate-wrt|mint probe|RecordQuoteFailure|lightning invoice|ln-invoice|quote|merchant' | tail -n 250

# 5. Service and uplink state
ps w | grep -E 'tollgate-wrt|nodogsplash|uhttpd|dnsmasq' | grep -v grep
ip route
iw dev 2>/dev/null | grep -E 'Interface|type|ssid'
```

If you are comfortable on the router shell, one targeted probe of the selected
mint is also useful (replace `<selected-mint-url>` with the URL printed by
command 3):

```sh
curl -sS -i -X POST http://127.0.0.1:2121/ln-invoice \
  -H 'Content-Type: application/json' \
  -d '{"amount":1,"mint_url":"<selected-mint-url>"}'
```

**Privacy:** do not share your wallet seed, `wallet_seed.bin`,
`identities.json`, private keys, or the full wallet database. Config mint URLs,
sanitized logs, screenshots, and the browser's `/ln-invoice` network response
are enough to debug these issues.

### 7. What changed in v0.6.1 (summary)

- Copy button works over plain HTTP (`execCommand` fallback with synchronous
  user-gesture handling; success/error classes and double-click fixed).
- Balance page translation keys are complete in all locales, with
  **Remaining active balance** / **Your session is active.** wording.
- Structured Lightning invoice errors in the backend and portal:
  `#LN005 Mint could not create invoice`, `#LN006 Mint is rate limiting
  requests`, `#LN007 Too many unpaid invoices`, plus `#LN008`/`#LN009` for
  local busy/rate-limit cases; generic `#LN003` remains only for unclassified
  failures.
- Mints that fail invoice creation are removed/demoted from the customer mint
  offer until they recover; local quote-table protection keeps its cap but
  explains unpaid invoices clearly.

## Status

The copy/balance fixes and the Lightning invoice-error/mint-filtering fixes are
implemented and verified in the lab on both the MT3000 and COVR-X1860. The
portal, Playwright and module PRs are merged to `main` (portal #106, PRTA #391,
module #1319); they are not tagged yet. Final manual confirmation on a
GL-MT3000 comes first, and the same build will then be published as the next
v0.6.1 package.

Separate from these fixes, the router now also has a read-only **address plan**
and collision-awareness feature merged in its own PRs (module #1320 + portal
#107), so future setups can spot management/upstream subnet clashes (like the
house gateway at `192.168.2.1`) before they cause trouble.
