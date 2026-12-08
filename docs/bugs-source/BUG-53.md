# BUG-53 · Retrying one payment can count it twice

## In plain language

A retry of the same receipt can increase the amount recorded as paid.

## Technical details

Retrying a payment can count the same receipt twice. Two sequential submissions of the same 25-unit card payment and reference produced two ledger entries and recorded 50 paid on a 100-unit invoice.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Payment handler](../../src/modules/billing/controllers/billingController.js#L104) · [payment reference](../../src/modules/billing/models/Invoice.js#L15)
