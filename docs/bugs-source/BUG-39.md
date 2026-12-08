# BUG-39 · A zero-due invoice can stay unpaid

## In plain language

A fully discounted invoice can remain in the list of bills that need payment.

## Technical details

A fully discounted invoice with zero due appears in the unpaid queue. This inflates outstanding invoice counts and sends staff to records with nothing to collect.

**Evidence in the original audit** · Medium · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Initial invoice status](../../src/modules/billing/controllers/billingController.js#L47) · [outstanding billing queue](../../public/workspace.js#L244)
