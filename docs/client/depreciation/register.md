---
title: Fixed Asset Register
client_version: "9.0"
controller: depreciation
function: fixed_assets
keywords:
  - fixed assets
  - ppe register
  - opening wdv
  - excel import
symptoms:
  - depreciation method change slow
  - register import failed
---

# Fixed asset register

Import and maintain the Property, Plant & Equipment (PPE) register used for depreciation schedules and financial statement notes.

## Prerequisites

- Company created with **depreciation method** (SLM or WDV) set on [Manage company](../company/index.md)
- Audited opening WDV values for first-time import

## Steps

### Step 1: Open register

1. Go to **Fixed Assets → Register**.
2. Review existing asset rows for the selected company.

![Fixed Assets Register grid with company bar and import actions](../../assets/images/depreciation/register-01.png)

### Step 2: Import register (first time)

1. Go to **Import → From Excel** and download **FixedAssetsTemplate.xlsx** from the **Fixed assets** card, or use the grid **Excel** export from this Register page.
2. Enter asset-wise data including **opening WDV** per audited accounts. Keep the sheet name **FixedAssets**.
3. Upload the file on the **Fixed assets** card and click **Import**. A company-package import can also include a `FixedAssets` sheet.

![Opening WDV column in Excel template import for fixed assets](../../assets/images/depreciation/register-wdv-01.png)

!!! warning "Opening WDV"
    On first import, enter the last written down value (WDV) for each asset exactly as per audited financials. Incorrect opening WDV affects all future depreciation.

The From Excel card describes this import for private limited companies. Fixed-asset import is company-level and stays available when the FY is locked.

### Step 3: Year-on-year additions

- **Tally users:** Import yearly additions via [Import from Tally](../import/tally.md) with **Import Fixed Asset Additions** enabled.
- **Excel users:** Add new rows in the same template and re-import.

The register is used in generated financial statements (PPE notes with opening, additions, depreciation, closing WDV).

![PPE register plotted in financial statement notes](../../assets/images/depreciation/register-notes-01.png)

## Related links

- [Depreciation chart](chart.md)
- [Depreciation by asset](by-asset.md)
- [Asset shifts](asset-shifts.md)
- [Manage company](../company/index.md)
- [Import from Excel](../import/excel.md)
- [Excel templates](../import/import-data.md)

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| Import validation errors | Template columns missing or sheet not named `FixedAssets` | Re-download `FixedAssetsTemplate.xlsx` from **Import → From Excel** |
| Depreciation method change warning | Existing assets in register | Allow time for recalculation (shown when editing company) |
| PPE notes blank in BS | No register imported | Complete Step 2 import |

See also [Common issues](../../faq/common-issues.md).

**Need more help?** Contact [support@finautoindia.com](mailto:support@finautoindia.com). Do not share API keys or PAN in email.
