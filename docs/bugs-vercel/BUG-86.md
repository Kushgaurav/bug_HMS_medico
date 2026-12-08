# BUG-86 · A deactivated medicine can still be dispensed

## In plain language

Taking a medicine out of the catalog does not stop an existing selection from being issued.

## Technical details

**Page** · Pharmacy → Inventory and Dispensing

**Evidence** · Live application API with deactivation, saved dispense, and inventory readback. Both independent runs used clean page state or distinct QA fixtures. [Live page](https://hms-medico-77w5.vercel.app/#dispenses)

### Reproduction

1. Create an active QA medication with five units and a future expiry date.
2. Deactivate that same item and retain its original selection for the dispense.
3. Submit a one-unit dispense for a QA patient and reread the stock.

**Expected** · The live dispense rejects the inactive item and preserves all five units.

**Actual** · The dispense saved successfully while the item was inactive, and stock fell to four units.

### Verification

- **Run 1** · QA-Suite A confirmed the inactive state, HTTP 201 from dispensing, and stock 4 on reread.
- **Run 2** · QA-Suite B used a fresh item and patient and had the same saved result.
