# BUG-54 · Partial patient updates erase untouched contact and insurance fields

## In plain language

Changing a phone number or an insurance date can delete other saved information.

## Technical details

**Page** · Patients → Edit details

**Evidence** · Live application API and two independent synthetic runs. [Live page](https://hms-medico-77w5.vercel.app/#patients)

### Reproduction

1. Save full synthetic emergency-contact and insurance groups on a QA patient.
2. Submit a partial update with only the contact phone and insurance expiry.
3. Reopen the patient and compare both groups with the original values.

**Expected** · The phone and date change. Untouched contact and insurance values remain.

**Actual** · The new phone and expiry were stored. The saved contact name, relationship, insurer and policy number were removed.

### Verification

- **Run 1** · QA-Suite A verified both groups before the partial update and all four omissions after the HTTP 200 save.
- **Run 2** · QA-Suite B reproduced the same omissions and correctly changed phone and expiry on a separate synthetic patient.
