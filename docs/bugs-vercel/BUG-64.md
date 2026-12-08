# BUG-64 · A medication edit can set a negative dispensing charge

## In plain language

An item can issue with a negative price even though the app rejects that price when adding it.

## Technical details

**Page** · Pharmacy → Medication edit and Dispensing

**Evidence** · Live application API and two independent synthetic runs. [Live page](https://hms-medico-77w5.vercel.app/#pharmacy)

### Reproduction

1. Try creating a QA medicine with price −2. Then create it with a positive price.
2. Edit that QA medicine to price −2.
3. Dispense one unit for a QA patient and inspect the total.

**Expected** · The edit rejects the negative price, as creation does, and dispensing never assigns that negative charge.

**Actual** · Creation with a negative price was rejected, but the edit succeeded. The one-unit dispense recorded a total of −2.

### Verification

- **Run 1** · QA-Suite A observed HTTP 400 on creation, HTTP 200 on the edit, and HTTP 201 with total −2 on dispensing.
- **Run 2** · QA-Suite B repeated the same three outcomes on another QA medicine. Both positive catalog prices were restored afterwards.
