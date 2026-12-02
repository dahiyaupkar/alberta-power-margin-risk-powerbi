# Setup

Tools, versions and how to run the Alberta Power Margin & Risk project.

## Environment

- **Host:** MacBook running Parallels Desktop
- **Guest:** Windows 11 virtual machine (all project tools run here)
- **Backup:** Windows machine over RDP
- **Why one VM:** Power BI Desktop only runs on Windows. Keeping PostgreSQL in the same VM lets Power BI connect to `localhost` with no network setup between Mac and Windows.

## Tools

| Tool | Version | Purpose | How to start |
| --- | --- | --- | --- |
| Power BI Desktop | 2.160.1151.0 (Nov 2026) | Report and data model | Open `04-powerbi/AlbertaPowerMarginRisk.pbip` |
| PostgreSQL | 18.7 | Project database | Windows service `postgresql-x64-18`, port 5432 (starts automatically) |
| DBeaver Community | 26.2.5 | SQL editor | Connect to `localhost:5432`, database `postgres` |
| VS Code | 1.148.0 | Editing README, Markdown and project files | Open the repo folder |
| Git | 2.56.1 | Version control | `git --version` |
| GitHub app | 1.5.0 | Commit and push | Open the repo |
| Google Docs / Sheets | Web | BA documents, manual report rebuild | Browser |
| draw.io | Web | Process and system maps | Browser |

## Power BI project format

The report is saved as a Power BI Project (.pbip), so the report and model are stored as plain-text files that Git can track:

- `AlbertaPowerMarginRisk.Report/`: report pages (PBIR format)
- `AlbertaPowerMarginRisk.SemanticModel/`: data model (TMDL format)
- Cache and local settings files are excluded by `.gitignore`

## AESO API

- **Data:** hourly pool price and Alberta demand from the Alberta Electric System Operator (AESO)
- **Portal:** https://developer-apim.aeso.ca (free sign-up, subscribe to "AESO Public API")
- **Tested endpoint:** Pool Price Report v1.1, `https://apimgw.aeso.ca/public/poolprice-api/v1.1/price/poolPrice`
- **Authentication:** `API-KEY` request header

## Secrets

- The AESO key is stored **outside the repo** in `%USERPROFILE%\Secrets\aeso.env`.
- `.gitignore` also blocks `.env` and `*.env` as a backup.
- No API keys or passwords are committed to this repo.

## Known issues

- **UTC vs MPT offset (explained):** AESO's `begin_datetime_utc` and `begin_datetime_mpt` are 6 hours apart, even in winter. That's expected: Alberta stopped changing clocks on November 1, 2026 and stays on Alberta Time (UTC−6) all year ([Government of Alberta](https://www.alberta.ca/albertas-new-time-system-abt)). Data before that date follows the old rules (UTC−7 in winter, with 23- and 25-hour days), so Phase 3 still checks for them.