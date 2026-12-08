# BUG-33 · A lab result can be saved before collection

## In plain language

The portal can show a test result even though nobody has recorded collecting the sample.

## Technical details

**Page** · Laboratory → Lab orders

**Evidence** · Live application API with order state and result readback. Both independent runs used clean page state or distinct QA fixtures. [Live page](https://hms-medico-77w5.vercel.app/#lab)

### Reproduction

1. Create a new QA lab order and confirm it is Ordered.
2. Without collecting a sample, submit a QA result for that order.
3. Reopen the order and check the stored result and status.

**Expected** · The result entry is rejected until the sample collection is recorded.

**Actual** · The result save succeeded and the result was readable on an order still in Ordered status, with no collection timestamp.

### Verification

- **Run 1** · QA-Suite A used a newly ordered test and persisted a result without a collection event.
- **Run 2** · QA-Suite B repeated the same sequence on a new order and again persisted a result while Ordered.
