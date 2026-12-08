# BUG-07 · Invoice calculation ignores quantity

## In plain language

A bill for several units can charge for only one.

## Technical details

**Page** · Billing → Create invoice

**Evidence** · Live application API with readback. Both independent runs used clean page state or distinct QA fixtures. [Live page](https://hms-medico-77w5.vercel.app/#billing)

### Reproduction

1. Start a new invoice for a QA patient.
2. Enter one line with quantity 3 and unit price 50, without tax or discount.
3. Save and reopen the invoice.

**Expected** · The line amount, subtotal, total and initial balance are all 150.

**Actual** · The request stored quantity 3 and price 50, but calculated all four amounts as 50.

### Verification

- **Run 1** · QA-Suite A returned HTTP 201; HTTP 200 readback retained quantity 3 and total 50.
- **Run 2** · QA-Suite B on a different new patient returned HTTP 201 and independently read back a total of 50.
