# Payout State List — Stripe Home Payout Assignment

**Task 1 Deliverable**  
Source documents:
- `Current Dashboard Home - the 11 Panels Owners See Today.md` (reference document)
- `Maria's Bakery Balance Transactions, Sep-Nov 2026 (Stripe test mode).csv` (dataset, 419 transactions)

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

### Scenario
A payout has been created and is "In transit" to the bank. Funds have moved from available balance to the payout. The arrival date is confirmed but only visible after opening the payout row (4 clicks from Home).

### Entry Conditions
- Automatic payout schedule runs
- Sufficient available balance exists
- Payout created with future `payout_arrival_date`

### Evidence

| Aspect | Classification | Details |
|--------|----------------|---------|
| State exists | ✅ Confirmed by reference document | Described as "Payout on its way" |
| Payout amount: $4,200.00 | ✅ Confirmed by reference document | Shown as "$4,200.00 · In transit" on Payouts page |
| "In transit" status | ✅ Confirmed by reference document | Explicitly shown on Payouts page |
| Arrival date only inside row | ✅ Confirmed by reference document | "The arrival date shows only after opening the row" |
| 12 transactions with `payout_status=paid` AND `balance_status=pending` | 🟦 Supported by dataset | These represent payouts created but not yet arrived (in-transit) |
| Approximate $4,200 matches | 🟨 Approximate dataset support | **po_00txn_16**: -$4,174.50, pending, arrival 2026-10-21<br>**po_00txn_47**: -$4,193.77, pending, arrival 2026-09-05 |
| Exact $4,200.00 transaction | ❌ Not independently verified | No transaction with exactly -$4,200.00 |
| Meaning of `payout_status=paid` + `balance_status=pending` | ❌ Not independently verified | Dataset shows both; interpretation requires Stripe domain knowledge |

**All 12 in-transit payouts in dataset:**
- txn_16: po_00txn_16, -$4,174.50, pending, arrival 2026-10-21, avail=$5,720.45
- txn_20: po_00txn_20, -$3,510.89, pending, arrival 2026-09-12, avail=$5,719.03
- txn_47: po_00txn_47, -$4,193.77, pending, arrival 2026-09-05, avail=$6,353.04
- txn_97: po_00txn_97, -$2,670.67, pending, arrival 2026-09-22, avail=$4,673.72
- txn_103: po_00txn_103, -$3,316.21, pending, arrival 2026-09-19, avail=$6,205.63
- txn_201: po_00txn_201, -$3,475.60, pending, arrival 2026-10-02, avail=$4,501.43
- txn_209: po_00txn_209, -$2,738.90, pending, arrival 2026-09-13, avail=$4,979.16
- txn_215: po_00txn_215, -$3,187.99, pending, arrival 2026-09-26, avail=$817.55
- txn_224: po_00txn_224, -$1,806.54, pending, arrival 2026-09-20, avail=$919.77
- txn_256: po_00txn_256, -$1,705.35, pending, arrival 2026-10-11, avail=$535.70
- txn_258: po_00txn_258, -$4,042.19, pending, arrival 2026-09-19, avail=$5,836.00
- txn_419: po_00txn_419, -$3,621.75, pending, arrival 2026-09-08, avail=$4,815.00

### Current Home Dashboard Display
- **Balance panel (9):** "$312.40 available" (shows only available balance)
- **Payouts page (after 4 clicks):** "$4,200.00 · In transit" row; arrival date inside row

### Missing Information on Home
- Payout amount ($4,200.00)
- Arrival date
- "In transit" status indicator

### Owner Action
- **None** — wait for arrival. (Per reference document only)

---

## State 2: `pending_only`

**Reference document label:** "Money only pending"

### Scenario
All funds are pending (not yet available for payout). Available balance shows $0.00. No payout exists or is scheduled.

### Entry Conditions
- Recent charges where all `available_on` dates are in the future
- No funds have reached availability yet
- No payout created

### Evidence

| Aspect | Classification | Details |
|--------|----------------|---------|
| State exists | ✅ Confirmed by reference document | Described as "Money only pending" |
| Balance panel shows "$0.00 available" | ✅ Confirmed by reference document | Literal text on screen |
| Payouts page shows "No upcoming payouts" | ✅ Confirmed by reference document | Literal text on screen |
| Pending amount and date missing | ✅ Confirmed by reference document | Listed under "What is missing" |
| CSV contains $0.00 available balance snapshot | ❌ Not independently verified | Minimum `running_available_balance` in CSV = $152.46 (txn_144) |
| Many transactions with high pending, low available | 🟦 Supported by dataset | Examples:<br>• txn_7: avail=$369.27, pending=$5,299.77 (94% pending)<br>• txn_32: avail=$1,136.87, pending=$2,215.66<br>• txn_33: avail=$3,759.68, pending=$5,031.84<br>• txn_404: avail=$222.31, pending=$4,351.03 |
| Transient state between transactions | 🟨 Approximate dataset support | Dataset captures discrete snapshots; $0 available would occur between transactions when pending clears but new charges haven't become available |

### Current Home Dashboard Display
- **Balance panel (9):** "$0.00 available" with "View" link
- **Payouts page (after 4 clicks):** "No upcoming payouts"

### Missing Information on Home
- Pending amount
- Date funds become available
- Reason no payout is scheduled

### Owner Action
- **Wait for funds to become available; check payout schedule settings.** (Per reference document only)

---

## State 3: `no_payout`

**Reference document label:** "Nothing scheduled"

### Scenario
Positive available balance exists. No payout is scheduled or in transit.

### Entry Conditions
- Available balance > $0
- No payout created (reason not specified in sources)

### Evidence

| Aspect | Classification | Details |
|--------|----------------|---------|
| State exists | ✅ Confirmed by reference document | Described as "Nothing scheduled" |
| Balance panel shows "$ available" (current figure) | ✅ Confirmed by reference document | Literal text on screen |
| Payouts page shows "No upcoming payouts" | ✅ Confirmed by reference document | Literal text on screen |
| Reason why no payout is scheduled | ✅ Confirmed by reference document (missing) | Listed under "What is missing: Any reason why no payout is scheduled" |
| Dozens of transactions with positive available balance, no payout_id | 🟦 Supported by dataset | Examples (all show no payout_id column):<br>• txn_1: avail=$4,029.49<br>• txn_4: avail=$5,656.62<br>• txn_10: avail=$5,014.40<br>• txn_11: avail=$3,966.21<br>• txn_12: avail=$6,670.44<br>• txn_14: avail=$821.13 |
| Proof no upcoming payout exists at those moments | ❌ Not independently verified | Dataset shows no payout_id on *that* transaction row; cannot prove no payout was created later |
| Automatic payouts disabled / minimum threshold | ❌ Not independently verified | Not observable in dataset |

### Current Home Dashboard Display
- **Balance panel (9):** "$ available" (showing current available figure only)
- **Payouts page (after 4 clicks):** "No upcoming payouts"

### Missing Information on Home
- Reason why no payout is scheduled

### Owner Action
- **Not specified in sources.** (Reference document lists missing reason but no action)

---

## State 4: `negative_after_refund`

**Reference document label:** "Morning after the catering refund"

### Scenario
Balance is negative after refunds/disputes. A scheduled payout was canceled. Funds returned to Stripe balance.

### Entry Conditions
- Refunds/disputes exceed available balance
- Scheduled payout canceled as a result
- Balance goes negative (or drops below zero)

### Evidence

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
| Catering refund as specific trigger | ❌ Not independently verified | No "catering refund" linked to negative balance or canceled payout in CSV |
| Recovery timeline / owner action | ❌ Not independently verified | Not in dataset |

### Current Home Dashboard Display
- **Balance panel (9):** "-$1,874.55" in grey, no label or explanation
- **Payouts page (after 4 clicks):** "Canceled"

### Missing Information on Home
- Why the balance is negative
- Why the payout was canceled
- When payouts will start again

### Owner Action
- **Not specified in sources.** (Reference document lists missing explanations but no action)

---

## Summary Comparison Table

| State ID | Reference Label | Home Balance Panel | Payouts Page | Dataset Evidence | Key Missing on Home |
|----------|-----------------|-------------------|--------------|------------------|---------------------|
| `payout_scheduled` | Payout on its way | "$312.40 available" | "$4,200.00 · In transit" (arrival date inside row) | 12 in-transit payouts; ~$4,200 approx (po_00txn_16/47) | Payout amount, arrival date, "In transit" status |
| `pending_only` | Money only pending | "$0.00 available" | "No upcoming payouts" | High-pending snapshots; no $0 avail snapshot | Pending amount, available date, reason no payout |
| `no_payout` | Nothing scheduled | "$ available" (current figure) | "No upcoming payouts" | Dozens of +avail, no payout_id rows (partial) | Reason no payout scheduled |
| `negative_after_refund` | Morning after catering refund | "-$1,874.55" (grey, no label) | "Canceled" | 4 canceled payouts (positive return); txn_110 net ≈ | Why negative, why canceled, when resumes |

---

## Notes

1. **All four state IDs preserved exactly** as defined in the reference document.
2. **No invented transactions, amounts, dates, or owner actions** — only what is confirmed by reference document or observed in dataset.
3. **Dataset limitations acknowledged:** The CSV is a transaction log (discrete snapshots), not a continuous state record. Transient states ($0 available, negative available) may occur between logged transactions.
4. **`payout_status=paid` + `balance_status=pending`** appears together in 12 transactions; the exact Stripe lifecycle meaning is not independently verified by the dataset alone.
5. **Reference document is the authoritative source** for what Home currently displays and what is missing. Dataset provides supporting transaction-level evidence where available.