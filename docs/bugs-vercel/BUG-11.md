# BUG-11 · Low stock excludes the reorder level

## In plain language

A medicine can reach its reorder point without appearing in the low-stock list.

## Technical details

**Page** · Pharmacy → Low stock

**Evidence** · Live inventory and Low stock API responses with a below-threshold control. Both independent runs used clean page state or distinct QA fixtures. [Live page](https://hms-medico-77w5.vercel.app/#pharmacy)

### Reproduction

1. Create an active QA medicine with stock 5 and reorder level 5.
2. Open the low-stock list and check for only the QA fixture.
3. Change that fixture's stock to 4 and check the same list again.

**Expected** · The item appears when its stock reaches its configured reorder threshold.

**Actual** · The item was omitted with stock 5 and appeared only after its stock fell below the threshold.

### Verification

- **Run 1** · QA-Suite A was absent at 5 and present at 4. Both list requests succeeded.
- **Run 2** · QA-Suite B used a fresh active item and produced the same boundary behavior.
