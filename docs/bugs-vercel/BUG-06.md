# BUG-06 · A second prescription deletes the first

## In plain language

Adding another prescription can remove an existing instruction from the visit.

## Technical details

**Page** · Medical records → Visit prescriptions

**Evidence** · Live application API with readback. Both independent runs used clean page state or distinct QA fixtures. [Live page](https://hms-medico-77w5.vercel.app/#emr)

### Reproduction

1. Create a new QA encounter and add one QA prescription.
2. Reopen the visit and confirm the first prescription is stored.
3. Add a different QA prescription to the same encounter and reopen it.

**Expected** · Both prescriptions remain in the visit.

**Actual** · Both requests returned success, but only the second prescription remained.

### Verification

- **Run 1** · QA-Suite A had one first prescription before the second save, then a list of one containing only the second.
- **Run 2** · QA-Suite B used a different encounter and again retained only the second prescription after both saves.
