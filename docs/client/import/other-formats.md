---
title: Other Formats
client_version: "9.0"
controller: other
function: import_excel
keywords:
  - third party
  - trial balance formats
  - other erp
symptoms:
  - unsupported format
---

# Import other formats

Import trial balance and related data from third-party Excel layouts using the **Other Formats** import workflow.

## Prerequisites

- Source file matching the supported Format 1 trial balance layout
- Company status and income tax number for the entity in the file

## Steps

### Step 1: Open other formats import

1. Go to **Import → Other Formats**.
2. Leave **Import source** on **Format 1** and click **Download Format 1 template** if you need a blank file (`TrialBalanceFormat1.xlsx`).
3. Enter **Status** and **Income Tax Number**. Company name and FY come from the Excel file.

![Other formats import page with file upload](../../assets/images/import/other-formats-01.png)

### Step 2: Upload and import

1. Choose the **Excel Data File**.
2. Click **Import**.
3. Review any validation errors. Locked financial years in the file are skipped.

## Related links

- [Import from Excel](excel.md)
- [Ledgers](../trial-balance/ledgers.md)

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| Unsupported layout | Wrong file type | Use the Format 1 template from this page |
| Validation errors | Extra header rows or changed columns | Keep the Format 1 header row unchanged |

See also [Common issues](../../faq/common-issues.md).

**Need more help?** Contact [support@finautoindia.com](mailto:support@finautoindia.com). Do not share API keys or PAN in email.
