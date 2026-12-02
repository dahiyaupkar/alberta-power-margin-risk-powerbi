# Alberta Power Margin & Risk: A BA Case Study in Power BI

A fictional Edmonton electricity retailer sells power to customers at fixed prices but buys it every hour at Alberta's wholesale pool price. When prices spike, such as during a cold snap, it loses money on every megawatt-hour sold. Today a risk analyst builds the daily risk report by hand in a spreadsheet.

This project follows a Business Analyst through the full fix: defining what leadership needs, documenting requirements, modelling real AESO market data, and delivering a tested Power BI report showing margin, exposure and price-shock scenarios.

## Project phases

| Phase | Focus | Folder |
| --- | --- | --- |
| 0 | Tools setup: repo, Power BI, PostgreSQL, AESO API access | `00-setup/` |
| 1 | Understand the business: charter, business case, stakeholders | `01-business-case/` |
| 2 | Define the solution: user stories, backlog, process maps, gap analysis | `02-requirements/` |
| 3 | Get the data right: SQL, data and KPI dictionary, data quality, star schema | `03-data/` |
| 4 | Build the answer: Power BI report, DAX measures, what-if, row-level security | `04-powerbi/` |
| 5 | Prove and hand over: UAT, defect log, reconciliation, user guide | `05-delivery/` |

## Status

Phase 0 (tools setup) complete, December 2, 2026. See [00-setup](00-setup/) for the tools and how to run the project.

Next: Phase 1, understand the business.