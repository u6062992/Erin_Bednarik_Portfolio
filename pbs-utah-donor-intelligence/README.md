# PBS Utah Donor Intelligence

[Portfolio](../README.md) · [Team repository](https://github.com/Ben-jamin-H/MSBA-Capstone-Case-Group-Work)

![Retool](https://img.shields.io/badge/Retool-App%20Builder-41596b?style=flat-square)
![React and TypeScript](https://img.shields.io/badge/React-TypeScript-41596b?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-41596b?style=flat-square)

*MSBA group capstone · Fundraising analytics and stewardship prototype*

PBS Utah needs to identify donors likely to reach $1,200 in annual giving and decide which current major donors to contact before their giving declines. Our prototype combines a ranked outreach queue with dashboards for acquisition and retention. Fundraisers can review the evidence behind a recommendation and record the next action in the same app.

## What the analysis showed

| Final presentation benchmark | Recall in the top 1,000 |
| --- | ---: |
| Rank by prior-year giving | 75.4% |
| Officer rule | 81.6% |
| Predictive model | 82.1% |

Recall measures the share of next-year major donors captured by the list. The officer rule prioritizes former major donors, then ranks by prior-year giving and uses tenure to break ties. Its performance was statistically comparable to the model in the final presentation. The app puts high-risk current major donors at the front of the queue because the case analysis pointed to retention as the larger financial opportunity.

The group used rolling fiscal-year validation for prospect ranking and tested a simple logistic regression against operational benchmarks. The bundled FY2026 outputs provide a 1,000-person prospect list, 2,000 longer-horizon nurture records, and 131 current major-donor risk records. The app’s scores are uncalibrated rankings. Suggested ask amounts and contact dates follow explicit rules, and outreach and gift activity in the demo is simulated.

**My contribution.** I contributed the untuned logistic regression candidate, the former- versus never-major analysis of ranked lists, and the saved scoring model that disables contact flags at scoring time. My EDA contributions included clustered bootstrapping, lapsed-donor segmentation, threshold baselines, and legacy giving indicators.

[Group modeling notebook](https://github.com/Ben-jamin-H/MSBA-Capstone-Case-Group-Work/blob/main/modeling/pbs_utah_group_modeling.qmd) · [Group exploratory analysis](https://github.com/Ben-jamin-H/MSBA-Capstone-Case-Group-Work/blob/main/pbs_utah_group_eda.qmd)

## Inside the app

| View | What it supports |
| --- | --- |
| Executive Dashboard | Review fundraising KPIs, including major giving at risk, and drill into the donor records behind the totals. |
| Work Queue | Open donor profiles, assign ownership, change status or priority, log calls and gifts, add notes, and schedule follow-ups. |
| Model Performance | Compare historical benchmarks and inspect prospect conversion and current major-donor retention in the demo. |
| Data Package | Review validation checks and download the generated package, including import CSVs, data dictionary, and provenance notes. |

Retool supports the dashboard and the database writes behind the queue. A fundraiser can go from a KPI or ranked list to a donor record, record an action, and see the saved activity on later reads.

<!-- Add the dashboard screenshot here after committing it.
![Executive Dashboard showing major giving at risk and fundraising KPIs](images/executive-dashboard.png)
-->

## Architecture

```mermaid
flowchart TD
    A["Group analysis and offline scoring"] --> B["FY2026 prospect, nurture, and risk CSVs"]
    B --> C["TypeScript data generation and validation"]
    C --> D["Release-aware Retool seeding"]
    D --> DB[("Retool Database · PostgreSQL")]
    UI["React and TypeScript views"] <-->|"Queries and donor actions"| API["Retool backend functions"]
    API <-->|"SQL reads and writes"| DB
```

| Where to look in the Retool export | What it contains |
| --- | --- |
| `frontend/pages/` | The four views and their drill-downs. |
| `backend/data/` and `backend/actions/` | SQL queries, import table definitions, and donor writebacks. |
| `frontend/assets/data/model/` | The three FY2026 scoring extracts. |
| `frontend/utils/datagen/` and `frontend/utils/seed.ts` | Deterministic demo data generation, validation, and release-aware database seeding. |
| `frontend/notes/data_package/` | Model provenance, schema relationships, and the Retool integration guide. |

## Running the demo

The app runs in Retool App Builder with a configured Retool Database resource. The ZIP contains React and TypeScript source, SQL-backed functions, package manifests, a lockfile, and bundled CSVs. Running the exported source requires the Retool-generated bindings used by the frontend, a configured database, and the schema expected by the app. The ZIP lacks those generated binding files, a complete database migration, and a standalone start script.

In a configured Retool demo workspace, bind the backend functions to the demo database and use `backend/data/tables.ts`, the schema notes, and the SQL queries to check the required tables and keys. Open the app to trigger seeding, then verify the Data Package checks and save a sample outreach action. Use an isolated demo database because the release import can replace source and demo rows. The GitHub portfolio can be maintained by committing Markdown and reviewed export files directly.

[Retool App Builder documentation](https://docs.retool.com/build/apps/concepts/app-builder)

<!--
Screenshot checklist
1. Capture the Executive Dashboard first, with the major-giving-at-risk KPI and its context visible.
2. Capture the Work Queue with a synthetic donor drawer open and actions visible. Save as images/work-queue.png.
3. Optionally capture Model Performance with the historical comparison or retention tab. Save as images/model-performance.png.
Use a consistent browser width and theme. Crop the browser chrome and workspace identifiers, use only synthetic demo records, and add descriptive alt text. Enable image markup only after the corresponding files are committed.
-->
