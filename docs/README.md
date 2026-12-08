# HMS Medico QA documentation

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
