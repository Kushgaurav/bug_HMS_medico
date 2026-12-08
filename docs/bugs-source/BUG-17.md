# BUG-17 · Overlapping payments can disagree with the balance

## In plain language

Two payments can be recorded while the invoice balance reflects a different amount.

## Technical details

Concurrent partial payments can leave the invoice ledger and balance inconsistent. With two staff submissions reading the same 100-unit balance, both payments succeeded. The saved ledger contained 120 in payments, while the invoice reported 60 paid and 40 due.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Payment handler](../../src/modules/billing/controllers/billingController.js#L104)
