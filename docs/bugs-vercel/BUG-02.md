# BUG-02 · A saved lab result stays in Sample collected

## In plain language

A test can still look unfinished after the lab saves its result.

## Technical details

**Page** · Laboratory → Lab orders

**Evidence** · Live application API with readback. Both independent runs used clean page state or distinct QA fixtures. [Live page](https://hms-medico-77w5.vercel.app/#lab)

### Reproduction

1. Create a lab order for a new QA patient and QA catalog test.
2. Collect the sample and verify the order shows Sample collected.
3. Save a nonempty result, then reopen the same order.

**Expected** · The result is stored and the order moves out of Sample collected into Completed.

**Actual** · The result saved successfully and was present after reopening, but the status remained Sample collected.

### Verification

- **Run 1** · QA-Suite A went from Ordered to Sample collected. The result save returned HTTP 200 and reread still showed Sample collected.
- **Run 2** · QA-Suite B followed the same transitions on a different order. The reread again held the result and Sample collected status.
