---
title: "Why the TollGate Copy button said Failed — and how we fixed it"
description: "A v0.6.0 captive-portal bug made Lightning invoice copying fail on every device and left raw translation keys on the balance page. What caused it, how the hotfix works, and how to verify it on a GL-MT3000."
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
- The module packaging pin was updated to the fixed portal commit and the portal bundle was rebuilt (`index-CYqhiqp-.js`).

## Lab A/B verification

Before handing the build over for manual testing, we ran the same browser check on two lab TollGate routers served over plain HTTP:

| Router | Before (v0.6.0 portal) | After (hotfix portal) |
| --- | --- | --- |
| GL-MT3000, OpenWrt 25.12.6 | Copy → `Failed!` + `writeText` TypeError; raw balance keys | Copy → `Copied!` with the invoice text; readable balance page |
| D-Link COVR-X1860, OpenWrt 25.12.5 | Same failure | Same pass |

Both routers now serve the hotfix portal bundle in the lab. No release tags were created yet; the fix is waiting for manual confirmation before being tagged and published.

## How to test the fix manually on a GL-MT3000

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

### 4. If something does not work

Note the following and send it along:

- router model and package version (`apk list -I | grep tollgate` over SSH);
- browser and operating system (for example, iPhone Safari or Android Chrome);
- whether you were on the guest WiFi and opened the portal on the router's HTTP address;
- any developer-console message from the Copy button click;
- a screenshot of the button state and the balance page.

## Status

The fix is implemented and verified in the lab on the MT3000 and COVR-X1860. It is on the `hotfix/0.6.1` / `hotfix/0.6.1-clipboard-locales` branches, awaiting final manual confirmation before it is tagged and published as the next v0.6.1 package. Once that manual check passes, the same build should make invoice copying and the balance page behave correctly on every MT3000 running v0.6.1.
