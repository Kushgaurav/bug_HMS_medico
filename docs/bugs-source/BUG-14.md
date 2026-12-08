# BUG-14 · Billing Total repeats the balance

## In plain language

The bill list can show the amount still owed where it should show the original total.

## Technical details

The billing list renders the remaining balance in both the **Total** and **Balance** columns. Partial payments make the original amount disappear from the list.

**Evidence in the original audit** · Medium · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Billing table columns](../../public/app.js#L45)
