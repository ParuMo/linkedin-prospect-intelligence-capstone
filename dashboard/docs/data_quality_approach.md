# Data Quality Approach

**Goal:** know exactly how trustworthy each source was *before* merging them into one prospect-level dataset.

## Sources audited (anonymized)
| Source | Approx. rows | Notes |
|---|---|---|
| Invitations | 2.3k | ~45% had no invitation note (blank `Message`) |
| Connections | 3.6k | Email mostly blank (~98%, by design of the export); 6 fully duplicated rows |
| Messages | 5.8k | Title/subject/attachment columns almost always empty; conversation IDs repeat by design |
| Meetings (2 sources) | 240 / 75 | Several fully-empty columns; few invalid guest emails / boolean flags |

## Checks performed
1. **Dataset summary:** rows, columns, duplicates, total missing
2. **Missing values:** null *and* empty-string counts, % per column
3. **Duplicates:** complete duplicate rows vs. "potential duplicate keys" (e.g. a conversation ID legitimately repeats)
4. **Invalid formats:** URLs, emails, dates, booleans
5. **Ranges / outliers:** min, max, mean; IQR rule for numeric fields
6. **Category counts:** spot inconsistent labels (also used to find company-name variants)

## Decision rules
- **Keep untouched source copies** and a cleaning log
- **Review before removing:** exact duplicates were inspected; repeated keys that are valid (multi-message threads) were kept
- **Missing stays missing** unless verifiable from an authorized source
- Empty ≠ no engagement (blank message text is not evidence of no response)
- Exclusions that affect rankings are recorded

## Known limitations that came out of the audit
- `Connected On` has a date but no time, so time-to-connect can only be measured in days
- Some qualified prospects had to be matched manually by profile URL
- Company enrichment was limited, so many prospects remain `Unknown` commercial stage

## Reproduce the method
See [`notebooks/data_quality_audit_anonymized.ipynb`](../notebooks/data_quality_audit_anonymized.ipynb).
