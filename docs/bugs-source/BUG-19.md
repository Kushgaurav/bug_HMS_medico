# BUG-19 · Repeating a medicine can miscount its stock

## In plain language

Entering the same medicine on two dispense lines can record more medicine than was deducted.

## Technical details

A dispense with the same medication on multiple lines checks each line against the original stock. Starting with five units, a single successful dispense recorded seven units issued and left two units in stock. Each line used a separate snapshot of the same inventory record.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Dispense form](../../public/app.js#L44) · [stock checks and writes](../../src/modules/pharmacy/controllers/pharmacyController.js#L100)
