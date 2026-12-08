# BUG-53 · Retrying one payment counts the receipt twice

## In plain language

A second submission of the same payment can lower the amount due twice.

## Technical details

**Page** · Billing → Record payment

**Evidence** · Live application API and two independent synthetic runs. [Live page](https://hms-medico-77w5.vercel.app/#billing)

### Reproduction

1. Create an unpaid QA invoice.
2. Record one manual QA cash ledger entry with a unique reference.
3. Repeat the same ledger entry sequentially with the exact same reference, then reread the invoice.

**Expected** · Repeating the same receipt leaves one ledger entry and the original remaining balance.

**Actual** · Both requests succeeded. The ledger stored two copies of the same reference and the balance dropped for each.

### Verification

- **Run 1** · QA-Suite A invoiced 100 and repeated a payment of 25. The balance moved from 75 to 50 and both receipts were stored.
- **Run 2** · QA-Suite B invoiced 120 and repeated a payment of 30. The balance moved from 90 to 60 and both receipts were stored.
