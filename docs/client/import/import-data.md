---
title: Excel Templates
client_version: "9.0"
controller: excel
function: import_excel
keywords:
  - excel templates
  - ledgers export
  - stock export
  - round trip
symptoms:
  - template columns invalid
---

# Excel templates

Download blank templates from **Import → From Excel**, or export current rows from a module grid, edit the file, and re-import on the matching card.

`excel/import_data` redirects to this Excel hub. There is no separate **Import Data** menu item.

## Prerequisites

- Company and FY selected
- For fixed assets: depreciation method set on the company

## Templates on From Excel

| Card | Download | Notes |
|------|----------|-------|
| Ledgers | `LedgersTemplate.xlsx` | Mandatory: Name, Primary Group, Opening Balance, Total Debits, Total Credits, Closing Balance, External Id |
| Stock items | `StockItemsTemplate.xlsx` | Sheet `StockItems`, or the first sheet on a dedicated stock upload |
| Company package | `CompanyTemplate.zip` | Zip of company, FY, ledger, stock, fixed-asset, and share files |
| Aging vouchers | `AgingVouchersTemplate.xlsx` | Sheet must be named `Aging Vouchers` |
| Fixed assets | `FixedAssetsTemplate.xlsx` | Sheet must be named `FixedAssets` |
| Share capital | subscribed-only or full workbook | Subscribed-only: `Shares Subscribed`. Full: `Share Capital Authorized`, `Share Capital Issued`, `Share Capital BuyBack`, `Share Holders`, `Shares Subscribed`, `Share Payments`, `Share Transfer Logs`. Keep headers unchanged. |

Alternatively, open the module grid (for example **Trial Balance → Ledgers** or **Fixed Assets → Register**) and use **Excel** export of current rows, then re-import on **Import → From Excel**.

## Steps

1. Go to **Import → From Excel**.
2. Download the template for the card you need, or start from a grid Excel export.
3. Fill the rows. Keep sheet names and header labels unchanged.
4. Upload the file on the matching card and click **Import**.

!!! warning "Ledger and stock updates"
    Ledger and stock import updates matching rows and inserts new rows for the selected company and FY. Back up a grid Excel export before bulk changes.

## Related links

- [Import from Excel](excel.md)
- [Ledgers](../trial-balance/ledgers.md)
- [Stock items](../trial-balance/stock.md)
- [Fixed asset register](../depreciation/register.md)
- [Aging vouchers](../aging/vouchers.md)
- [Subscribed capital](../share/subscribed.md)

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| Column errors / mandatory headers missing | Edited headers or old template | Re-download from **Import → From Excel**; keep `External Id` for ledgers and stock |
| Sheet not found | Wrong sheet name | Use the sheet name listed above |
| Partial import | Wrong card used | Match the file to the upload card |

See also [Common issues](../../faq/common-issues.md).

**Need more help?** Contact [support@finautoindia.com](mailto:support@finautoindia.com). Do not share API keys or PAN in email.
