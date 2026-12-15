# Privacy & Confidentiality Note

## What was protected
The capstone used LinkedIn exports (invitations, connections, messages) and meeting records. These contain personal data: names, profile URLs, some email addresses, company/role details and **message content**.

## What this repository contains
| Item | Status |
|---|---|
| Raw LinkedIn / meeting exports | **Not included** |
| Power BI file (`.pbix`) with embedded client data | **Not included** |
| Data-quality reports listing real names/categories | **Not included** (aggregate findings are summarized in docs instead) |
| `data/sample/synthetic_prospect_funnel.csv` | **Synthetic.** Randomly generated (fixed seed), 803 rows, fictional IDs `P0001`... |
| `dashboard/dashboard_preview.webp` | Aggregate KPIs and charts only; no personal or company identifiers |

## How the synthetic data was made
Rows are random draws (NumPy, seed 42) shaped to resemble the real funnel (acceptance ≈ 50%, large reply-to-meeting drop-off). Role group, commercial stage and sentiment are random categories. A few data-quality issues (blank roles, 3 duplicate rows, an out-of-range reply time and an impossible date) were **deliberately injected** so the audit notebook has something to detect. No row corresponds to a real person. Counts differ from the real project and **no conclusions should be drawn from this file**.

## Project safeguards followed
- Raw files kept in an access-controlled location, never in a public repo
- Dashboards and reports avoid personal/company identifiers; results shown as aggregates
- Missing values kept as missing; no guessing or scraping of emails
- Scores/rankings treated as leads for human review, not judgments about individuals
- Legal use of the data for outreach (PIPEDA, CASL, platform terms) flagged for the Client to confirm with qualified advice

*This note is an internal project statement, not a legal compliance certification.*
