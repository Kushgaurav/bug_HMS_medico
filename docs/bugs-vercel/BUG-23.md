# BUG-23 · An excessive discount creates a negative invoice

## In plain language

A bill can show that a patient owes a negative amount.

## Technical details

**Page** · Billing → Create invoice

**Evidence** · Live application API with readback of unpaid status and balance. Both independent runs used clean page state or distinct QA fixtures. [Live page](https://hms-medico-77w5.vercel.app/#billing)

### Reproduction

1. Create a new QA invoice with one positive-price line.
2. Enter a discount larger than the line amount plus tax.
3. Save and reopen the invoice.

**Expected** · The app rejects the discount or prevents a negative amount due.

**Actual** · The saved invoice was Unpaid and both total and balance were negative.

### Verification

- **Run 1** · QA-Suite A saved 50 plus zero tax minus a 60 discount as −10.
- **Run 2** · QA-Suite B saved 80 plus 5 tax minus a 100 discount as −15.
