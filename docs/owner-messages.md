# Owner-Facing Payout Messages

**Task 2 Deliverable**  
Source: `docs/reconstruct-payout-states-prompt.md`

---

## State: `payout_scheduled`

**Short Headline**  
Payout on its way

**Main Message**  
Your payout of {amount} is on its way to your bank and should arrive on {arrival date}.

**Supporting Explanation**  
This payout has been created and the funds have left your available balance. The arrival date is confirmed and will be shown here.

**Relevant Status**  
- **Payout amount:** {amount}
- **Status:** In transit
- **Available balance:** Shows only funds not included in this payout
- **Arrival date:** {arrival date}

---

## State: `pending_only`

**Short Headline**  
Your money is still pending

**Main Message**  
You have {amount} in payments that are still being processed, so the money isn't available for payout yet. It should become available on {availability date}.

**Supporting Explanation**  
When a customer pays you, the funds go through a pending period before they become available for payout. All of your current funds are still in this pending period. No payout has been created because there is no available balance to send.

**Relevant Status**  
- **Available balance:** $0.00
- **Pending balance:** {amount} (available on {availability date})
- **Upcoming payouts:** None scheduled

---

## State: `no_payout`

**Short Headline**  
No payout scheduled

**Main Message**  
No payout is scheduled because {reason}. Your available balance is {available balance}.

**Supporting Explanation**  
Your account shows a positive available balance, yet no payout is scheduled. The reason is not shown on Home or the Payouts page.

**Relevant Status**  
- **Available balance:** {available balance}
- **Upcoming payouts:** None

---

## State: `negative_after_refund`

**Short Headline**  
Your payout was canceled

**Main Message**  
A refund took your balance below zero, so your scheduled payout was canceled. Once your negative balance is cleared and any pending bank withdrawal is complete, your payouts will resume on your usual schedule. Your next estimated payout date will be shown here.

**Supporting Explanation**  
Refunds or disputes can exceed your available funds, causing your balance to go negative. When this happens, a scheduled payout is canceled. The Payouts page shows the payout as "Canceled."

**Relevant Status**  
- **Available balance:** {negative balance}
- **Payout status:** Canceled
- **Next estimated payout date:** {next estimated payout date}

---