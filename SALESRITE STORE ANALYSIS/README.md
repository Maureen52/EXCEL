# SalesRite Store Analysis

Excel project analysing sales performance and returns for a retail company (Orders, Returns and Manager tables in a Power Pivot Data Model).

## Files
| File | Purpose |
|---|---|
| `SalesRite_Store_Analysis.xlsx` | Final workbook: PAST / PRESENT / FUTURE pivot sheets plus the interactive **DASHBOARD** |
| `SalesRite_Store_Analysis_ORG.xlsx` | Original raw data (Orders, Returns, Manager) before analysis |
| `Data_Analysis_Project.docx` | Project brief and business questions |

## DASHBOARD sheet
- 7 slicers (Year, Quarter, Region, Manager, Category, Segment, Ship Mode) filter every KPI and chart
- KPI cards: Total Sales, Total Profit, Profit Margin, Units, Peak Month, Top Region/Category/Product, Returned Orders, Return Rate
- Charts: sales vs profit by region / manager / category / ship mode, monthly trend, segment share, sub-category profit, top and bottom 10 products, return rates
- `DASHBOARD_DATA` holds the pivot tables and chart-feed ranges behind the dashboard

Open in desktop Excel 2016 or later (slicers and the Data Model are not supported in Excel for the web or Google Sheets).
