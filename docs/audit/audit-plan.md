# HMS-Medico  audit plan

Start with the existing Node.js tests and static checks. Then use a local copy with synthetic hospital data to check whether the application enforces access rules and keeps patient, clinical, inventory, and billing records consistent.

## 1. Set up the local environment

HMS-Medico is an Express application with MongoDB and a browser frontend served from `public/`. Use this repository and a disposable test database. Record the commit, Node.js version, database version, and test mode with each run. Keep the test instance local and use synthetic records and separate test accounts.

This laptop has Node.js and npm on Windows. Kali WSL 2 has a Linux Node.js binary, Git, curl, Semgrep, Gitleaks, and a reachable Docker daemon. The Windows checkout is available in Kali at `/mnt/c/userData/hospital/HMS-Medico`. Use the mounted checkout for source checks and a separate Linux checkout for Linux npm installs. Kali currently resolves `npm` to the Windows installation, so install native npm before installing Linux dependencies. [Microsoft WSL development setup](https://learn.microsoft.com/en-us/windows/wsl/setup/environment)

For the baseline, run from the project root in PowerShell. The existing tests start their own HTTP server or use fixtures and stubs.

```powershell
git rev-parse --short HEAD
node --version
node --check src/server.js
npm.cmd test
```

For database-backed checks, run the app and database together in Kali. This option uses the Docker daemon already available on the laptop.

```powershell
wsl.exe -d kali-linux
```

```bash
sudo apt update
sudo apt install npm
/usr/bin/npm --version
git clone --no-local /mnt/c/userData/hospital/HMS-Medico "$HOME/hms-medico-audit"
cd "$HOME/hms-medico-audit"
git rev-parse --short HEAD
/usr/bin/npm ci
docker run --detach --name hms-medico-audit-mongo \
  --publish 127.0.0.1:27018:27017 mongodb/mongodb-community-server:9.0-ubi9-slim
cp -n .env.example .env
```

Use an unused destination for the clone and a free local port for MongoDB. The clone includes committed code. If testing uncommitted work, copy the relevant source changes separately and record them. Use a MongoDB version that matches the intended deployment when validating database-specific behavior. [MongoDB Community on Docker](https://www.mongodb.com/docs/manual/administration/install-community-docker/)

In the Linux copy's `.env`, set `PORT=3100`, `MONGODB_URI=mongodb://127.0.0.1:27018/hms_medico_audit`, `LAB_MODE=false`, and `SEED_DEMO=true`. Generate a fresh `JWT_SECRET` for this copy. Start the app with `node src/server.js` after MongoDB starts. From another Kali shell, check `http://127.0.0.1:3100/health` and `http://127.0.0.1:3100/ready` with curl. Open `http://localhost:3100` from Windows for browser checks if WSL localhost forwarding is available. Normal login and role checks require `LAB_MODE=false`. Create synthetic accounts for the required roles because demo seeding supplies records only. [Repository setup and demo data](../../README.md#demo-data)

Run source checks and the baseline first if the database or browser setup is pending. Mark database-backed coverage pending until the test database and accounts are ready.

## 2. Find bugs and security gaps

| Method | What to check | Evidence to keep |
| --- | --- | --- |
| Existing tests and coverage review | Review `test/frontend.test.js` and `test/operations.test.js` for coverage of route wiring, forms, error handling, readiness, and demo data. Identify which workflows still need a real database or browser. | Test result, failed assertion, and any remaining coverage gap. |
| Manual source review | Trace routes through shared authentication, authorization and validation middleware, then through controllers, MongoDB queries, and response fields. Review stored clinical text where it renders in the browser. | File and line, expected rule, and the code path enforcing it. |
| Static analysis | Run Semgrep against server and browser JavaScript to flag insecure code patterns. Verify alerts in context before filing them. | Rule, file and line, and review decision. |
| Dependency review | Use `npm audit` to check known advisories for dependencies in `package-lock.json`. Review production dependencies first and check the installed version, dependency path, and whether the affected feature is used. | Advisory, installed version, dependency path, and available fixed version. |
| Secret scanning | Use Gitleaks on Git history with redacted output. Review deployment configuration and the status of secrets through the project's approved secret store. | Location, type, and remediation status. Keep secret values out of reports. |
| Browser workflow review | Use DevTools Network and Console during normal use of the local app. Compare UI results, API status, and saved records. Check loading states, empty lists, field errors, and keyboard navigation through forms. | Browser, role, sanitized screenshot, HTTP status, and `X-Request-ID` when available. |
| Integration and data consistency | Exercise supported workflows against the isolated MongoDB database. Check boundaries, state transitions, retry behavior, and a small number of simultaneous submissions using synthetic data. | Expected and actual state, fixture names, and the regression check to add. |
| Passive HTTP review | If DevTools is insufficient, install ZAP on Windows and use its passive scanner to observe normal browsing of the local app. Check security headers, caching of sensitive responses, and error details. | Alert and a sanitized response summary. [ZAP Passive Scanner](https://www.zaproxy.org/docs/desktop/addons/passive-scanner/) |

Run the static and secret checks from the Windows checkout as mounted in Kali. Both tools already resolve in Kali, so start with the installed copies.

```bash
cd /mnt/c/userData/hospital/HMS-Medico
semgrep scan --config p/javascript --metrics=off src public
gitleaks git --redact=100 .
```

If a fresh Kali setup needs these tools, use `pipx install semgrep` and `sudo apt install gitleaks`. For dependency checks, use Windows PowerShell and the existing lockfile. `npm audit` submits dependency metadata to the configured registry. Review the proposed changes before updating the lockfile. [Semgrep documentation](https://docs.semgrep.dev/getting-started/quickstart), [Gitleaks documentation](https://github.com/gitleaks/gitleaks), [npm audit documentation](https://docs.npmjs.com/cli/commands/npm-audit/)

```powershell
npm.cmd audit --omit=dev
npm.cmd audit
```

## 3. Prioritize HMS-Medico workflows

| Area | Check first |
| --- | --- |
| Authentication and roles | Review registration, login, logout, token refresh, password reset, and disabled accounts. Compare the expected role and record-access policy with the implementation. For each sensitive action, add positive and negative assertions around the server-side permission decision. Confirm deployed configuration requires ordinary authentication. |
| Patients, doctors, and medical records | Verify that lists and detail views return the minimum fields appropriate for each role and that patient, doctor, visit, and prescription links stay consistent. Check that clinical text displays as text and that search and forms handle ordinary punctuation and Unicode. |
| Appointments | Check slot boundaries, local dates, overlap rules, and allowed transitions when booking, rescheduling, and cancelling. Confirm the schedule and patient chart agree after the change. |
| Laboratory | Follow a valid order from creation through collection and result entry. Check role rules, required result fields, cancellation, and association with the correct patient and visit. |
| Pharmacy | Check stock at zero and exactly the quantity needed, low-stock updates, and consistency between a successful dispense and the resulting inventory count. |
| Billing | Check currency rounding, partial and full payments, cancellation, and balance calculations. Verify failed or repeated submissions preserve the correct invoice totals and status. |
| Notifications and operations | Verify recipient visibility and read status. Check that request IDs correlate reports with logs and that logs and error responses omit credentials, tokens, and unnecessary patient details. Check readiness when MongoDB is unavailable, then verify it recovers. |

Build a role matrix with one row per sensitive operation and columns for guest, admin, doctor, nurse, receptionist, patient, lab technician, and pharmacist. Record the expected scope and returned fields, along with the code reference and verification result. Resolve unclear business permissions with the application owner. Use `src/common/middleware/` and `src/modules/` for server enforcement and `src/app.js` and `vercel.json` for cross-cutting settings. [OWASP ASVS](https://owasp.org/projects/asvs/), [OWASP authorization guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html), [OWASP logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

## 4. Report and verify fixes

For each confirmed finding, record a short title, affected module, severity, commit, role, synthetic fixture, expected and observed behavior, sanitized evidence, and a suggested fix. Include the relevant code location or request ID. Use the existing bug template for functional issues and share patient-data or credential findings through a restricted reporting channel. [Repository bug report template](../../.github/ISSUE_TEMPLATE/bug_report.md)

Prioritize exposure or incorrect changes to patient records, incorrect prescriptions or dispensing, and financial records that become inconsistent. Assess the affected roles and records, how likely the issue is during ordinary use, and its clinical, privacy, or financial impact. Record unconfirmed tool alerts and blocked checks separately so the report reflects the coverage achieved.

After a fix, add a regression assertion for the expected behavior, rerun the affected workflow and `npm test`, and rerun the relevant scanner when applicable. Close a finding after the expected result is verified and linked to the fix. For future pull requests, the existing CI workflow is the starting point for the test baseline.
