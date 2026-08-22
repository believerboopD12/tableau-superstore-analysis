# Workbook recovery audit

## Incident and recovery

The prior edited workbook produced Tableau Public error AB9D5A55:

- Missing connection name in relation
- Unable to create extract

Recovery was performed from `superstore-sales-analysis.backup.twb`, the byte-for-byte original working workbook. The backup was not overwritten.

A forensic copy of the broken version is retained locally as `superstore-sales-analysis.pre-recovery-broken.twb` and ignored by Git.

## Root-cause analysis

The original and broken workbooks were compared across:

- `datasources`
- datasource attributes
- federated connection
- named connections
- named Excel connection
- Orders relation
- relation connection attributes
- Excel metadata
- Hyper/extract metadata

Both versions contained the same named connection:

`excel-direct.0yg8lm31veyif71gykldb0i4mgsq`

Both Orders relation nodes referenced that exact name, and the reference resolved in both files.

Both original Extract relation nodes omitted a `connection` attribute. That omission exists in the known-working backup and must not be “fixed” by inventing a connection name.

The broken version differed in two datasource-semantic areas:

1. The Excel filename was changed from the original absolute path to `data/Superstore.xlsx`.
2. A manually manufactured `Calculation_TotalOrders` column was inserted, with additional hand-written worksheet dependency definitions and reference replacements.

The static XML does not contain an unresolved Orders relation reference. Therefore, Tableau's “Missing connection name” text was a secondary extract-planning error, not proof that the relation's named-connection ID was literally absent. The unsupported calculated-field/dependency edits and filename change were the only datasource-semantic changes, so both were reverted. No undocumented relation or extract structure was invented.

## Exact datasource repair

The repaired workbook was rebuilt from the original backup.

Its complete `<datasources>` subtree is element-for-element equal to the working backup:

- datasource name unchanged
- federated connection unchanged
- named-connections unchanged
- named-connection ID unchanged
- Orders relation unchanged
- `relation@connection` unchanged
- Excel connection metadata unchanged
- original Excel path restored
- extract relation unchanged
- Hyper metadata and TableauTemp path unchanged

The project copy `data/Superstore.xlsx` was not wired through raw XML. Reconnect it through Tableau Desktop.

## Total Orders status

The unsupported hand-authored calculation XML was removed.

The repaired workbook uses the original generated Orders row count. This is analytically incorrect as an order KPI but preserves the known-working Tableau representation.

Verified source values:

- order-line rows: 9,785
- distinct Order IDs: 4,916

### Required Tableau Desktop correction

1. Open the repaired workbook and resolve/rebuild its data connection first.
2. In the Data pane, right-click and choose **Create Calculated Field**.
3. Name it **Total Orders**.
4. Enter:

   ```tableau
   COUNTD([Order ID])
   ```

5. Open the **Total Orders** worksheet.
6. Remove the generated `CNT(Orders)` field from **Text/Label**.
7. Drag the new **Total Orders** field to **Text/Label**.
8. Format it as a whole number.
9. Open **Sales by Sub-Category**.
10. Edit its tooltip and replace generated `CNT(Orders)` with **AGG(Total Orders)**.
11. Set Year and Region to All and confirm the value is 4,916.
12. Save in Tableau Desktop, close, and reopen the workbook.

Do not expect approximately 3,318 from this source; that figure is not supported by its Order ID values.

## Safe recruiter-facing edits retained

These changes were replayed from the working backup without altering datasource semantics:

- removed redundant `Story 1`
- removed its four repeating story points
- removed non-analytical `Dashboard 2`
- removed its Google web object
- removed its local One Piece image
- removed dead `allinone` and `sales` worksheets
- renamed seven analytical worksheets
- renamed the main dashboard to **Executive Sales Overview**
- fixed desktop size at 1366 x 768
- standardized Tableau fonts
- disabled 17 heavy borders
- preserved zone positions and analytical relationships

## Final content

Worksheets:

1. Total Orders
2. Profit by State
3. Sales by State
4. Sales by Sub-Category
5. Total Profit
6. Total Sales
7. Sales & Profit Trend

Dashboard:

- Executive Sales Overview

Stories:

- none

## Structural validation

Automated structural checks passed:

- valid XML
- datasource subtree equals the working backup
- every Orders `relation@connection` resolves to the existing named connection
- Extract relation structure matches the working backup
- all worksheet datasource references resolve
- seven unique worksheet names
- every dashboard worksheet/filter reference resolves
- all window and thumbnail references resolve
- no deleted-sheet reference
- no Story 1 or story point
- no Dashboard 2
- no Google URL
- no One Piece path
- no hand-authored `COUNTD` or `Calculation_TotalOrders` XML

This does not prove Tableau compatibility. The user must open the repaired workbook in Tableau Desktop Public.

## Manual connection and extract recovery

1. Open the repaired workbook in Tableau Desktop Public.
2. If it opens using the original connection, immediately use **Data > Orders (Superstore) > Edit Connection** and browse to `data/Superstore.xlsx`.
3. Confirm the `Orders` table.
4. Choose **Data > Orders (Superstore) > Extract > Refresh**.
5. If refresh fails, switch to Live, reconnect the Excel file, then create a new extract through Tableau.
6. Save, close, and reopen.
7. Only after the connection is stable, create Total Orders manually.

The original TableauTemp Hyper reference remains because raw manipulation of extract internals was explicitly avoided.

## Integrity record

| Artifact | SHA-256 | Size |
|---|---|---:|
| Working original backup | `7d1a5c31d85c79d524a516ceb63ca3d8021774aa43f909c40113a4965f5fd986` | 474,660 bytes |
| Broken pre-recovery snapshot | `e1d2d058bdedd9b7834840aebc00bfbecbbf335bc5bd9973fff1a1e1c62deb54` | 334,314 bytes |
| Repaired workbook | `bf56f51624b035a2321a6d934f74990a7e42e1b099151ac0128984f1ad677bb9` | 334,414 bytes |
