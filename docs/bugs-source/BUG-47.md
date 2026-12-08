# BUG-47 · Low stock can ignore search and category

## In plain language

Pharmacy can show items outside the search or category the user chose.

## Technical details

Pharmacy silently ignores medication search and category filters in the Low stock view. The same filters narrowed the ordinary inventory list to one synthetic item, while Low stock returned that item and an unrelated item.

**Evidence in the original audit** · Medium · MongoDB and frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Inventory request](../../public/app.js#L165) · [inventory search](../../src/modules/pharmacy/controllers/pharmacyController.js#L20) · [low-stock query](../../src/modules/pharmacy/controllers/pharmacyController.js#L76)
