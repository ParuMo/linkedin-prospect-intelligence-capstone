# Notebooks

| Notebook | Purpose | Runs on |
|---|---|---|
| `data_quality_audit_anonymized.ipynb` | Demonstrates the audit method with outputs visible | Synthetic data in `../data/sample/` (runs as-is) |
| `data_quality_audit_capstone_code.ipynb` | The full 9-step audit code used on the real client files | Private client files (**not included**); outputs cleared |

## Run the synthetic demo
```bash
pip install pandas numpy matplotlib jupyter
cd notebooks
jupyter notebook data_quality_audit_anonymized.ipynb
```

## About the full audit notebook
It covers: (1) duplicate checks that exclude blanks, (2) meeting date-logic checks (end before start), (3) Excel data validated against its definitions sheet, (4) outlier recheck on all rows, (5) cross-dataset consistency, (6) completeness and validity, (7) data dictionary, (8) export of all reports, (9) an auto-generated assessment report.

For confidentiality all outputs were cleared (they contained real names, emails and profile URLs), local paths were replaced with `DATA_DIR`, and the client name was generalised. To rerun it you would need the original private files.
