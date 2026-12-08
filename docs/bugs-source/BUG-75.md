# BUG-75 · Disabled catalog entries cannot be reopened to reactivate

## In plain language

Once staff deactivate an item, the catalog no longer shows how to bring it back.

## Technical details

Deactivating a medication or lab test removes it from its catalog list. The edit form supports both Active and Inactive, but the list has no way to display inactive entries and reach that form. Both synthetic entries could still be restored through the API.

**Evidence in the original audit** · Medium · MongoDB and frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Catalog and edit controls](../../public/app.js#L42) · [catalog visibility option](../../public/app.js#L54) · [test list](../../src/modules/lab/controllers/labController.js#L20) · [medication list](../../src/modules/pharmacy/controllers/pharmacyController.js#L20)
