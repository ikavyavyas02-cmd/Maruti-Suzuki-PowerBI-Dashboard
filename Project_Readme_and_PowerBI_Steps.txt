MARUTI SUZUKI INDIA LTD. — SALES PERFORMANCE DASHBOARD
Reporting period: FY 2024-25 (April 2024 to March 2025)
Project type: Power BI business intelligence / sales analysis

PROJECT OBJECTIVE
Analyze Maruti Suzuki's reported vehicle sales volume across the financial year. The dashboard is designed to show monthly sales movement, domestic vs export mix, and annual segment-level performance against FY 2023-24.

FILES
1. Maruti_Suzuki_FY2024-25_Project_Data.xlsx — main workbook. Import this into Power BI.
2. Maruti_Suzuki_Monthly_Sales.csv — monthly fact table, also available separately.
3. PowerBI_DAX_Measures.txt — optional measures to create in Power BI.

IMPORTANT DATA DEFINITIONS
- Domestic_PV_LCV_Units: domestic passenger vehicle + light commercial vehicle sales, excluding sales to other OEM.
- Sales_to_Other_OEM_Units: sales to other original equipment manufacturers; shown separately.
- Exports_Units: reported export sales.
- Total_Sales_Units = Domestic_PV_LCV_Units + Sales_to_Other_OEM_Units + Exports_Units.
- Domestic_Including_OEM_Units = Domestic_PV_LCV_Units + Sales_to_Other_OEM_Units.
- Segment_Sales is annual reported segment data. Do not add the 'Mini + Compact' subtotal to Mini and Compact; the supplied table intentionally contains only leaf segments to avoid double counting.
- This project analyzes units sold, NOT revenue or profit. Do not label units as revenue.

POWER BI IMPORT
1. Open Power BI Desktop.
2. Choose Get data > Excel workbook.
3. Select Maruti_Suzuki_FY2024-25_Project_Data.xlsx.
4. In Navigator, tick Monthly_Sales, Segment_Sales, and Annual_KPIs. (Data_Sources is optional.)
5. Choose Load.

DASHBOARD PAGE DESIGN — one page, 16:9 landscape
Title: MARUTI SUZUKI | SALES PERFORMANCE | FY 2024-25
Top row: 4 Card visuals:
- Total Sales (use Monthly_Sales[Total_Sales_Units] with aggregation Sum): 2,234,266
- Domestic Including OEM (Sum): 1,901,681
- Exports (Sum): 332,585
- Export Share % (measure): approx. 14.9%

Middle row:
- Line chart: X-axis Month (sort in fiscal order Apr to Mar); Y-axis Total_Sales_Units. Use the Date field or Month field after setting fiscal month sort.
- Clustered column chart: X-axis Month; Y-axis Domestic_PV_LCV_Units and Exports_Units. (OEM may be added as a third series.)
Bottom row:
- Bar chart: Segment_Sales[Segment] vs Segment_Sales[FY2024_25_Units].
- Table: Segment, FY2023_24_Units, FY2024_25_Units, YoY_Change_Percent.

DESIGN
Use a clean white/light background, dark navy title, muted teal/blue chart colors, consistent number formatting, and minimal borders. Use units with comma separators. Keep chart titles factual and avoid decorative clutter.

KEY INSIGHTS SUPPORTED BY THE DATA
- Total reported sales were 2,234,266 units in FY 2024-25, compared with 2,135,323 in FY 2023-24.
- Export sales were 332,585 units, compared with 283,067 in FY 2023-24.
- Utility Vehicles were the largest domestic vehicle segment in FY 2024-25 at 720,186 units.
- Compact segment sales were 770,737 units.
- The monthly high in the supplied period was January 2025 at 212,251 units.

SOURCE
Official Maruti Suzuki monthly sales press releases and FY 2024-25 annual sales release. The workbook's Data_Sources sheet contains direct source links for each month and annual figures.

PORTFOLIO DESCRIPTION
Built an interactive Power BI dashboard using Maruti Suzuki India Ltd.'s official FY 2024-25 sales disclosures. Analyzed 12 months of sales volume, domestic and export mix, OEM sales, and annual vehicle-segment performance; created KPI cards and trend/segment visuals to support business performance review.

INTERVIEW EXPLANATION
"I used official monthly sales disclosures from Maruti Suzuki. I structured the data into monthly sales and annual segment tables, checked that monthly totals reconcile to the reported annual total, and designed a Power BI dashboard to compare sales trends, domestic and export contribution, and segment performance. The analysis is based on units sold, not revenue."
