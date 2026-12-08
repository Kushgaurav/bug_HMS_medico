# BUG-54 · Editing one contact detail can erase others

## In plain language

Changing an emergency phone or insurance date can remove information that was left untouched.

## Technical details

A partial patient update can erase emergency contact and insurance details. Updating the contact phone dropped the contact name and relationship. Updating the insurance expiry dropped the provider and policy number. Both groups were accepted as partial input and saved as complete replacements.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Patient update validation](../../src/modules/patients/validators/patientValidator.js#L19) · [patient update](../../src/modules/patients/controllers/patientController.js#L55)
