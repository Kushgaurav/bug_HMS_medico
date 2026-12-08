# BUG-32 · A lab order can identify two different tests

## In plain language

The test named on an order can differ from the catalog test actually selected.

## Technical details

**Page** · Laboratory → Order test

**Evidence** · Live application API and two independent synthetic runs. [Live page](https://hms-medico-77w5.vercel.app/#lab)

### Reproduction

1. Use two active QA tests with different names.
2. Create a QA lab order that selects the first catalog test and uses the second test's name.
3. Reopen the order and compare its saved catalog reference and name.

**Expected** · The name corresponds to the selected catalog test, or the order is rejected.

**Actual** · The saved order retained the first test's catalog reference alongside the second test's name.

### Verification

- **Run 1** · QA-Suite A read back the selected catalog ID and the other test's name.
- **Run 2** · QA-Suite B reproduced the conflicting values with a different pair of QA tests.
