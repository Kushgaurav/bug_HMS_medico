# BUG-93 · Appointment notes are blank when opened for editing

## In plain language

An existing note can be hidden in the form and retained after a user tries to clear it.

## Technical details

The appointment status form opens with blank notes even when the visit has a saved note. Leaving the field blank and saving keeps the old note. The API accepted an explicit clear, so the normal editor can mislead staff into thinking they removed a stale note.

**Evidence in the original audit** · Medium · MongoDB and frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Appointment status form](../../public/app.js#L296) · [blank field handling](../../public/app.js#L221) · [status and notes update](../../src/modules/appointments/controllers/appointmentController.js#L183)
