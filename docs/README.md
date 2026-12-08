# HMS Medico QA Audit

**113 distinct bugs · 25 verified live twice · 5 priority findings**

[Read the 232-word report](result/report.md) · [Browse all 25 live bugs](bugs-vercel/) · [Open the audit plan](audit/audit-plan.md)

### Evidence of Codex use

Codex was the only AI tool used for this audit. The recording and the photo of the laptop screen document Codex in use during the audit.

[Watch the recording](https://youtu.be/_KmLyn4MKoY) · [View the laptop screen photo](media/IMG_20261208_164636.jpg) · [Media notes](media/README.md)

### Priority findings

| Area | What went wrong | Evidence |
| --- | --- | --- |
| Pharmacy | Expired medicine was accepted for dispensing and stock decreased. | [Live](bugs-vercel/BUG-18.md) · [Local](bugs-source/BUG-18.md) |
| Medical records | Adding a second prescription removed the first. | [Live](bugs-vercel/BUG-06.md) · [Local](bugs-source/BUG-06.md) |
| Laboratory | An order saved from a visit was missing from the lab queue. | [Live](bugs-vercel/BUG-08.md) · [Local](bugs-source/BUG-08.md) |
| Billing | Submitting the same receipt twice reduced the balance twice. | [Live](bugs-vercel/BUG-53.md) · [Local](bugs-source/BUG-53.md) |
| Billing | An invoice for three units at 50 showed a total of 50. | [Live](bugs-vercel/BUG-07.md) · [Local](bugs-source/BUG-07.md) |

### Documentation

| Folder | Contents |
| --- | --- |
| [bugs-source](bugs-source/) | 112 individual findings from the prior source and local audit. Each file starts with a plain-language explanation and then gives the technical details and original evidence. |
| [bugs-vercel](bugs-vercel/) | 25 individual findings verified twice on the live training deployment. Each file records steps, expected behavior, actual behavior, and both runs. |
| [result](result/report.md) | A 216-word report covering five priority live bugs. |
| [audit](audit/) | The [audit plan](audit/audit-plan.md) and [full audit results](audit/audit-results.md). |

## How the findings were verified

The earlier audit used source and configuration review, local API and MongoDB tests with synthetic data, and frontend checks. It covered patient and staff records, appointments, prescriptions, laboratory work, pharmacy stock, billing, notifications, accessibility, and deployment behavior. Source references document the original checkout.

The live pass tested [HMS Medico on Vercel](https://hms-medico-77w5.vercel.app/) through ordinary browser interactions and API calls. Live findings required two matching observations in clean browser states or on independent synthetic records marked QA-. The live check used sequential requests. A Billing display issue observed once was excluded from the verified live count.

The folders contain 137 bug files covering 113 distinct bug IDs. 24 bugs appear in both folders.

[GitHub documentation repository](https://github.com/Kushgaurav/bug_HMS_medico)
