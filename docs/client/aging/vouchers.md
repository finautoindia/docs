---
title: Aging Vouchers
client_version: "9.0"
controller: aging
function: vouchers
keywords:
  - vouchers
  - aging import
symptoms:
  - vouchers not imported
  - aging empty
---

# Aging vouchers

Import or review voucher lines used to compute trade receivables and payables aging buckets.

## Prerequisites

- Company selected
- For Tally users: [Import from Tally](../import/tally.md) with **Import Data for Aging** checked

## Steps

### Step 1: Open vouchers grid

1. Go to **Aging → Vouchers**.
2. Review existing voucher rows for the selected company.

![Aging Vouchers grid with company bar and voucher import options](../../assets/images/aging/vouchers-01.png)

### Step 2: Import voucher data

**Tally users:** Vouchers import with Tally data when **Import Data for Aging** is enabled.

**Excel users:**

1. Go to **Import → From Excel**.
2. Download **AgingVouchersTemplate.xlsx** from the **Aging vouchers** card.
3. Keep the sheet name **Aging Vouchers**. External Id must match the related ledger; Ref No must be unique per voucher.
4. Upload the file on that card and click **Import**.
5. Confirm rows appear on **Aging → Vouchers**.

This page has no template download. Aging report Excel files from **Aging → Report** are aging output, not voucher import files. Aging voucher import is company-level and stays available when the FY is locked.

### Step 3: Refresh aging

1. Open [Trade receivables](receivables.md) and [Trade payables](payables.md).
2. Click **Calculate** for the current period.
3. Generate the [Aging report](report.md).

## Related links

- [Aging report](report.md)
- [Import from Tally](../import/tally.md)
- [Import from Excel](../import/excel.md)

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| No vouchers after Tally import | Aging option not ticked | Re-import with **Import Data for Aging** enabled |
| Excel import rejected | Wrong sheet name or headers | Use `AgingVouchersTemplate.xlsx` and keep the `Aging Vouchers` sheet |
| Aging buckets wrong | Prior FY outstanding | Import prior-year vouchers |

See also [Common issues](../../faq/common-issues.md).

**Need more help?** Contact [support@finautoindia.com](mailto:support@finautoindia.com). Do not share API keys or PAN in email.
