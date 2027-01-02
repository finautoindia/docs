---
title: Subscribed Capital
client_version: "9.0"
controller: share
function: capital_subscribed
keywords:
  - subscribed shares
  - share capital import
  - excel template
symptoms:
  - share import failed
---

# Subscribed capital

Record shares subscribed by shareholders and import bulk share capital data from Excel.

## Prerequisites

- [Authorised capital](authorized.md) defined, or let first-time subscribed import derive authorised and issued totals
- [Holders](holders.md) list (can be created via import)

## Steps

### Step 1: Open subscribed capital

1. Go to **Share → Subscribed Capital**.
2. Confirm the page title is **Shares Subscribed**, then review subscribed amounts per shareholder and class. **No Shares** is calculated.

![Subscribed capital grid with Excel template link](../../assets/images/share/subscribed-01.png)

### Step 2: Import from Excel

1. Go to **Import → From Excel**.
2. On the **Share capital** card, download either:
   - **subscribed only (recommended)** — sheet `Shares Subscribed`
   - **full (all share sheets)** — authorised, issued, buyback, holders, subscribed, payments, and transfer logs
3. Fill the sheets you need. Keep sheet names and header labels unchanged.
4. Upload the workbook on the **Share capital** card and click **Import**.

This page has no **Download Excel Template** control. Share capital import is company-level, not FY data import. The company package zip also includes a share-capital workbook.

### Step 3: Verify holdings

1. Update [Holders](holders.md) categories after import.
2. Open [Holding report](holding-report.md) to confirm percentages.

## Related links

- [Holders](holders.md)
- [Payments](payments.md)
- [Import from Excel](../import/excel.md)

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| Import rejected | Changed sheet names or headers | Use the downloaded template from **Import → From Excel** |
| Totals do not tie | Rounding or missing sheets | Re-check face value, share type, and subscribed amounts |

See also [Common issues](../../faq/common-issues.md).

**Need more help?** Contact [support@finautoindia.com](mailto:support@finautoindia.com). Do not share API keys or PAN in email.
