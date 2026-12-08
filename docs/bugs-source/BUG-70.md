# BUG-70 · Low stock is offered to roles that cannot use it

## In plain language

A receptionist can choose a filter that then replaces inventory with a permission error.

## Technical details

Receptionists can open the ordinary medication inventory and see the Low stock option. Choosing that option sends them to a restricted workflow and replaces the inventory with an authorization error.

**Evidence in the original audit** · Low · Frontend harness and route review confirmed

[Original audit](../audit/audit-results.md) · [Inventory filter](../../public/app.js#L43) · [low-stock route](../../src/modules/pharmacy/routes/pharmacyRoutes.js#L11)
