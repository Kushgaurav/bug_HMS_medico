# BUG-62 · Punctuation in a name can prevent a match

## In plain language

Staff can copy a name exactly as displayed and still find no patient.

## Technical details

Searching a real stored name containing punctuation can miss that patient. A synthetic entry was present and matched a shorter prefix, while searching the displayed name including its punctuation returned no match.

**Evidence in the original audit** · Low · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Patient search](../../src/modules/patients/controllers/patientController.js#L20)
