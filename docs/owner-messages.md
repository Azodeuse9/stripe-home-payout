# Owner-Facing Payout Messages

**Task 2 Deliverable**  
Source: `docs/payout-state-list.md` and `Current Dashboard Home - the 11 Panels Owners See Today.md`

---

## State: `payout_scheduled`

**Short Headline**  
Your payout is on its way

**Main Message**  
A payout of **$4,200.00** is **in transit** to your bank account.

**Supporting Explanation**  
This payout has been created and the funds have left your available balance. The arrival date is confirmed and can be viewed by opening the payout details on the Payouts page (4 clicks from Home).

**Relevant Status**  
- **Payout amount:** $4,200.00  
- **Status:** In transit  
- **Available balance:** Shows only funds not included in this payout  
- **Arrival date:** Available in payout details  

**Suggested Owner Action**  
No action required — the payout is on its way.

---

## State: `pending_only`

**Short Headline**  
Your funds are still pending

**Main Message**  
You have **$0.00 available** right now because your recent payments are still pending and have not yet become available.

**Supporting Explanation**  
When a customer pays you, the funds go through a pending period before they become available for payout. All of your current funds are still in this pending period. No payout has been created because there is no available balance to send.

**Relevant Status**  
- **Available balance:** $0.00  
- **Pending balance:** Funds are pending (amount and available date not shown here)  
- **Upcoming payouts:** None scheduled  

**Suggested Owner Action**  
Wait for funds to become available; check your payout schedule settings.

---

## State: `no_payout`

**Short Headline**  
No payout is scheduled

**Main Message**  
You have available funds in your Stripe balance, but no upcoming payout is listed.

**Supporting Explanation**  
Your account shows a positive available balance, yet the Payouts page shows "No upcoming payouts." The reason no payout is scheduled is not shown on Home or the Payouts page.

**Relevant Status**  
- **Available balance:** [current amount shown on screen]  
- **Upcoming payouts:** None  

**Suggested Owner Action**  
Not specified in source.

---

## State: `negative_after_refund`

**Short Headline**  
Your balance is negative after a refund

**Main Message**  
Your Stripe balance is **–$1,874.55** and a scheduled payout was canceled.

**Supporting Explanation**  
Refunds or disputes can exceed your available funds, causing your balance to go negative. When this happens, a scheduled payout may be canceled. The Payouts page shows the payout as "Canceled." The reference document notes that why the balance is negative, why the payout was canceled, and when payouts will resume are not explained on Home.

**Relevant Status**  
- **Available balance:** –$1,874.55  
- **Payout status:** Canceled  
- **Why negative / why canceled / when payouts resume:** Not explained on Home  

**Suggested Owner Action**  
Not specified in source.