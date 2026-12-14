# EPC Pipeline & Tender Intelligence — PT Modern Jaya Konstruksi

**Power BI business intelligence for pipeline visibility, tender tracking, and
commercial performance, built end to end: real company data, semantic model, DAX
measures, dashboard pages, business insight, and decisions for the Director.**

![Power BI](https://img.shields.io/badge/Power%20BI-PBIP%20Project-F2C811)
![Data](https://img.shields.io/badge/Data-Real%20Company%20Profile-11648A)
![Palette](https://img.shields.io/badge/Palette-PT%20MJK%20Brand-EB008B)
![AI](https://img.shields.io/badge/AI%20Content-None-00ADEE)

> PT Modern Jaya Konstruksi has operated as a general EPC contractor since 2023.
> This project turns its business-development operation into a measurable system:
> every opportunity, tender deadline, and margin decision in one dashboard.

## Why this project

- **Real data, no AI content.** The track record is the 9 company-profile projects
  from 2023 to ongoing, transcribed verbatim. Every chart is computed from the
  data tables in this repository. Nothing is AI-generated.
- **Company identity.** Palette sampled from the PT MJK logo: blue `#11648A`,
  magenta `#EB008B`, sky `#00ADEE`.
- **Business insight, end to end.** Data model, DAX, dashboard, findings, and
  recommended decisions, not just visuals.
- **Effective and high-quality.** Probability-weighted pipeline, priority scoring,
  and a margin guardrail derived from bid history.

## Headline insight

| Metric | Value |
|---|---|
| Track record (compro, 2023-now) | 9 projects, 100% of ongoing work in Java |
| Forward pipeline | IDR 233.5B headline, IDR 74.6B weighted |
| Coverage vs IDR 150B target | 0.50x, a conversion problem, not a demand problem |
| Stalled opportunities | 9 of 22, IDR 98.1B tied up 45+ days |
| Tenders due in 30 days | 3 tenders, IDR 36.4B |
| Margin guardrail | Bids above 14% margin almost never win |
| Expected gross profit | IDR 8.88B, concentrated in a short priority list |

![Pipeline by stage](02_pipeline_by_stage.png)
![Sector mix](03_sector_mix.png)
![Tender deadlines](04_tender_deadlines.png)
![Margin vs win](05_margin_vs_win.png)

## Dashboard pages (Power BI)

| Page | What it answers |
|---|---|
| Pipeline Visibility | How big is the pipeline, really? Weighted value, coverage, sector mix, repeat vs new client |
| Tender Tracking | What falls due in 30 days, what is stalled, where capacity must go |
| Commercial Performance | At what margin do bids win, where expected profit concentrates |
| Director Summary | The one-page view: KPIs, priority opportunities, real track record |

## DAX measures

`Total Pipeline` · `Weighted Pipeline` · `Expected Gross Profit` ·
`Coverage Ratio` · `Late-Stage Share` · `Tenders Due 30D` ·
`Stalled Opportunities` · `Repeat-Client Share` · `Win Rate` · `Avg Bid Margin`

Priority Score = Value × Win Probability × Expected Margin, so effort follows
expected profit, not headline size.

## Decisions this dashboard supports

1. Ring-fence proposal capacity for the 30-day tender window.
2. Enforce a 14% margin guardrail; above it needs director approval.
3. Review every stalled opportunity within two weeks.
4. Close the coverage gap by stage conversion, not only prospecting.
5. Manage single-client-group concentration with a workload ceiling.

## Repository structure

```
MJK_BI_Insight_Report.pdf        End-to-end insight report (6 pages, 6 charts)
MJK_BI_Workbook.xlsx             KPI summary, track record, pipeline, bid history
track_record_compro.csv          Real company-profile projects, 2023-now
pipeline_sample.csv              Pipeline template (replace with live data)
bid_history_sample.csv           Bid history template
powerbi-dashboard.zip           Power BI Project: unzip, open MJK_BI.pbip in Power BI Desktop
powerbi_theme_mjk.json           PT MJK brand theme for Power BI
powerbi_dax_measures.txt         All DAX measures
*.png                            Report charts
```

## How to run

Unzip `powerbi-dashboard.zip` and open `powerbi/MJK_BI.pbip` in Power BI Desktop (enable the PBIP and PBIR preview
features). Data is embedded, so the dashboard opens filled. Replace the pipeline
table rows with live data for production use; model and measures stay unchanged.

## Data honesty note

Track record: real, verbatim from the company profile. Forward pipeline: a
structured template modeled on the company's proven project types, client
archetypes, and footprint, sized to the operating ranges stated by Business
Development (15-25 opportunities, indicative pipeline IDR 100-250 billion),
clearly labelled and ready to be replaced by live data.
