# BUG-88 · A linked lab order is missing from its visit

## In plain language

Staff can have a result in Laboratory that is missing from the visit the order belongs to.

## Technical details

**Page** · Laboratory → Lab orders and Medical records → Visit

**Evidence** · Live application API with a direct order-to-visit association check. Both independent runs used clean page state or distinct QA fixtures. [Live page](https://hms-medico-77w5.vercel.app/#lab)

### Reproduction

1. Create a new QA visit and a standalone QA lab order linked to that exact visit.
2. Collect its sample and save a result.
3. Reopen the order and the visit, and compare the order's visit link with the visit's lab-order list.

**Expected** · The linked order is represented on the visit as well as in Laboratory.

**Actual** · The lab order retained the exact visit reference and the saved result. The corresponding visit's lab-order list was empty.

### Verification

- **Run 1** · QA-Suite A confirmed the order-to-visit reference and a zero-length lab-order list on the visit.
- **Run 2** · QA-Suite B repeated the same comparison on a separate QA patient and visit with the same outcome.
