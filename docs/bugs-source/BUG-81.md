# BUG-81 · A payment can reopen a cancelled bill

## In plain language

If the two actions overlap, a cancelled invoice can end up showing a partial payment state.

## Technical details

An in-flight payment can reopen an invoice after a cancellation succeeds. The cancellation and payment both reported success in the controlled test. The final record held the payment and had switched from Cancelled to Partial, returning a voided invoice to active billing work.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Payment handler](../../src/modules/billing/controllers/billingController.js#L104) · [cancellation handler](../../src/modules/billing/controllers/billingController.js#L138)
