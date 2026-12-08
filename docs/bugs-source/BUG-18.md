# BUG-18 · Expired medicine can be dispensed

## In plain language

The app can record giving out medicine that is past its expiry date.

## Technical details

The pharmacy accepts a dispense for a medication with an expiry date already in the past. The test recorded the dispense and reduced stock from five units to four.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Expiry field](../../src/modules/pharmacy/models/Drug.js#L13) · [dispense checks](../../src/modules/pharmacy/controllers/pharmacyController.js#L100)
