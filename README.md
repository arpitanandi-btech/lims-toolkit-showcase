# LIMS Toolkit: Showcase

**Arpita Nandi** · LIMS and GxP systems

Three tools for the parts of a LabWare LIMS implementation and its operation that take the most
time and cause the most audit findings: **master data migration**, **periodic audit trail review**
and **instrument interface monitoring** for IT operations.

This repository shows what the tools do: screenshots, a live demo and real output files
generated from fictional sample data. The source code is kept private and can be shown in a
walkthrough on request.

### ▶ [Open the live demo](https://arpitanandi-btech.github.io/lims-toolkit-showcase/)

No install needed: edit specification rows and see validation findings live, assess audit trail
findings and sign off a review, and work through instrument interface findings in your browser.

## Use cases, GxP benefit and time saved

| Tool | Who uses it, and when | GxP reference | Estimated time saved |
|---|---|---|---|
| Master data migration | Migration lead and data owners, before and after every load cycle | EU GMP Annex 11 §4.8 (data migration), ALCOA+ | **2–3 days** per migration cycle |
| Audit trail review | QA and system owners, monthly or quarterly per GMP system | Annex 11 §9 and §12, 21 CFR Part 11 | **3–4 hours** per system per month |
| Interface monitor | LIMS IT operations, daily check and weekly review with QA | Annex 11 §5 and §6, ALCOA+, GMP Chapter 3 | **3–4 hours** per site per week |

Time savings are estimates, not measurements at a client. The assumptions are given under each tool.

---

## 1. Master data migration toolkit

Checks LIMS static data (products, specifications, analyses, components, units, sampling points)
against **24 validation rules** before the load, then compares the loaded data with the approved
file field by field after the load.

- Finds all 24 planted errors in a 110-row sample workbook, and raises zero findings on clean data
- Catches what loads fine but is wrong: a German decimal comma (`7,5`), minimum above maximum, a
  text spec on a numeric result, limits in the wrong unit
- Post-load reconciliation with an order-independent SHA-256 per table as migration evidence
- 72 automated tests

![Master data validation report](screenshots/md-01-validation-overview.png)

<details><summary>More screenshots</summary>

![Validation findings](screenshots/md-02-validation-findings.png)
![Reconciliation report](screenshots/md-03-reconciliation.png)
![Live specification checker](screenshots/md-04-live-checker.png)

</details>

Sample outputs: [`sample-outputs/01-master-data-migration`](sample-outputs/01-master-data-migration)

**When:** Before and after every load in the build, test and production migration cycles.  
**GxP benefit:** Errors are caught before they reach the LIMS, and the reconciliation is documented evidence for the migration report (Annex 11 §4.8; ALCOA+ complete and accurate).  
**Estimated time saved:** about 2–3 days per migration cycle. Assumes about 1,000 specification rows checked by hand at about 1 minute each, plus a manual post-load comparison, over three load cycles.

## 2. Audit trail review

Rule-based **periodic audit trail review** (EU GMP Annex 11, 21 CFR Part 11) with a dashboard and
a reviewer worksheet.

- 10 data integrity rules: changes after approval, same user entering and approving, deletions,
  changes without reason, out-of-hours activity, failed login bursts, repeated edits, admin
  accounts changing GMP data, shared accounts, leaver accounts
- Finds all 30 anomalies hidden in a simulated month of 1,868 events, with zero false alarms
- An assessment and a comment box for every finding, a sign-off section with review and QA
  comments, export to CSV or PDF
- Pseudonymised mode for GDPR-friendly distribution
- 53 automated tests

![Audit trail review dashboard](screenshots/at-01-dashboard.png)

<details><summary>More screenshots</summary>

![Activity heatmap](screenshots/at-02-heatmap.png)
![Findings with comment boxes](screenshots/at-03-findings-comments.png)
![Review sign-off](screenshots/at-04-signoff.png)
![Pseudonymised view](screenshots/at-05-pseudonymised-users.png)

</details>

Sample outputs: [`sample-outputs/02-audit-trail-review`](sample-outputs/02-audit-trail-review)

**When:** Periodic review per GMP system, monthly or quarterly, and before inspections.  
**GxP benefit:** Every relevant change, deletion and access issue is checked the same way every time; each finding gets a documented assessment and the review is signed off (Annex 11 §9 and §12; 21 CFR Part 11).  
**Estimated time saved:** about 3–4 hours per system per month. Assumes about 2,000 events a month taking 4–6 hours by hand, versus 1–1.5 hours to assess the findings raised.

## 3. Instrument interface monitor (IT operations)

Checks the data flow from lab instruments (balances, pH, Karl Fischer, HPLC through the CDS) into
the LIMS, connecting the IT view (transfers, error codes, latency) with the GxP view (missing,
duplicate and untraceable results).

- 10 rules: failed and stuck transfers, results missing after a load, untraceable interface
  results, manual entry on interfaced instruments, duplicate loads, silent instruments, results
  from out-of-service or overdue instruments, high failure rates, unregistered instruments
- Finds all 21 problems hidden in two weeks of simulated traffic (660 transfers), with zero false
  alarms
- Instrument health table, error heatmap, error catalogue with first actions, a comment and ticket
  box per finding, ops and QA sign-off; an ops runbook for daily and weekly checks
- 45 automated tests

![Interface monitoring dashboard](screenshots/if-01-dashboard.png)

<details><summary>More screenshots</summary>

![Failed and pending transfers heatmap](screenshots/if-02-heatmap.png)
![Instrument health](screenshots/if-03-health.png)
![Findings with ticket box](screenshots/if-04-findings.png)
![Error catalogue](screenshots/if-05-error-catalogue.png)

</details>

Sample outputs: [`sample-outputs/03-interface-monitor`](sample-outputs/03-interface-monitor)

**When:** Daily interface check by IT operations, weekly review with QA, incident analysis.  
**GxP benefit:** Missing, duplicate, untraceable and retyped results are caught before they reach a Certificate of Analysis, with evidence, ticket references and sign-off (Annex 11 §5 and §6; ALCOA+; GMP Chapter 3).  
**Estimated time saved:** about 3–4 hours per site per week. Assumes a manual daily check of 10–15 interfaced instruments taking 45–60 minutes across middleware log and LIMS, versus about 10 minutes with the dashboard.

---

## What's in this repository

| Folder | Content |
|---|---|
| `docs/` | The live demo website (served by GitHub Pages) |
| `screenshots/` | Screenshots of every tool |
| `sample-outputs/` | Reports and Excel worksheets produced by the tools from fictional sample data, plus the sample inputs |

The `.html` reports open in any browser after download (or through the live demo). The Excel
files open in Excel or LibreOffice.

## Built with

Python (pandas, openpyxl), pytest, GitHub Actions, self-contained HTML/SVG reports.
Built with AI-assisted coding; requirements, rules, test cases and sample data are my own.

## About the data

All products, users, results and limits are fictional. These are self-initiated portfolio
projects, not client work. Not affiliated with or endorsed by LabWare.

## Contact

Arpita Nandi · LIMS and GxP systems · [github.com/arpitanandi-btech](https://github.com/arpitanandi-btech)

© 2026 Arpita Nandi. Shown for portfolio purposes; see [NOTICE](NOTICE).
