---
title: Asset Shifts
client_version: "9.0"
controller: depreciation
function: asset_shifts
keywords:
  - asset shift
  - double shift
  - triple shift
symptoms:
  - shift not reflected
---

# Asset shifts

Record double-shift and triple-shift working days for fixed assets in the selected financial year.

## Prerequisites

- Assets exist in [Fixed asset register](register.md)
- Company and financial year selected in the top bar

## Steps

### Step 1: Open asset shifts

1. Go to **Fixed Assets → Asset Shifts**.
2. Review existing shift entries for the selected FY.

![Asset shifts grid with company bar](../../assets/images/depreciation/asset-shifts-01.png)

### Step 2: Add shift days

1. Click **Add** and select the asset.
2. Enter **Double Shift Days** and **Triple Shift Days** for the selected FY.
3. Save. Each asset can have only one shift row per financial year.

## Related links

- [Fixed asset register](register.md)
- [Depreciation chart](chart.md)

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| Asset not in list | Not in register | Import asset in Register first |
| Already added for this asset | Shift row exists for the FY | Edit the existing row instead of adding another |

See also [Common issues](../../faq/common-issues.md).

**Need more help?** Contact [support@finautoindia.com](mailto:support@finautoindia.com). Do not share API keys or PAN in email.
