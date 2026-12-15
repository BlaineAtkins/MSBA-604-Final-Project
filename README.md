# MSBA 604 Final Project: TDX Ticket Dashboard


This dashboard helps give an overview of all the work being done in Gonzaga's ITS department. My supervisor is always interested in reports that we can use to show the work that our team is doing, and anything that shows trends in what our users need over time. This report was built with those questions in mind, and attempts to both show the work we're doing in a way that's easy for others to understand, and to internally ask what has changed over the months/years, and where to allocate resources or where we might want to change our approach to better serve users.

The data is an export of all tickets created since our current ticketing platform was adopted mid-2020. This dashboard excludes tickets from 2020 (since we were getting the system set up and usage hadn't stabilized yet), and December of 2026 since the data was only partially complete at the time of export. The project is a malloy file that includes data cleaning filters, and all of the views necessary to call in a dashboard. It's then served to a local browser in order to view it. In the future, we can export additional tickets in order to keep seeing trends without having to change the underlying model for the data. As for a problem I solved along the way -- most were related to data cleaning. For example, the "Age" field turned out to be unreliable because cancelled tickets never stopped counting up, and I didn't export the ticket status in the data model. I partially solved this by excluding tickets older than 200 days (since that is very rare), but that solution has two issues: 1. It masks outlier data of tickets that really are that old. 2. Tickets that were cancelled but haven't hit their 200 day mark yet are still being incorrectly counted. The correct solution would be a new data export that includes ticket status to filter on.

> **No data is included in this repository.** The ticket exports (raw and anonymized) and the anonymization key are excluded via `.gitignore` in order to protect private Gonzaga data. You can see a demo with anonymized data in the screen recording on the Canvas discussion board post.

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

