# BUG-19 · Repeated medication lines can dispense more than available

## In plain language

One dispense can claim seven units were given out even though only five existed.

## Technical details

**Page** · Pharmacy → Dispensing

**Evidence** · Live application API and two independent synthetic runs. [Live page](https://hms-medico-77w5.vercel.app/#dispenses)

### Reproduction

1. Create an active, unexpired QA medicine with stock 5.
2. Submit one dispense for a QA patient containing that medicine on two lines with quantities 4 and 3.
3. Read the saved dispense and then the remaining stock.

**Expected** · The combined quantity of seven is rejected and stock remains five.

**Actual** · The server saved seven units as issued and reported two remaining in inventory.

### Verification

- **Run 1** · QA-Suite A returned HTTP 201 and read back stock 2 after issuing 7 from 5.
- **Run 2** · QA-Suite B used another new medicine and patient. It again saved 7 issued and left stock 2.
