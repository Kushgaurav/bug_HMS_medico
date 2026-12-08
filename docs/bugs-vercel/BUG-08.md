# BUG-08 · A lab order entered from a visit never reaches Laboratory

## In plain language

Staff can save an order on a visit and the lab may never receive it.

## Technical details

**Page** · Medical records → Add lab order

**Evidence** · Live application API and two independent synthetic runs. [Live page](https://hms-medico-77w5.vercel.app/#emr)

### Reproduction

1. Create a fresh QA visit.
2. Use the visit's lab-order action and enter a specific QA test name.
3. Reopen the visit and look for that exact item in the Laboratory queue for the same QA patient.

**Expected** · The visit and Laboratory queue represent the same new test order.

**Actual** · The visit action succeeded and the chart retained the entry. The Laboratory list returned successfully but did not contain that test.

### Verification

- **Run 1** · QA-Suite A returned HTTP 200 for the chart write and queue read. The entry appeared only on the visit.
- **Run 2** · QA-Suite B repeated the same checks on a separate visit and again found the entry only on the visit.
