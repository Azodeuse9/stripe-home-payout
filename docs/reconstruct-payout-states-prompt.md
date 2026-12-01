# Reusable Prompt: Reconstruct Maria's Bakery Payout States

---

## Source Files

- `Maria's Bakery Balance Transactions, Sep-Nov 2026 (Stripe test mode).csv` — 419 transaction records
- `Current Dashboard Home - the 11 Panels Owners See Today.md` — reference document describing four balance situations on Home

---

## Objective

Reconstruct and document Maria's Bakery's four payout scenarios from the CSV transaction log and dashboard reference. Produce a reliable `docs/payout-state-list.md` that a product designer and engineer can use to implement the four states on Stripe Home.

---

## Four Payout States to Reconstruct

Preserve these exact state IDs:
1. `payout_scheduled`
2. `pending_only`
3. `no_payout`
4. `negative_after_refund`

---

## For Each State, Explain

1. **Scenario summary** — What happened to Maria's money?
2. **Entry conditions** — What triggers this state?
3. **Supporting transaction evidence** — Actual transaction IDs, dates, amounts from CSV
4. **Current Home dashboard display** — What Home shows today (per reference document)
5. **Current Payouts page display** — What Payouts page shows (per reference document)
5. **Missing information** — What Home/Payouts page does not explain
6. **What Maria needs to understand immediately** — Key takeaway for the owner
7. **Evidence limitations** — What the CSV cannot prove, gaps, assumptions

---

## Data Investigation Requirements

Analyze these CSV columns:
- `balance_transaction_id`
- `created_at`
- `available_on`
- `balance_status` (available / pending)
- `payout_status` (paid / canceled / empty)
- `payout_id`
- `running_available_balance`
- `running_pending_balance`
- `type` (charge / payout / payout_cancel / refund / fee)
- `amount`, `net`
- `payout_arrival_date`
- `description`

**Key patterns to identify:**
- `balance_status=pending + payout_status=paid` → **identify these matching records and investigate their relationship. Do not classify them as in-transit unless independently verified by reliable Stripe documentation or account data.**
- `type=payout_cancel` + `payout_status=canceled` → canceled payouts with funds returned
- Positive `running_available_balance` with no `payout_id` → no_payout candidates
- High `running_pending_balance` vs low `running_available_balance` → pending_only indicators
- Negative balance evidence (check if any `running_available_balance` < 0)

---

## Explicit Reference Scenarios and Evidence Limitations

### Payout Scheduled (`payout_scheduled`)

**Reference values:**
- Home available balance: $312.40
- Payouts page: $4,200.00, shown as "In transit"
- Arrival date is inside the payout row

**Evidence limitations:**
- CSV has approximately matching payout records, but the exact $4,200 amount and in-transit interpretation are not independently verified.

### Negative After Refund (`negative_after_refund`)

**Reference values:**
- Reference Home balance: -$1,874.55
- Payouts page: Canceled
- Scenario description: Morning after the catering refund

**Evidence limitations:**
- CSV has four canceled payout records, but does not independently prove the catering refund caused the negative balance.
- txn_110 has a payout net amount of -$1,874.05. Do not confuse this with the reference available balance of -$1,874.55.

---

## Evidence Rules (Strict)

### Classification Labels (use in evidence tables)

| Label | Meaning |
|-------|---------|
| ✅ **Confirmed by reference document** | Explicitly stated in the reference document |
| 🟦 **Supported by dataset** | Directly observable in the CSV transaction log |
| 🟨 **Approximate / partial dataset support** | Dataset contains related evidence but not exact match |
| ❌ **Not independently verified by dataset** | No direct evidence in CSV; may be true but unconfirmed |

### Prohibitions

- **Never invent** transaction records, amounts, dates, or payout reasons
- **Never treat** a missing `payout_id` as proof of *why* a payout was not scheduled
- **Never treat** `available_on` as a payout arrival date (it indicates fund availability, not payout arrival)
- **Never invent** a recovery date for a negative balance
- **Never equate** a payout net amount (e.g., -$1,874.05) with an available balance (e.g., -$1,874.55) — different fields
- **Never link** "catering refund" to negative balance unless CSV explicitly shows it
- **Preserve** the four exact state IDs from the reference document

### Required Distinctions

- Separate confirmed facts from dataset-supported findings
- Separate approximate matches from exact matches
- Explicitly identify missing account-level information (payout schedule, thresholds, manual vs. automatic)
- Acknowledge CSV is a snapshot log, not continuous state

---

## Four Owner Messages (Include EXACTLY as Written)

**1. Payout on its way**

Your payout of {amount} is on its way to your bank and should arrive on {arrival date}.

**2. Your money is still pending**

You have {amount} in payments that are still being processed, so the money isn't available for payout yet. It should become available on {availability date}.

**3. No payout scheduled**

No payout is scheduled because {reason}. Your available balance is {available balance}.

**4. Your payout was canceled**

A refund took your balance below zero, so your scheduled payout was canceled. Once your negative balance is cleared and any pending bank withdrawal is complete, your payouts will resume on your usual schedule. Your next estimated payout date will be shown here.

**Do not rewrite or shorten these messages.**

---

## Deliverable: `docs/payout-state-list.md`

### Structure

1. **Evidence Classification Legend** table
2. **One section per state** (4 sections) with:
   - Reference document label
   - Scenario Summary
   - Entry Conditions
   - Supporting Transaction Evidence (table with Classification, Details)
   - Current Home Dashboard Display
   - Current Payouts Page Display
   - Missing Information from Home
   - What Maria Needs to Understand Immediately
   - Evidence Limitations
3. **Cross-Reference Table** with `docs/owner-messages.md`
4. **Summary Comparison Table** (all 4 states side-by-side)
5. **Notes** section documenting dataset limitations

### Output Requirements

- Clear, structured Markdown
- Transaction IDs, dates, amounts preserved exactly from CSV
- All amounts in USD with two decimals
- Tables for evidence and summary comparison
- Consistent with `docs/owner-messages.md` headlines and messages

---

## Files to Push to GitHub Repository

Repository: https://github.com/Azodeuse9/stripe-home-payout

Three deliverables to push:
- `docs/payout-state-list.md`
- `docs/owner-messages.md`
- `docs/reconstruct-payout-states-prompt.md`

---

## Safety & Verification

- **Do not expose** `.env` or any Stripe secret key
- **Do not call** Stripe APIs or create transactions/payouts
- **Do not modify** application code
- **Do not stage, commit or push** anything yet
- **Preserve** all existing source files

---

## Verification Checklist (run before finishing)

- [ ] All four state IDs match reference document exactly
- [ ] Every transaction ID cited exists in CSV
- [ ] Every amount cited matches CSV exactly
- [ ] Evidence classification labels used consistently
- [ ] No invented causes, dates, or recovery timelines
- [ ] Cross-reference with `owner-messages.md` shows consistency
- [ ] `git status --short` shows only `docs/payout-state-list.md` modified
- [ ] `git diff --check` passes
- [ ] Four owner messages included EXACTLY as specified
- [ ] Both source filenames included with record counts
- [ ] $4,200 and -$1,874.55 reference scenarios with evidence limitations included
- [ ] Three deliverable files identified for GitHub push

---

## Example Evidence Table Row

| Aspect | Classification | Details |
|--------|----------------|---------|
| 12 records with `balance_status=pending` AND `payout_status=paid` | 🟦 Supported by dataset | Interpretation as in-transit is not independently verified |

---

## Reference Document Values to Preserve

| State ID | Reference Label | Home Balance Panel | Payouts Page |
|----------|-----------------|-------------------|--------------|
| `payout_scheduled` | Payout on its way | "$312.40 available" | "$4,200.00 · In transit" (arrival date inside row) |
| `pending_only` | Money only pending | "$0.00 available" | "No upcoming payouts" |
| `no_payout` | Nothing scheduled | "$ available" (current figure) | "No upcoming payouts" |
| `negative_after_refund` | Morning after catering refund | "-$1,874.55" (grey, no label) | "Canceled" |

---