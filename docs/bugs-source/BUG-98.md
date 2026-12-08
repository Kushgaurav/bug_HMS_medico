# BUG-98 · Catalog search misses displayed codes or brands

## In plain language

Typing an identifier visible in the list can return no result.

## Technical details

Catalog search misses identifiers a user can see in the results. Synthetic lab tests could be found by name but not by their displayed test code, and medications could be found by name but not by their displayed brand.

**Evidence in the original audit** · Low · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Lab catalog filtering](../../src/modules/lab/controllers/labController.js#L20) · [medication catalog filtering](../../src/modules/pharmacy/controllers/pharmacyController.js#L20) · [catalog columns](../../public/app.js#L42)
