# BUG-18 · Expired medicine can be dispensed

## In plain language

The app can record giving out medicine whose expiry date has passed.

## Technical details

**Page** · Pharmacy → Dispensing

**Evidence** · Live application API with a saved dispense and inventory readback. Both independent runs used clean page state or distinct QA fixtures. [Live page](https://hms-medico-77w5.vercel.app/#dispenses)

### Reproduction

1. Create an active QA medication that expired on 1 January 2025 and has five units in stock.
2. Dispense one unit to a QA patient.
3. Verify the saved dispense and reopen the medication's inventory.

**Expected** · The app rejects the expired medication and leaves stock unchanged.

**Actual** · The app saved the dispense and reduced stock from five units to four.

### Verification

- **Run 1** · QA-Suite A returned HTTP 201 and retained a dispense record. Stock reread as 4.
- **Run 2** · QA-Suite B used a different QA medication and patient and produced the same outcome.
