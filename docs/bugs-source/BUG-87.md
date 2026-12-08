# BUG-87 · Two stock additions can lose one update

## In plain language

When two staff add stock, one addition can disappear from the final quantity.

## Technical details

Concurrent Add stock operations can lose one replenishment. Two staff added two and three units to ten units of stock. Both submissions succeeded, but the recorded stock was twelve.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Restock handler](../../src/modules/pharmacy/controllers/pharmacyController.js#L56)
