---
title: Holders
client_version: "9.0"
controller: share
function: holders
keywords:
  - shareholders
  - holder category
  - promoter
symptoms:
  - holder category missing
---

# Holders

Maintain the shareholder master list and assign holder categories (promoter, holding company, public, etc.).

## Prerequisites

- Company selected
- Shareholder list from statutory registers or a share-capital import

## Steps

### Step 1: Open holder list

1. Go to **Share → Holders**.
2. Confirm the page title is **Share Holders**, then review **Name**, **Share Holder Id**, and **Holder Type**.

![Shareholders grid with holder categories](../../assets/images/share/holders-01.png)

### Step 2: Add or categorize holders

1. Click **Add** for new shareholders or edit existing rows.
2. Set **holder type** (category) for each shareholder — required for correct disclosure in [Holding report](holding-report.md).

### Step 3: Import via Excel (optional)

1. Go to **Import → From Excel**.
2. Download the **full** share capital template from the **Share capital** card.
3. Fill the **Share Holders** sheet (and other share capital sheets as needed). Keep sheet names and headers unchanged.
4. Upload the workbook on the **Share capital** card, then return here to verify holder categories.

The holders page has no template download. A subscribed-only import can create missing holders with a default category; review those rows here after import.

## Related links

- [Subscribed capital](subscribed.md)
- [Transfer logs](transfer-logs.md)
- [Holding report](holding-report.md)
- [Import from Excel](../import/excel.md)

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| Holder missing after import | Template row skipped | Re-import with a valid shareholder name |
| Wrong disclosure bucket | Category not set | Edit holder type on this grid |

See also [Common issues](../../faq/common-issues.md).

**Need more help?** Contact [support@finautoindia.com](mailto:support@finautoindia.com). Do not share API keys or PAN in email.
