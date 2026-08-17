# 📊 Business Analysis Project — Excel Power Pivot Sales Dashboard

An end-to-end business analysis project built entirely in **Excel**, using **Power Query**, the **Data Model (Power Pivot)**, **DAX measures**, **PivotTables/PivotCharts**, and **interactive slicers** to turn raw sales, returns, and customer data into three decision-ready dashboards.

This is not a static report — it's a fully interactive Excel workbook: filter by country, product category, or date on any dashboard and every chart, KPI card, and table updates instantly.

---

## 📸 Dashboards

### 1. Sales Performance Dashboard
Six KPI cards (Revenue, Gross Profit, Profit Margin, Quantity Sold, Total Orders, AOV) at a glance, with four slicers — **Year**, **Category**, **Subcategory**, and **Month** — that filter every chart below simultaneously: revenue by product category, revenue by country, total sales by subcategory, the top 10 best-selling products, and the monthly revenue trend.

![Sales Performance Dashboard](Screenshot 2026-08-04 180655.png)

### 2. Sales Return Dashboard
Four KPI cards (Return Quantity, Return Rate, Return Cost, Lost Profit) with **Year**, **Category**, **Subcategory**, and **Month** slicers, plus return quantity by category and country, return cost by category, and the return quantity trend over time.

![Sales Return Dashboard](screenshots/return_dashboard.png)

### 3. Customer Dashboard
Four KPI cards (Total Customer, Active Customers, Loyal Customer, Loyal Customer Rate %) with **Year**, **Category**, **Month**, and **Country** slicers, active customers by country and category, the active-customer trend over time, and a ranked table of the Top 10 loyal customers by order count and revenue.

![Customer Dashboard](screenshots/customer_dashboard.png)

---

## 🧱 Data Architecture

The workbook is built on a **star schema** loaded into Excel's Data Model via Power Query — the same modeling approach used in Power BI:

**Fact tables**
- `Sales Data` — order-level sales transactions
- `Returns Data` — order-level return transactions

**Dimension / lookup tables**
- `Calendar Lookup` — date table for time intelligence (Month, Year)
- `Customer Lookup` — customer details
- `Territory Lookup` — country
- `Product Lookup`
- `Product Categories Lookup`
- `Product Subcategories Lookup`

These 7 tables are connected through relationships in the Data Model, which is what allows a single slicer (e.g. Country, or Month) to filter sales, returns, and customer data simultaneously across all three dashboards.

---

## 🔁 Steps I Followed

1. **Import with Power Query** — connected to the raw source tables (`Sales Data`, `Returns Data`, and the 5 lookup tables) and loaded each one as a query, cleaning and shaping the data (correcting types, removing unneeded columns) before loading.
2. **Build the Data Model** — loaded all 7 queries into Excel's Data Model (Power Pivot) instead of separate worksheets, and created relationships between the fact tables and the lookup tables to form a star schema.
3. **Write DAX measures** — created reusable measures on top of the model (instead of hardcoded formulas) so every visual recalculates correctly under any filter combination. Key measures:

   | Measure | What it represents |
   |---|---|
   | `revenue` | Total sales revenue |
   | `Total Cost` | Total cost of goods sold |
   | `Gross Profit` | Revenue − Total Cost |
   | `Profit Margin` | Gross Profit ÷ Revenue |
   | `Total Orders` | Count of distinct orders |
   | `AOV` | Average Order Value = Revenue ÷ Total Orders |
   | `Total Customer` | Total distinct customers |
   | `Active Customers` | Customers with at least one qualifying order |
   | `Loyal Customer` | Customers meeting a repeat-purchase threshold |
   | `Loyal Customer Rate` | Loyal Customers ÷ Active Customers |
   | `Return Rate` | Return Quantity ÷ Order Quantity |
   | `Return Cost` | Total cost value of returned items |
   | `Return Value` | Total sales value of returned items |
   | `Lost Profit` | Estimated profit lost due to returns |

4. **Build PivotTables on the `Analysis` sheet** — 17 PivotTables pulling from the Data Model, covering revenue by category/country/subcategory/month, returns by category/country/date, and customer counts by country/category/date, plus a Top 10 loyal customers ranking.
5. **Add PivotCharts** — 12 PivotCharts (bar, column, donut, and line charts) built directly on the PivotTables so every chart stays connected to the model and refreshes with the data.
6. **Design 3 dashboard sheets** — `SalesDashBoard`, `ReturnDashBoard`, and `CustomerDashBoard`, each laid out as a clean, single-screen view (dark header bar, KPI cards, grouped chart panels) rather than a raw sheet of pivot tables.
7. **Connect slicers across dashboards** — 12 slicers in total (**Year**, **Category**, **Subcategory**, **Month**, and **Country**, spread across the three dashboards) wired to multiple PivotTables/PivotCharts at once via **Report Connections**, so one filter click updates every visual on the relevant dashboard.
8. **Validate the numbers** — cross-checked KPI cards (e.g. Total Orders, Return Rate, Loyal Customer Rate) against the underlying PivotTable totals on the `Analysis` sheet to confirm every measure ties out.

---

## 🛠️ Tools & Skills Used

- Microsoft Excel (Power Query, Power Pivot / Data Model, DAX, PivotTables, PivotCharts, Slicers)
- Star-schema data modeling
- KPI and dashboard design
- Data cleaning (ETL) with Power Query

---

## 📂 Repository Structure

```
business-analysis-project/
├── README.md
├── Business_Analysis_Project.xlsx
└── screenshots/
    ├── sales_dashboard.png
    ├── return_dashboard.png
    └── customer_dashboard.png
```

---

## ▶️ How to Open This Project

1. Download `Business_Analysis_Project.xlsx` and open it in **Excel 2016 or later** (Power Pivot, PivotCharts, and Slicers are Excel-desktop features — the file will not render correctly in Google Sheets or most online viewers).
2. If prompted, click **Enable Content** so the Data Model and Power Query connections load.
3. Open `SalesDashBoard`, `ReturnDashBoard `, or `CustomerDashBoard` and use the slicer(s) at the top to filter the data.
4. To see how a number is built, open the `Analysis` sheet — every KPI on the dashboards traces back to a PivotTable there.
5. To refresh with new data, update the source tables and go to **Data → Refresh All**.

---

## 🚀 Possible Improvements

- Migrate the same data model and measures into **Power BI** for web-based sharing and row-level security.
- Add a **Profit Margin** and **Return Rate** trend chart alongside the existing revenue trend for a fuller performance view.
- Add **year-over-year (YoY) growth** measures using DAX time intelligence functions.
- Parameterize the loyal-customer threshold so it can be adjusted without editing the measure.

---

## 👨‍💻 Author

**Hossam Alaa**
Data Analyst | Machine Learning Enthusiast

[LinkedIn](https://linkedin.com/in/hossam-alaa1) · [GitHub](https://github.com/hossamalaamohamed)

