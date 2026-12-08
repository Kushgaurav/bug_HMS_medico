# BUG-43 · A stopped response can leave a form waiting

## In plain language

A form can stay disabled after part of the server response stops arriving.

## Technical details

A request can remain pending after the configured timeout once its headers arrive. The client clears the timer before reading the response body. With a body that stopped arriving, the request stayed pending with its timeout already removed. An affected form can stay disabled while waiting.

**Evidence in the original audit** · Medium · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [HTTP client](../../public/app.js#L65) · [form submission feedback](../../public/app.js#L358)
