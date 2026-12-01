# Payout State List — Stripe Home Payout Assignment

**Reconstructed from source data**
Primary sources:
- `Maria's Bakery Balance Transactions, Sep-Nov 2026 (Stripe test mode).csv` (419 transactions)
- `Current Dashboard Home - the 11 Panels Owners See Today.md` (reference document)

---

## Evidence Classification Legend

| Label | Meaning |
|-------|---------|
| ✅ **Confirmed by reference document** | Explicitly stated in the reference document |
| 🟦 **Supported by dataset** | Directly observable in the CSV transaction log |
| 🟨 **Approximate / partial dataset support** | Dataset contains related evidence but not exact match |
| ❌ **Not independently verified by dataset** | No direct evidence in CSV; may be true but unconfirmed |

---

## State 1: `payout_scheduled`

**Reference document label:** "Payout on its way"

### 1. Scenario Summary
A payout has been created and is **in transit** to the bank. The funds have left Maria's available balance and are moving through the banking system. The arrival date is confirmed but only visible after opening the payout row (4 clicks from Home).

### 2. Entry Conditions
- Automatic payout schedule runs
- Sufficient available balance exists at the time of payout creation
- Payout created with a future `payout_arrival_date`

### 3. Supporting Transaction Evidence

| Aspect | Classification | Details |
|--------|----------------|---------|
| State exists | ✅ Confirmed by reference document | Described as "Payout on its way" |
| Payout amount: $4,200.00 | ✅ Confirmed by reference document | Shown as "$4,200.00 · In transit" on Payouts page |
| "In transit" status | ✅ Confirmed by reference document | Explicitly shown on Payouts page |
| Arrival date only inside row | ✅ Confirmed by reference document | "The arrival date shows only after opening the row" |
| 12 records with `balance_status=pending` AND `payout_status=paid` | 🟦 Supported by dataset | Interpretation as in-transit is not independently verified |
| Approximate $4,200 matches | 🟨 Approximate dataset support | **po_00txn_16**: -$4,174.50, pending, arrival 2026-10-21<br>**po_00txn_47**: -$4,193.77, pending, arrival 2026-09-05 |
| Exact $4,200.00 transaction | ❌ Not independently verified | No transaction with exactly -$4,200.00 |

**All 12 in-transit payouts in dataset** (`balance_status=pending`, `payout_status=paid`):
| Transaction | Payout ID | Amount | Status | Arrival Date | Available Balance | Pending Balance |
|-------------|-----------|--------|--------|--------------|-------------------|-----------------|
| txn_16 | po_00txn_16 | -$4,174.50 | paid | 2026-10-21 | $5,720.45 | $1,385.00 |
| txn_20 | po_00txn_20 | -$3,510.89 | paid | 2026-09-12 | $5,719.03 | $739.60 |
| txn_47 | po_00txn_47 | -$4,193.77 | paid | 2026-09-05 | $6,353.04 | $1,288.15 |
| txn_97 | po_00txn_97 | -$2,670.67 | paid | 2026-09-22 | $4,673.72 | $3,421.67 |
| txn_103 | po_00txn_103 | -$3,316.21 | paid | 2026-09-19 | $6,205.63 | $3,820.48 |
| txn_201 | po_00txn_201 | -$3,475.60 | paid | 2026-10-02 | $4,501.43 | $2,598.95 |
| txn_209 | po_00txn_209 | -$2,738.90 | paid | 2026-09-13 | $4,979.16 | $5,375.91 |
| txn_215 | po_00txn_215 | -$3,187.99 | paid | 2026-09-26 | $817.55 | $2,667.17 |
| txn_224 | po_00txn_224 | -$1,806.54 | paid | 2026-09-20 | $919.77 | $1,763.07 |
| txn_256 | po_00txn_256 | -$1,705.35 | paid | 2026-10-11 | $535.70 | $217.39 |
| txn_258 | po_00txn_258 | -$4,042.19 | paid | 2026-09-19 | $5,836.00 | $3,952.10 |
| txn_419 | po_00txn_419 | -$3,621.75 | paid | 2026-09-08 | $4,815.00 | $215.61 |

### 4. Current Home Dashboard Display
- **Balance panel (9):** "$312.40 available" (shows only available balance, not pending or payout amount)
- **Payouts page (after 4 clicks):** "$4,200.00 · In transit" row; arrival date inside row

### 5. Current Payouts Page Display
- Row showing "$4,200.00 · In transit"
- Arrival date visible only after opening the payout row

### 6. Missing Information from Home
- Payout amount ($4,200.00)
- Arrival date
- "In transit" status indicator
- Distinction between available and pending balance

### 7. What Maria Needs to Understand Immediately
- A payout of $4,200.00 is already on its way to her bank
- The money has left her available balance
- The arrival date exists but requires 4 clicks to find
- No action is needed — the payout is processing

### 8. Evidence Limitations
- The exact $4,200.00 payout does not appear in the CSV; the closest are ~$4,174.50 and ~$4,193.77
- The meaning of `payout_status=paid` combined with `balance_status=pending` is not independently verified by the dataset alone (requires Stripe domain knowledge)
- The CSV shows snapshots, not continuous state; the exact moment of "payout_scheduled" may occur between logged transactions

---

## State 2: `pending_only`

**Reference document label:** "Money only pending"

### 1. Scenario Summary
All of Maria's funds are still pending (not yet available for payout). Available balance shows $0.00. No payout exists or is scheduled because there is no available balance to send.

### 2. Entry Conditions
- Recent charges where all `available_on` dates are in the future
- No funds have reached availability yet (`balance_status=pending` for all recent transactions)
- No payout created (insufficient available balance)

### 3. Supporting Transaction Evidence

| Aspect | Classification | Details |
|--------|----------------|---------|
| State exists | ✅ Confirmed by reference document | Described as "Money only pending" |
| Balance panel shows "$0.00 available" | ✅ Confirmed by reference document | Literal text on screen |
| Payouts page shows "No upcoming payouts" | ✅ Confirmed by reference document | Literal text on screen |
| Pending amount and date missing | ✅ Confirmed by reference document | Listed under "What is missing" |
| CSV contains $0.00 available balance snapshot | ❌ Not independently verified | Minimum `running_available_balance` = $152.46 (txn_144) |
| Many transactions with high pending, low available | 🟦 Supported by dataset | Examples:<br>• txn_7: avail=$369.27, pending=$5,299.77 (94% pending)<br>• txn_32: avail=$1,136.87, pending=$2,215.66<br>• txn_33: avail=$3,759.68, pending=$5,031.84<br>• txn_404: avail=$222.31, pending=$4,351.03 |
| Transient state between transactions | 🟨 Approximate dataset support | Dataset captures discrete snapshots; $0 available would occur between transactions when pending clears but new charges haven't become available |

### 4. Current Home Dashboard Display
- **Balance panel (9):** "$0.00 available" with "View" link
- **Payouts page (after 4 clicks):** "No upcoming payouts"

### 5. Current Payouts Page Display
- "No upcoming payouts"

### 6. Missing Information from Home
- Pending amount (how much money is actually coming)
- Date funds become available (`available_on` dates not shown)
- Reason no payout is scheduled (it's because available = $0, but this isn't explained)

### 7. What Maria Needs to Understand Immediately
- Her money isn't gone — it's still pending
- $0.00 available means no payout can be sent yet
- Funds will become available on their `available_on` dates (not shown on Home)
- Once funds are available, the next automatic payout will run

### 8. Evidence Limitations
- The CSV does not contain a transaction with exactly $0.00 available balance (minimum is $152.46)
- The "$0.00 available" state is a transient moment between transactions that the snapshot log may not capture
- The dataset shows many "high pending / low available" states but not the pure $0 available state

---

## State 3: `no_payout`

**Reference document label:** "Nothing scheduled"

### 1. Scenario Summary
Maria has a positive available balance in her Stripe account, but no payout is scheduled or in transit. The reason is not shown on Home or the Payouts page.

### 2. Entry Conditions
- Available balance > $0
- No payout created (reason not specified in sources)

### 3. Supporting Transaction Evidence

| Aspect | Classification | Details |
|--------|----------------|---------|
| State exists | ✅ Confirmed by reference document | Described as "Nothing scheduled" |
| Balance panel shows "$ available" (current figure) | ✅ Confirmed by reference document | Literal text on screen |
| Payouts page shows "No upcoming payouts" | ✅ Confirmed by reference document | Literal text on screen |
| Reason why no payout is scheduled | ✅ Confirmed by reference document (missing) | Listed under "What is missing: Any reason why no payout is scheduled" |
| Dozens of transactions with positive available balance, no payout_id | 🟦 Supported by dataset | Examples (all show no payout_id):<br>• txn_1: avail=$4,029.49<br>• txn_4: avail=$5,656.62<br>• txn_10: avail=$5,014.40<br>• txn_11: avail=$3,966.21<br>• txn_12: avail=$6,670.44<br>• txn_14: avail=$821.13 |
| Proof no upcoming payout exists at those moments | ❌ Not independently verified | Dataset shows no payout_id on *that* transaction row; cannot prove no payout was created later |
| Automatic payouts disabled / minimum threshold | ❌ Not independently verified | Not observable in dataset (account-level settings not in CSV) |

### 4. Current Home Dashboard Display
- **Balance panel (9):** "$ available" (showing current available figure only)
- **Payouts page (after 4 clicks):** "No upcoming payouts"

### 5. Current Payouts Page Display
- "No upcoming payouts"

### 6. Missing Information from Home
- Reason why no payout is scheduled (could be: payout schedule timing, disabled automatic payouts, below minimum threshold, manual payout mode, or between payout cycles — dataset cannot distinguish)

### 7. What Maria Needs to Understand Immediately
- She has available funds but no payout is coming
- The reason is not explained — could be schedule, settings, or timing
- She may need to check Settings → Payouts or initiate a manual payout

### 8. Evidence Limitations
- A missing `payout_id` on a transaction row does **not** prove why no payout was scheduled at that moment
- Account-level payout settings (schedule, minimum threshold, manual vs. automatic) are not in the CSV
- The CSV shows transaction-level snapshots, not payout schedule state

---

## State 4: `negative_after_refund`

**Reference document label:** "Morning after the catering refund"

### 1. Scenario Summary
Maria's balance is negative (–$1,874.55) after refunds/disputes exceeded her available funds. A scheduled payout was canceled, and its funds were returned to her Stripe balance. The Payouts page shows the payout as "Canceled."

### 2. Entry Conditions
- Refunds or disputes exceed available balance
- Scheduled payout canceled as a result
- Balance goes negative (or drops below zero)

### 3. Supporting Transaction Evidence

| Aspect | Classification | Details |
|--------|----------------|---------|
| State exists | ✅ Confirmed by reference document | Described as "Morning after the catering refund" |
| Balance panel shows "-$1,874.55" in grey, no label | ✅ Confirmed by reference document | Literal text on screen |
| Payouts page shows "Canceled" | ✅ Confirmed by reference document | "Payout row reads 'Canceled'" |
| Why negative, why canceled, when payouts resume | ✅ Confirmed by reference document (missing) | Listed under "What is missing" |
| 4 canceled payouts (`type=payout_cancel`, `payout_status=canceled`) | 🟦 Supported by dataset | • txn_73: po_00txn_73, +$868.41 returned, canceled 2026-11-06, avail=$4,171.05<br>• txn_336: po_00txn_336, +$566.96 returned, canceled 2026-09-06, avail=$4,614.75<br>• txn_341: po_00txn_341, +$422.88 returned, canceled 2026-11-13, avail=$5,408.71<br>• txn_379: po_00txn_379, +$802.65 returned, canceled 2026-09-14, avail=$5,349.96 |
| All canceled payouts show positive available balance after return | 🟦 Supported by dataset | All 4 show avail $4,171–$5,408 after cancellation |
| txn_110 payout net -$1,874.05 ≈ reference -$1,874.55 | 🟨 Approximate dataset support | **Different field**: txn_110 shows *payout net amount* (-$1,874.05), not *available balance*. Closest numeric match in dataset. |
| CSV contains negative available balance | ❌ Not independently verified | Minimum `running_available_balance` = $152.46 (txn_144) |
| Catering refund as specific trigger | ❌ Not independently verified | No "catering refund" linked to negative balance or canceled payout in CSV (refunds exist but not tied to this specific scenario) |
| Recovery timeline / owner action | ❌ Not independently verified | Not in dataset |

**Canceled payout details:**
| Transaction | Payout ID | Amount Returned | Cancellation Date | Available After | Pending After | Description |
|-------------|-----------|-----------------|-------------------|-----------------|---------------|-------------|
| txn_73 | po_00txn_73 | +$868.41 | 2026-11-06 | $4,171.05 | $2,913.84 | Payout canceled - funds returned to Stripe balance |
| txn_336 | po_00txn_336 | +$566.96 | 2026-09-06 | $4,614.75 | $2,394.38 | Payout canceled - funds returned to Stripe balance |
| txn_341 | po_00txn_341 | +$422.88 | 2026-11-13 | $5,408.71 | $3,987.15 | Payout canceled - funds returned to Stripe balance |
| txn_379 | po_00txn_379 | +$802.65 | 2026-09-14 | $5,349.96 | $575.57 | Payout canceled - funds returned to Stripe balance |

### 4. Current Home Dashboard Display
- **Balance panel (9):** "-$1,874.55" in grey, no label or explanation
- **Payouts page (after 4 clicks):** "Canceled"

### 5. Current Payouts Page Display
- Payout row reads "Canceled"

### 6. Missing Information from Home
- Why the balance is negative
- Why the payout was canceled
- When payouts will start again

### 7. What Maria Needs to Understand Immediately
- Her balance is negative because refunds/disputes exceeded available funds
- A scheduled payout was canceled and its funds returned to her Stripe balance (this is why the payout shows "Canceled")
- The negative balance will be offset by future sales — no separate action required
- Payouts will resume automatically once new payments bring the balance positive

### 8. Evidence Limitations
- The CSV does **not** contain a transaction with negative `running_available_balance` (minimum is $152.46)
- The -$1,874.55 figure from the reference document does not exactly match any `running_available_balance` in the CSV
- txn_110 shows a *payout net amount* of -$1,874.05 (different field, approximate match)
- No "catering refund" is linked to a negative balance or canceled payout in the CSV
- The mechanism of "payout canceled → funds returned → balance still negative" is not fully reconstructible from transaction snapshots alone
- No recovery date or timeline can be determined from the dataset

---

## Cross-Reference with `docs/owner-messages.md`

| State | Owner Message Headline | Consistent? |
|-------|------------------------|-------------|
| `payout_scheduled` | "Your payout is on its way" | ✅ Yes — mentions $4,200 in transit, arrival date in payout details |
| `pending_only` | "Your funds are still pending" | ✅ Yes — mentions $0.00 available, funds not yet available |
| `no_payout` | "No payout is scheduled" | ✅ Yes — mentions available funds, no upcoming payout, reason not shown |
| `negative_after_refund` | "Your balance is negative after a refund" | ✅ Yes — mentions –$1,874.55, canceled payout, missing explanations |

---

## Summary Comparison Table

| State ID | Reference Label | Home Balance Panel | Payouts Page | Key Dataset Evidence | Key Missing on Home |
|----------|-----------------|-------------------|--------------|---------------------|---------------------|
| `payout_scheduled` | Payout on its way | "$312.40 available" | "$4,200.00 · In transit" (arrival date inside row) | 12 records with paid+pending; ~$4,200 approx (po_00txn_16/47) | Payout amount, arrival date, "In transit" status |
| `pending_only` | Money only pending | "$0.00 available" | "No upcoming payouts" | High-pending snapshots; no $0 avail snapshot | Pending amount, available date, reason no payout |
| `no_payout` | Nothing scheduled | "$ available" (current figure) | "No upcoming payouts" | Dozens of +avail, no payout_id rows (partial) | Reason no payout scheduled |
| `negative_after_refund` | Morning after catering refund | "-$1,874.55" (grey, no label) | "Canceled" | 4 canceled payouts (positive return); txn_110 net ≈ | Why negative, why canceled, when resumes |

---

## Notes

1. **All four state IDs preserved exactly** as defined in the reference document.
2. **No invented transactions, amounts, dates, or payout reasons** — only what is confirmed by reference document or observed in dataset.
3. **Dataset limitations acknowledged:** The CSV is a transaction log (discrete snapshots), not a continuous state record. Transient states ($0 available, negative available) may occur between logged transactions.
4. **`payout_status=paid` + `balance_status=pending`** appears together in 12 transactions; the exact Stripe lifecycle meaning is not independently verified by the dataset alone.
5. **Reference document is the authoritative source** for what Home currently displays and what is missing. Dataset provides supporting transaction-level evidence where available.
6. **Account-level settings** (payout schedule, minimum threshold, manual vs. automatic) are not in the CSV and cannot be inferred from transaction rows alone.
7. **`available_on` indicates when funds become available** — it does not independently establish a payout arrival date.