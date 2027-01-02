---
title: Depreciation Chart
client_version: "9.0"
controller: depreciation
function: depreciation
keywords:
  - depreciation schedule
  - wdv
  - slm
  - fy chart
symptoms:
  - depreciation not calculated
  - chart empty
---

# Depreciation chart

View the financial-year depreciation schedule with WDV, rates, amounts, and net block per asset.

## Prerequisites

- [Fixed asset register](register.md) imported
- Company depreciation method (SLM or WDV) set at company master

## Steps

### Step 1: Open depreciation chart

1. Go to **Fixed Assets → Depreciation**.
2. Confirm the page title is **Fixed Assets Depreciation**.
3. Select company and FY in the top bar if not already set.

![Depreciation chart grid with WDV and depreciation columns](../../assets/images/depreciation/chart-01.png)

### Step 2: Review calculations

1. Scan asset-wise columns such as **Purchase Value**, **Opening WDV**, **Useful Life**, **Dep Rate**, **Dep Amount**, and **Net Block**.
2. Click **Download** to save the fixed asset schedule workbook, or use the grid **Excel** export of visible columns.

### Step 3: Recalculate after changes

1. After register edits or method changes, allow recalculation to complete (large registers may take several minutes).

## Related links

- [Fixed asset register](register.md)
- [Depreciation by asset](by-asset.md)
- [Balance sheet](../reports/balance-sheet.md)

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| Zero depreciation | Missing useful life or rate | Edit asset in register |
| Long wait after method change | Large asset count | Wait for client message estimating recalculation time |
| Chart empty | No assets for FY | Import register data |

See also [Common issues](../../faq/common-issues.md).

**Need more help?** Contact [support@finautoindia.com](mailto:support@finautoindia.com). Do not share API keys or PAN in email.
