# BUG-03 · The appointment service saves reversed times

## In plain language

A visit can be booked to end before it starts.

## Technical details

**Page** · Appointments → Book appointment

**Evidence** · Live application API with readback. Both independent runs used clean page state or distinct QA fixtures. [Live page](https://hms-medico-77w5.vercel.app/#appointments)

### Reproduction

1. Use a newly created QA patient and QA clinician with a free date.
2. Book start 11:00 and end 10:30.
3. Reopen the saved appointment.

**Expected** · The booking is rejected and the end-time field is identified.

**Actual** · The appointment was created and remained Scheduled with start 11:00 and end 10:30.

### Verification

- **Run 1** · QA-Suite A reproduced on 22 December 2026 with create HTTP 201 and readback HTTP 200.
- **Run 2** · QA-Suite B reproduced on 24 December 2026 with a fresh QA clinician and the same stored times.
