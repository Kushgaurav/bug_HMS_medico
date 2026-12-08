# BUG-52 · A numeric-text restock can concatenate quantities

## In plain language

Adding two units can make the inventory show 102 units instead of 12.

## Technical details

**Page** · Pharmacy → Add medication stock

**Evidence** · Live application API and two independent synthetic runs. [Live page](https://hms-medico-77w5.vercel.app/#pharmacy)

### Reproduction

1. Create two QA items at the same starting stock.
2. Restock one using a numeric quantity and restock the other using the equivalent number as text in the ordinary live API request.
3. Read back both inventory records.

**Expected** · Both request representations add the same quantity, or unsupported text is rejected.

**Actual** · The API reported success for both representations. The numeric request added units while the text request concatenated the quantity onto the previous stock.

### Verification

- **Run 1** · QA-Suite A started both items at 10. Numeric 2 gave stock 12. Text 2 gave stock 102.
- **Run 2** · QA-Suite B started both at 20. Numeric 3 gave stock 23. Text 3 gave stock 203.
