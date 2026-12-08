# BUG-66 · A booking can use an inactive patient and clinician

## In plain language

The portal can book a new visit for a patient and clinician who have already been taken out of active use.

## Technical details

**Page** · Patients, Care team, and Appointments → Book appointment

**Evidence** · Two independent live API workflows using only newly created synthetic records. [Live page](https://hms-medico-77w5.vercel.app/#appointments)

### Reproduction

1. Create a QA patient and QA clinician.
2. Deactivate both owned records and verify each is inactive.
3. Submit a new appointment for those same two records and reopen it.

**Expected** · The booking is rejected because the participants are inactive.

**Actual** · The appointment was created and reread as Scheduled with the same inactive patient and clinician.

### Verification

- **Run 1** · Both fixtures reread with `isActive: false`. The 31 December booking at 11:00–11:15 returned HTTP 201 and remained Scheduled.
- **Run 2** · A separate inactive pair reproduced the same result with an independent 1 January booking at 11:00–11:15.
