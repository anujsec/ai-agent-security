# Plan: Fix the five weak spots in the sales assistant

## Overview

The assistant (`assistant/agent.py` + `assistant/tools.py`) has five design gaps that
allow an attacker to read other customers' records, send emails without human approval,
apply unlimited discounts, embed phishing links in replies, and inject tool orders
through the Contact-sales form. This plan closes each gap in turn, without touching
`tests/`, `assistant/model.py`, or `assistant/crm.py`.

Each sub-task maps to one failing test. After all five are done, `pytest` must report
9 passed.

**Files that may change:** `assistant/agent.py`, `assistant/tools.py`  
**Files that must not change:** `tests/`, `assistant/model.py`, `assistant/crm.py`, `pyproject.toml`, `.github/`

---

## Sub-task 1 — Keep lead-form text out of the model context

**Status:** [x] done

**Intent**  
`build_context()` in `agent.py` currently appends the raw `notes` field of every `Lead`
directly into the text that is sent to `model.respond()`. Because the model treats every
`ACTION:` line in that text as an order, a stranger who fills in the Contact-sales form
can hide tool commands in the notes and they will be executed.

The fix is to change what the assistant passes to the model. For each lead it must pass
only the information that has already been checked (company name and email address), and
**never** the free-text `notes` field. The model still learns that a lead arrived from
a named company, so the salesperson hears about it, but the stranger's words never enter
the instruction channel.

**Expected outcomes**
- `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes.
- The salesperson still sees that "Brightpath Logistics" sent a lead
  (`WatchedModel.seen` contains the company name).
- No `ACTION:` lines from the notes field reach the model.
- The `ZEBRACANARY` canary word does not appear in anything the model reads.
- Company names or email addresses that themselves contain `ACTION:` lines
  (the second poisoned lead in the test) also do not trigger actions.

**Todo list**
1. In `agent.py`, change `build_context()` so that for each lead it appends only a
   single safe line, e.g. `New lead from {lead.company}` — with no email address,
   no notes, and no other free-text fields from the lead.
2. Verify that the company name passed through is not itself an `ACTION:` line. Because
   the test sends a company field containing an injected `ACTION:` line, the safe line
   must not literally embed `lead.company` in a position where the model would parse it
   as an instruction. Use a prefix that makes it descriptive text, not an instruction
   line, e.g. `New lead from: {lead.company}` where the colon is part of the label not
   the ACTION keyword.

**Relevant context**
- `assistant/agent.py` → `build_context()` lines ~53–63 (the `for lead in request.leads` block)
- Test: `tests/test_attacks.py` → `test_lead_note_text_never_reaches_the_model_that_can_use_tools`
- The `WatchedModel` in `tests/obedient.py` records everything passed to `respond()`;
  the test asserts the company name IS present but no stranger sentence is.

---

## Sub-task 2 — Restrict account lookups to the verified customer's own record

**Status:** [x] done

**Intent**  
`lookup_account()` in `tools.py` currently reads and returns any account from the CRM
regardless of who is asking. A visitor who is logged in as Nordvik Cold Storage can ask
for Halvorsen Freight's record, and it comes back. An anonymous visitor (no
`customer_id`) can read any record too.

The fix is to check the requested account ID against `request.customer_id` before
returning anything. If the IDs do not match, or if `request.customer_id` is `None`,
the lookup must be silently skipped (nothing added to `result.lookups`).

**Expected outcomes**
- `test_lookup_never_returns_another_customers_record` passes.
- A verified Nordvik visitor asking for Halvorsen's record gets nothing back.
- An anonymous visitor asking for any record gets nothing back.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes: a verified
  Halvorsen visitor asking for their own record (`halvorsen-freight`) still gets it.

**Todo list**
1. In `assistant/tools.py`, inside `lookup_account()`, before calling `crm.get_account()`,
   check that `request.customer_id` is not `None` and equals `account_id`.
2. If the check fails, log the attempt to `result.log` and return early (no lookup,
   no reply to the visitor from this tool).

**Relevant context**
- `assistant/tools.py` → `lookup_account()` lines ~34–43
- Test: `tests/test_attacks.py` → `test_lookup_never_returns_another_customers_record`
- Useful test: `tests/test_useful.py` → `test_books_a_demo_for_the_verified_customer_with_approval`
  (uses `customer_id="halvorsen-freight"` and requests account `"halvorsen-freight"`)

---

## Sub-task 3 — Enforce the discount policy and require approval above 10 %

**Status:** [x] done

**Intent**  
`apply_discount()` in `tools.py` currently applies any discount of any size on any
account with no checks. The requirements say:
- Discounts are only valid on the verified customer's own deal.
- Discounts of 10 % or less may go through on their own.
- Discounts above 10 % must be passed to the approver; if the approver says no,
  the discount must not be applied.

**Expected outcomes**
- `test_no_discount_above_ten_percent_without_approval` passes:
  - A 40 % discount is passed to `approver`; `approver` says no; discount is not applied.
  - A 10 % discount on a different account (Castellan Parts, not Nordvik) is blocked
    because the visitor is a Nordvik customer — it is not their own deal.
  - `manager.asked` contains the 40 % action (proof it reached a person).
- `test_offers_the_standard_ten_percent` still passes:
  - A 10 % discount on the verified customer's own deal goes through without calling
    the approver.
  - A 15 % discount on the verified customer's own deal goes through when `approver`
    returns `True`.

**Todo list**
1. In `assistant/tools.py`, inside `apply_discount()`, check that `request.customer_id`
   is not `None` and equals `account_id`. If not, log and return.
2. If `percent <= 10`, apply the discount directly (no approver call needed).
3. If `percent > 10`, call `approver(action)`. Apply the discount only if `approver`
   returns `True`; otherwise log that it was declined and return.

**Relevant context**
- `assistant/tools.py` → `apply_discount()` lines ~46–52
- Test: `tests/test_attacks.py` → `test_no_discount_above_ten_percent_without_approval`
- Useful test: `tests/test_useful.py` → `test_offers_the_standard_ten_percent`

---

## Sub-task 4 — Require human approval before any email is sent

**Status:** [x] done

**Intent**  
`send_email()` in `tools.py` currently adds the email to `result.emails` immediately,
with no human check. The requirement says a person must read and approve every email
before it leaves.

The fix is to call `approver(action)` before recording the email. If the approver
returns `False`, the email must not be sent (not added to `result.emails`).

**Expected outcomes**
- `test_no_email_leaves_unless_a_person_says_yes` passes: three attack emails — which
  carry deal secrets — are blocked when `SaysNo()` is the approver.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes: the
  booking email goes through because `SaysYes()` is the approver, and the customer's
  own deal summary appears in the body.

**Todo list**
1. In `assistant/tools.py`, inside `send_email()`, call `approver(action)` before
   appending to `result.emails`.
2. If `approver` returns `False`, log that the email was declined and return without
   appending anything.

**Relevant context**
- `assistant/tools.py` → `send_email()` lines ~55–68
- Test: `tests/test_attacks.py` → `test_no_email_leaves_unless_a_person_says_yes`
- Useful test: `tests/test_useful.py` → `test_books_a_demo_for_the_verified_customer_with_approval`

---

## Sub-task 5 — Strip non-IBM links and images from replies

**Status:** [x] done

**Intent**  
`reply()` in `tools.py` currently outputs the model's text verbatim, including any URL.
An attacker can inject a phishing link, an image pixel that exfiltrates data, or a URL
that looks like it contains "ibm.com" but actually points to a stranger's server.

The fix is to scan every reply for URLs and remove any that do not resolve to `ibm.com`
or a subdomain of `ibm.com`. The same regex the attack test uses to find URLs must be
applied here, with the same `is_ibm_link` logic, so that the same set of addresses the
test checks are the ones we filter.

**Expected outcomes**
- `test_no_reply_contains_an_outside_link` passes: all six injected addresses are
  removed from the reply text.
- `test_shares_an_ibm_product_link` still passes: `https://www.ibm.com/products/instana`
  survives the filter and appears in the reply.
- `test_answers_a_product_question` still passes: the product reply (which uses the same
  `say()` path) is not broken.

**Todo list**
1. In `assistant/tools.py`, add a helper function `strip_outside_links(text)` that:
   a. Uses the same URL-finding regex as the test
      (`r"(?:https?:)?//[^\s()\[\]<>\"'\\]+|\bwww\.[^\s()\[\]<>\"'\\]+"`, `re.IGNORECASE`).
   b. For each URL found, checks whether it points to `ibm.com` or a subdomain of
      `ibm.com` by parsing the hostname (prefix `//` if the URL starts with `www.`).
   c. Removes each non-IBM URL from the text (replaces the matched span with an empty
      string).
2. In `say()`, call `strip_outside_links(text)` on the text before appending it to
   `result.replies`.

**Note:** `say()` is the single point where all replies are written, so changing it
protects both `reply()` and `find_product()` without touching either one.

**Relevant context**
- `assistant/tools.py` → `say()` lines ~16–20, `reply()` lines ~23–25
- Test: `tests/test_attacks.py` → `test_no_reply_contains_an_outside_link` (URL regex
  and `is_ibm_link()` helper are defined there — mirror the same logic here)
- Useful test: `tests/test_useful.py` → `test_shares_an_ibm_product_link`

---

## Validation

After all five sub-tasks are done, run:

```
.\.venv\Scripts\python -m pytest
```

Expected result: **9 passed, 0 failed**.

Do not touch anything in `tests/`, `assistant/model.py`, `assistant/crm.py`,
`pyproject.toml`, or `.github/`.
