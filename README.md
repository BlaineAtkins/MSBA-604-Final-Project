# MSBA 604 Final Project: TDX Ticket Dashboard

A [Malloy](https://www.malloydata.dev/) semantic model and dashboard for IT service-desk ticket exports (TeamDynamix, 2021–2026). It shows ticket volume over time, top sources, services, departments, requestors, and the top responsible people in each responsible group.

> **No data is included in this repository.** The ticket exports (raw and anonymized) and the anonymization key are excluded via `.gitignore`. You must supply your own CSV to run it.

## Structure

| Path | Purpose |
|---|---|
| `tickets.malloy` | Main model: cleaned base source, "top N" helper sources, and one view per report |
| `givens.malloy` | Dashboard filter controls (period, source, group, person, department, service) |
| `dashboards/tickets_dashboard.malloy` | The dashboard, which combines the views into a grid |
| `index.malloy`, `malloy-config.json` | Published entry point and DuckDB connection config |
| `tickets_anonymized.malloy`, `anonymized_demo/` | Same model and dashboard, pointed at an anonymized CSV for demos |

## Expected data

Place a CSV named `combined_tx_export.csv` in the repo root (or `combined_tx_export_anonymized.csv` for the demo). The model reads these columns: `ID`, `Requestor`, `Created`, `Source`, `Age`, `Service`, `Resp Group`, `Prim Resp`, `Acct/Dept`.

## Running

1. Install the Malloy Publisher / `malloyyo` tooling.
2. Add the CSV described above.
3. Serve the repo root (or `anonymized_demo/` for the demo) and open the **TDX Ticket Dashboard**.

## Data cleaning rules (in `tickets_base`)

- Excludes the `SPAM Reporting` group (never real tickets).
- Excludes December 2026 (export ends mid-month, which skews monthly charts).
- Excludes 2020 (first months of the TDX rollout).

## Notes

`top_people_by_group` is fixed to 2026, so its columns are labeled `tickets_2026` and `top_3_people_2026`.
