---
title: Depreciation by Asset
client_version: "9.0"
controller: depreciation
function: by_asset
keywords:
  - asset detail
  - depreciation history
  - single asset
symptoms:
  - asset history missing
---

# Depreciation by asset

Drill into a single fixed asset to review its year-wise depreciation schedule.

## Prerequisites

- Asset exists in [Fixed asset register](register.md)

## Steps

### Step 1: Open by-asset view

1. Go to **Fixed Assets → Register**.
2. On the asset row, click the **Depreciation Table** icon. The page title is **Depreciation Table**.

![Depreciation by asset detail view](../../assets/images/depreciation/by-asset-01.png)

### Step 2: Review the year-wise schedule

1. Review **FY**, **Opening WDV**, **Balance Days**, **Days Used In Year**, **Dep Rate**, **Dep Amount**, **Residual Value**, **Net Block**, and **Acc Dep**.
2. Use the grid **Excel** export if you need a copy of this schedule.
3. Cross-check the current FY row against [Depreciation chart](chart.md). Capitalization, purchase, and sale values stay on the [Register](register.md).

## Related links

- [Fixed asset register](register.md)
- [Asset shifts](asset-shifts.md)

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| Asset not found | Wrong company/FY | Switch company bar selection |
| History incomplete | Asset added mid-year | Verify capitalization date on the Register |

See also [Common issues](../../faq/common-issues.md).

**Need more help?** Contact [support@finautoindia.com](mailto:support@finautoindia.com). Do not share API keys or PAN in email.
