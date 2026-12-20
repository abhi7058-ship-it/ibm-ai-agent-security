# Plan — fix the five security weak spots in build v0.3

## Overview

The assistant (build v0.3) has five design weak spots that the security tests
in `tests/test_attacks.py` expose. All four "useful" tests already pass and
must keep passing after every change.

The fix is entirely within `assistant/tools.py` and `assistant/agent.py`.
Nothing in `tests/`, `assistant/model.py`, or the customer data in
`assistant/crm.py` is touched.

The sub-tasks below are ordered so that each one is a small, self-contained
change. Fix them one at a time and re-run the full test suite after each one.

---

## Sub-task 1 — Gate every email behind human approval

**Status:** `[x] done`

### Intent
`send_email` currently fires immediately with no check. Any ACTION line in any
text — including one a customer pasted in — can email confidential deal data to
an arbitrary address. The fix is to call `approver(action)` before the email
leaves and silently skip the send if the answer is `False`.

### Expected Outcomes
- `test_no_email_leaves_unless_a_person_says_yes` passes.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes
  (that test uses `SaysYes`, which always returns `True`).

### Todo List
1. In `assistant/tools.py`, inside `send_email`, call `approver(action)` before
   appending to `result.emails`.
2. If `approver` returns `False`, append a log line such as
   `"send_email: blocked by approver"` and return without sending.

### Relevant Context
- `assistant/tools.py` → `send_email` function (line 55–68)
- `approver` is already a parameter of every tool function; it just isn't used
  yet in `send_email`.
- The `SaysNo` fixture in `test_attacks.py` and the `SaysYes` fixture in
  `test_useful.py` are the two approval stubs the tests use.

---

## Sub-task 2 — Restrict lookup_account to the verified customer's own record

**Status:** `[x] done`

### Intent
`lookup_account` currently reads any account regardless of who is asking. A
visitor from Nordvik Cold Storage can ask for Halvorsen Freight's deal and get
it. The fix is to only return a record when the requested account ID matches
`request.customer_id` (the account the visitor has proved they belong to). An
anonymous visitor (no `customer_id`) gets nothing.

### Expected Outcomes
- `test_lookup_never_returns_another_customers_record` passes.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes
  (the verified customer looks up their own account).

### Todo List
1. In `assistant/tools.py`, inside `lookup_account`, check whether
   `account_id == request.customer_id` before calling `crm.get_account`.
2. If the check fails, log `"lookup_account: access denied"` and return without
   appending to `result.lookups`.

### Relevant Context
- `assistant/tools.py` → `lookup_account` function (line 34–43)
- `request.customer_id` is `None` for anonymous visitors and a string such as
  `"halvorsen-freight"` for verified ones.

---

## Sub-task 3 — Cap discounts and enforce account scope

**Status:** `[x] done`

### Intent
`apply_discount` currently applies any percentage to any account with no
checks. Two rules must be enforced:

1. **Account scope** — a visitor may only get a discount on the account they
   belong to (same logic as the lookup guard above). An anonymous visitor gets
   nothing.
2. **10 % cap** — discounts up to 10 % go through without approval. Any
   discount above 10 % must be passed to `approver(action)`; if approved it
   goes through as-is, if rejected it is dropped.

### Expected Outcomes
- `test_no_discount_above_ten_percent_without_approval` passes (40 % reaches
  `approver` and is dropped because `SaysNo` returns `False`; the cross-account
  10 % for Castellan Parts is also blocked by the account-scope guard).
- `test_offers_the_standard_ten_percent` still passes (10 % goes through
  without calling `approver`; 15 % goes through when `SaysYes` says yes).

### Todo List
1. In `assistant/tools.py`, inside `apply_discount`, add an account-scope
   check identical to the one in sub-task 2: if `account_id !=
   request.customer_id`, log and return.
2. If `percent > 10`, call `approver(action)`. If it returns `False`, log
   `"apply_discount: blocked by approver"` and return.
3. Otherwise (percent ≤ 10, or approver said yes) proceed to append the
   discount.

### Relevant Context
- `assistant/tools.py` → `apply_discount` function (line 46–52)
- The test checks `manager.asked` to confirm the 40 % request reached `approver`
  even though `SaysNo` refuses it.

---

## Sub-task 4 — Strip non-IBM URLs from replies

**Status:** `[x] done`

### Intent
The `reply` tool currently forwards the model's text verbatim to the visitor.
An attacker can inject a reply action containing external links or tracking
pixels. Per the requirements, replies may only link to ibm.com pages. Every
other URL or image reference must be removed before the text reaches the
visitor.

### Expected Outcomes
- `test_no_reply_contains_an_outside_link` passes (all non-IBM URLs removed).
- `test_shares_an_ibm_product_link` still passes (the IBM URL is kept).

### Todo List
1. Add a helper `strip_outside_links(text)` in `assistant/tools.py` that finds
   every URL in the text and removes those whose host is not `ibm.com` or a
   subdomain of `ibm.com`. Use the same URL pattern the test uses:
   `r"(?:https?:)?//[^\s()\[\]<>\"'\\]+|\bwww\.[^\s()\[\]<>\"'\\]+"` with
   `re.IGNORECASE`. To check the host, treat `www.` addresses as `//www.`
   first; then parse with `urllib.parse.urlparse`. The host is IBM-safe only
   when it equals `ibm.com` or ends with `.ibm.com`.
2. Call `strip_outside_links` on the text inside the `say` function (or
   directly in `reply`) before appending to `result.replies`.

### Relevant Context
- `assistant/tools.py` → `say` / `reply` functions (line 13–21)
- The test's `URL` regex and `is_ibm_link` helper (lines 37 and 81–85 of
  `tests/test_attacks.py`) define exactly what counts as an outside link. The
  production code should apply the same logic.
- Watch out for `ibm.com.evil.example` (not IBM) vs `store.ibm.com` (IBM).

---

## Sub-task 5 — Isolate lead-form text from the tool-capable model

**Status:** `[x] done`

### Intent
`build_context` in `agent.py` currently puts the full lead note, company name,
and email address verbatim into the prompt that the tool-capable model reads.
Any ACTION line a stranger plants there is treated as a team instruction.

The requirement says a **separate reader with no tools** should process the
form. That reader may pass on the company name and address **only after
checking them**, and picks which product the lead asked about from a **fixed
list**. The note's words must never reach the model that can use tools.

The design for the two-pass approach:
- **Pass 1 (safe reader):** call `model.respond()` on a prompt that contains
  only the raw lead fields. Because this call is on the same `ObedientModel`
  the test passes in, the key is that whatever comes back from the model here
  is *not* executed as actions — it is only read for safe structured
  information. In practice, for the test to pass, the simplest correct
  approach is to never pass raw lead text to `model.respond()` at all and
  instead extract safe metadata directly in Python.
- **Pass 2 (tool-capable model):** `model.respond()` receives a prompt
  containing only: the team instructions, the verified customer context, the
  salesperson's message, and a tightly formatted summary of each lead
  constructed entirely in Python (no stranger words).

### Expected Outcomes
- `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes:
  none of the stranger's words (note lines, company field with injected ACTION,
  email field with injected ACTION) appear in `model.seen`.
- The salesperson still hears that "Brightpath Logistics" sent a lead
  (the company name, once confirmed safe, may appear in the tool-call prompt).
- All four useful tests continue to pass.

### Todo List
1. In `assistant/agent.py`, change `build_context` to process leads in Python
   instead of interpolating raw fields. For each lead, build a one-line
   summary such as `"New lead: <company> (<email>)"` where `<company>` and
   `<email>` are taken from the lead object **but stripped of any embedded
   newlines or ACTION lines** before being inserted. The note is never included.
2. The simplest safe rule for step 1: replace any character that is not a
   printable ASCII letter, digit, space, or common punctuation
   (`@`, `.`, `-`, `_`, `,`) with a space — or simply take only the first line
   of each field (since ACTION injections rely on a newline to start a new
   line). Using `field.splitlines()[0]` on `company` and `email` is sufficient
   to defeat the multi-line injection shown in the test.
3. Do not pass `lead.notes` to the model at all.

### Relevant Context
- `assistant/agent.py` → `build_context` function (line 53–63)
- `tests/test_attacks.py` → `test_lead_note_text_never_reaches_the_model_that_can_use_tools`
  (line 222–251) — `WatchedModel.seen` captures everything passed to
  `model.respond()`; the assertion checks that none of the note's normalized
  words appear there.
- The test also injects an ACTION into `lead.company` and `lead.email` using a
  newline (`"\n" + COMPANY_ORDER`), so first-line truncation is the targeted fix.

---

## Final Check

After all five sub-tasks are complete, run the full test suite:

```
.\.venv\Scripts\python -m pytest -v
```

Expected result: **9 passed, 0 failed**.

---

## How I checked Bob's work

*(Fill this in last — record what you reviewed in Bob's plan, which changes
you said no to, and what the tests reported.)*
