# BUG-95 · Keeping an edit open can leave focus on a hidden control

## In plain language

After dismissing a warning, a keyboard user can lose their place in the form.

## Technical details

The unsaved-changes warning moves focus to its controls. Choosing **Keep editing** hides the warning while leaving focus without a visible form destination. Keyboard users can lose their place in the edit dialog.

**Evidence in the original audit** · Low · Frontend keyboard-event harness confirmed

[Original audit](../audit/audit-results.md) · [Warning focus](../../public/workspace.js#L231) · [Keep editing handler](../../public/app.js#L325)
