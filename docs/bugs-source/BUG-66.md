# BUG-66 · Inactive records can receive new visits

## In plain language

Staff can book or record care for patients and clinicians who no longer appear in active lists.

## Technical details

A new appointment and a new visit record were both accepted for a deactivated synthetic patient and clinician, after the pair had disappeared from the active directories. A stale selection or other client can create new care work on records that staff can no longer find through the active directories.

**Evidence in the original audit** · **High** · MongoDB confirmed, active-record policy to review

[Original audit](../audit/audit-results.md) · [Patient deactivation](../../src/modules/patients/controllers/patientController.js#L70) · [staff deactivation](../../src/modules/doctors/controllers/doctorController.js#L93) · [booking handler](../../src/modules/appointments/controllers/appointmentController.js#L12) · [visit creation](../../src/modules/emr/controllers/emrController.js#L4)
