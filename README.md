# Superstore Sales Analysis | Tableau

A streamlined Tableau portfolio project focused on sales, profit, geographic performance, sub-category performance, and order trends.

## Recovery status

The working workbook was recovered from the byte-for-byte original backup after an unsupported raw-XML calculated-field edit caused Tableau error AB9D5A55.

The repaired workbook now preserves the original datasource, named-connection, relation, Excel, and Hyper/extract metadata exactly. Tableau Desktop compatibility still requires a manual open test.

## Final workbook structure

The workbook contains one flagship dashboard, **Executive Sales Overview**, supported by seven worksheets:

- Total Orders
- Total Sales
- Total Profit
- Sales by State
- Profit by State
- Sales by Sub-Category
- Sales & Profit Trend

There are no Tableau stories, practice dashboards, web objects, or unrelated images.

## Important Total Orders status

The current recovered workbook intentionally uses the original generated row count and may display 9,785. It has not been represented as a corrected order KPI.

The included `Orders` sheet contains:

- 9,785 order-line rows
- 4,916 distinct Order ID values

Create the following field manually in Tableau Desktop:

```tableau
COUNTD([Order ID])
```

Then replace the row-count measure on the Total Orders worksheet and Sales by Sub-Category tooltip. Exact steps are in [docs/workbook-audit.md](docs/workbook-audit.md).

## Files

```text
.
|-- superstore-sales-analysis.twb
|-- superstore-sales-analysis.backup.twb
|-- data/
|   `-- Superstore.xlsx
|-- docs/
|   `-- workbook-audit.md
|-- screenshots/
|   |-- .gitkeep
|   `-- README.md
|-- .gitignore
`-- README.md
```

The workbook currently retains the original working connection metadata. A verified source copy is available at `data/Superstore.xlsx` for manual reconnection and extract rebuilding through Tableau Desktop.

## Tableau Desktop verification

1. Open `superstore-sales-analysis.twb`.
2. Confirm it opens without AB9D5A55.
3. If Tableau requests a source, use **Data > Edit Connection** and select `data/Superstore.xlsx`.
4. Rebuild or refresh the extract through Tableau.
5. Create the Total Orders calculation manually.
6. Check the fixed 1366 x 768 dashboard for clipping.
7. Test Year and Region filters.
8. Export the approved view to `screenshots/dashboard-overview.png`.

Do not add a screenshot until the repaired workbook has been opened and visually verified in Tableau Desktop.
