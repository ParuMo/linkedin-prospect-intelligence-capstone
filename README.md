# LinkedIn Prospect Intelligence | Growth Partner AI Capstone

> **Private repository** for academic submission and employer review. All data here is **synthetic**. No real client records are included.

![Dashboard preview](dashboard/dashboard_preview.webp)

## About the Project
A growth-stage consulting client ("the Client") runs business development through LinkedIn, but invitations, connections, messages, meetings and deal outcomes lived in separate exports. Nobody could see where prospects dropped out of the sales funnel or which outreach behaviours led to meetings and deals.

Our Fanshawe College Data Analytics capstone team (Riipen project) consolidated those sources into one prospect-level dataset and built a Power BI dashboard and written recommendations to answer: *which prospects book and attend a meeting, and which outreach, timing and company signals are associated with progress at each funnel stage?*

## My Role
> ✏️ **Edit this section with your own contributions.** Example wording (replace with what you actually did):
- Audited data quality across five LinkedIn/meeting exports (missing values, duplicates, invalid formats, outliers)
- Cleaned and standardized profile URLs and company names to join datasets
- Built parts of the Power BI model, DAX measures and dashboard pages
- Wrote ethics/governance recommendations and presented findings to the instructor/client

## Key Skills & Tools
- **Python (pandas, matplotlib):** data cleaning, merging, aggregation → [`notebooks/`](notebooks/)
- **Data quality engineering:** 9-step audit (duplicates excluding blanks, date-logic checks, Excel-vs-definitions validation, cross-dataset consistency, outliers, data dictionary) → [`notebooks/data_quality_audit_capstone_code.ipynb`](notebooks/data_quality_audit_capstone_code.ipynb)
- **Data quality auditing:** completeness, duplicate, format and range checks → [`docs/data_quality_approach.md`](docs/data_quality_approach.md)
- **Power BI, Power Query, DAX:** modelling and interactive dashboard → [`dashboard/`](dashboard/)
- **Funnel & engagement analysis, sentiment and keyword analysis (descriptive analytics)** → [`reports/findings_recommendations.md`](reports/findings_recommendations.md)
- **Data storytelling:** translating findings into actions for a business audience → [`reports/`](reports/)
- **Data ethics & privacy (PIPEDA/CASL awareness, anonymization):** → [`docs/privacy_note.md`](docs/privacy_note.md)

## Project Highlights
- Consolidated ~2,000 invited prospects into one funnel view, from **invitation sent → connected → messaged → replied → meeting → proposal → deal won**
- **Acceptance rate ≈ 51%**, but only **~2% of prospects reached a booked meeting**; the biggest controllable drop-off is **reply → meeting**
- Invitations **with a personal note** were associated with faster connection times
- **Commercial / revenue-generating** companies replied fastest and booked meetings soonest
- Longer first messages were associated with deals that were eventually **won** (small sample, so treated as a lead to test, not a conclusion)

## How to Navigate the Repo
```
README.md                       <- you are here
dashboard/
  dashboard_preview.webp        <- screenshot of the Power BI dashboard (aggregates only)
docs/
  data_quality_approach.md      <- how data quality was audited
  privacy_note.md               <- anonymization and confidentiality statement
reports/
  findings_recommendations.md   <- insights, limitations, recommendations
notebooks/
  data_quality_audit_anonymized.ipynb   <- runnable audit on synthetic data
  data_quality_audit_capstone_code.ipynb <- full audit code used on the real files (outputs cleared)
  README.md                     <- how to run the notebooks
data/
  sample/synthetic_prospect_funnel.csv  <- synthetic sample dataset
```

## Privacy / Client Note
The original data (LinkedIn exports containing names, profile URLs, emails and message text) is confidential and is **not** in this repository. The sample file was generated synthetically to mimic the *structure and funnel shape* of the real data. The dashboard screenshot shows only aggregate metrics. See [`docs/privacy_note.md`](docs/privacy_note.md).
