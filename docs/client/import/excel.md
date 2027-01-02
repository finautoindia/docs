---
title: Import Excel
client_version: "9.0"
controller: excel
function: import_excel
keywords:
  - excel import
  - trial balance
  - workbook
  - fy data
  - templates
symptoms:
  - excel import failed
  - locked financial year skipped
---

<div class="fa-docs-page-header" markdown="1">

# Import from Excel

Upload ledgers, stock, aging vouchers, fixed assets, share capital, or a full company package from **Import → From Excel**.

</div>

## Prerequisites

- Company and financial year selected in the top bar
- Templates downloaded from this page, or a grid **Excel** export from the matching module

## Steps

### Step 1: Open the Excel import hub

1. Go to **Import → From Excel**.
2. Confirm **Company** and **Financial Year** on the page if you are importing ledgers or stock.
3. Use the jump links for **Ledger, Stock**, **Company Zip**, or **Share Capital, Fixed Asset, Aging**.

![Import Excel page with FY data import and company package cards](../../assets/images/import/import-excel-01.png)

*Screenshot: FinAuto Client v9.0 — Import → From Excel*

### Step 2: Import financial-year ledgers or stock

1. Under **Financial year data**, upload the workbook on the **Ledgers** or **Stock items** card.
2. Download **LedgersTemplate.xlsx** or **StockItemsTemplate.xlsx** from the same card if you need a blank file.
3. Click **Import** and wait for the validation message.

Ledger and stock import uses the selected company and FY. Matching rows are updated and new rows are inserted. These two imports are blocked when the selected FY is locked.

!!! note "Sheet names"
    Dedicated ledger and stock uploads read the first sheet. Company-package import expects sheets named `Ledgers` and `StockItems`.

### Step 3: Import a company package (optional)

1. Under **Company package**, upload a zip or multi-sheet Excel export.
2. Download **CompanyTemplate.zip** from the same card if you need the package layout.
3. Wait for the import to finish. Large packages may take several minutes.

Company and FY sheets must be present. Locked FYs inside the package are skipped for FY-bound sheets. If multiple companies or FYs are listed, only the first is imported.

### Step 4: Import company-level registers (optional)

These cards stay available when the financial year is locked:

| Card | Template | Required sheet |
|------|----------|----------------|
| **Aging vouchers** | `AgingVouchersTemplate.xlsx` | `Aging Vouchers` |
| **Fixed assets** | `FixedAssetsTemplate.xlsx` | `FixedAssets` |
| **Share capital** | subscribed-only or full template | `Shares Subscribed`, or the seven full-template sheets |

After aging voucher import, run **Calculate** on **Aging → Trade Receivables** and **Trade Payables**.

Share capital templates:

- **Subscribed only (recommended):** one data sheet, `Shares Subscribed`. Related authorised and issued totals can be created on first import.
- **Full:** `Share Capital Authorized`, `Share Capital Issued`, `Share Capital BuyBack`, `Share Holders`, `Shares Subscribed`, `Share Payments`, `Share Transfer Logs`.

See [Excel templates](import-data.md) for column and sheet details.

## Related links

- [Excel templates](import-data.md)
- [Ledgers](../trial-balance/ledgers.md)
- [Aging vouchers](../aging/vouchers.md)
- [Fixed asset register](../depreciation/register.md)
- [Subscribed capital](../share/subscribed.md)
- [Manage company](../company/index.md)

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| Ledger or stock import blocked | FY locked | Unlock the FY or choose another year |
| Sheet not found | Wrong sheet name | Use the sheet name from the matching template |
| Validation errors listed | Header or template mismatch | Re-download the template from this page; keep header labels unchanged |
| Empty data after import | Wrong company/FY selected | Check the selectors on this page and in the top bar |

See also [Common issues](../../faq/common-issues.md).

**Need more help?** Contact [support@finautoindia.com](mailto:support@finautoindia.com). Do not share API keys or PAN in email.
