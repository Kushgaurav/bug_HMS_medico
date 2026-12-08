# BUG-67 · A name correction leaves appointments under the old name

## In plain language

The chart and appointment list can disagree about the patient's current name.

## Technical details

Correcting a patient's name updates the chart but leaves a scheduled appointment under the old name. Live appointment lists and dashboards display the stored booking snapshot, so staff can see two names for the same patient.

**Evidence in the original audit** · Medium · MongoDB and source confirmed

[Original audit](../audit/audit-results.md) · [Patient update](../../src/modules/patients/controllers/patientController.js#L55) · [booking snapshot](../../src/modules/appointments/controllers/appointmentController.js#L43) · [appointment list](../../public/app.js#L39)
