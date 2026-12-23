# 47 Printworks — Costing, Invoicing & Business Dashboard (v5)

A GitHub Pages–ready costing, invoice, quotation and records app for FORM47 / NEXUS47 / HAVEN47.

## What's new in v5

The native Google Sheets business ledger now opens on a prominent **HOME** tab, separated from the underlying **Orders**, **Sales Ledger** and **Quotations** tabs.

### HOME dashboard

- Month selector (defaults to the current month; change the date in `HOME!D5` to any date in another month).
- Brand dropdown (`HOME!L5`): **All Brands / FORM47 / NEXUS47 / HAVEN47**.
- KPI cards: monthly product sales, recorded production cost, estimated product profit, profit margin on recorded-cost items, invoice count, delivery charged, item records missing costing, and total print hours.
- Fixed three-brand table, showing each category's revenue, total recorded cost, estimated profit, margin, print hours and missing-cost item count, even when the top brand selector is filtered.
- Seven-category monthly cost breakdown: filament, electricity, labour, packaging, machine usage, finishing supplies and wastage allowance.
- Rolling 12-month sales/cost/profit chart and underlying monthly table.

The **HOME** tab is the first worksheet in the workbook. The detailed data remains in separate filterable sheets and is not repeated in the dashboard.

### Accuracy safeguards

- A numeric `YYYYMM` Month Key is appended to Orders (column P), Sales Ledger (column Y), and Quotations (column N). This avoids inconsistent reporting if a date is formatted as text vs a Google Sheets date.
- Existing v4 rows with missing Month Keys are automatically backfilled on the next **Connect Google** action.
- Previously saved data is not deliberately cleared. The app renames its old `Dashboard` summary to `HOME` and rebuilds that summary, preserving the Orders, Sales Ledger and Quotations records.
- Monthly profit counts only products with recorded cost snapshots; an item with **Not recorded** cost contributes to sales but does not get counted as 100% profit.
- Gross margin is computed against revenue for costed products only. True net profit may be lower because actual courier charges, taxes, transaction/platform fees, marketing and other overhead may not be recorded.
- The delivery fee billed to customers is displayed separately in invoices and the dashboard; it is not silently treated as product profit.
- Individual invoice line items are grouped by the *line item's* FORM47/NEXUS47/HAVEN47 category, not merely the invoice's header brand.

## Updating your live GitHub Pages app

1. Download `index.html` from this package.
2. In `https://github.com/keshewaedirisinghe-cpu/form47-costing-app`, upload it to the repository **root**, replacing the existing file (keeping the name lowercase `index.html`).
3. Keep the existing `assets` folder in the repository or upload the included asset PNGs.
4. Commit to `main`; wait for **pages build and deployment** to be green and hard-refresh the website.
5. Open **Cloud Records** and click **Connect Google & create records** using the same account used for the existing workspace. The app detects schema v4 and adds/upgrades HOME on that existing workbook. Existing invoice/quotation data should stay in place.
6. Use **Open HOME Dashboard** for direct access to the summary.

**Before upgrading:** It's prudent to make a Drive copy of your current business ledger as a backup, especially if you have manually edited the old `Dashboard` sheet. The app recreates the old dashboard area but should leave the three data tabs intact.

## Google scope / sync

As before, enable Google Drive API and Google Sheets API in the same Cloud project, and approve `https://www.googleapis.com/auth/drive.file` (alongside OpenID email for account verification). The app requires no client secret and does not store access tokens to localStorage. The Gmail send workflow is preserved.

The XLSX workbook included here is an offline **preview/template** of the updated structure. The app manages the separate native Google Sheet it created previously; **do not replace that linked Google Sheet with this XLSX**.

## Usage notes

- A month selector in `D5` is a date (e.g., 1 December 2026), rendered as "December 2026".
- Dashboard metrics are updated when you save invoices to Google. Quotations are saved separately; they do not count as realized revenue.
- Do not manually overwrite formula cells on HOME.
- Tracking code, courier, and delivery-status fields remain on the Orders tab with the Pending / Ongoing / Delivered dropdown.
- The GitHub Pages website remains publicly reachable; the Google business workbook itself is private to the authorized Drive owner by default.

## Files

```
index.html
README.md
assets/form47.png
assets/nexus47.png
assets/haven47.png
47_Business_Ledger_HOME_Dashboard.xlsx    # offline workbook/template
home_dashboard_preview.png               # optional visual preview
```
