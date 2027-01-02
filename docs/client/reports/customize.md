---
title: Customize Reports
client_version: "9.0"
controller: reports
function: customize
keywords:
  - report customization
  - accounting policies
  - disclosure notes
symptoms:
  - custom note missing
  - report format wrong
  - excel does not match
---

# Customize reports

Upload a company-specific **Accounting Policies** workbook that FinAuto merges into the generated balance sheet package.

## Prerequisites

- Company selected in the top bar
- Report format chosen on [Manage company](../company/index.md)

## Steps

### Step 1: Open customization grid

1. Go to **Reports → Customize**.
2. Review existing customization rows for the company.

![Customize reports grid with accounting policy entries](../../assets/images/reports/customize-01.png)

### Step 2: Download starter and prepare the file

1. Scroll to the bottom and download the **Accounting Policies starter (.xlsx)**.
2. Edit the sheet contents with your disclosure text.
3. Save as **`.xlsx`** (if you started from a balance sheet `.xlsm`, use Save As → Excel Workbook).

Accepted sheet names (any one is enough):

| Balance sheet format | Sheet name |
|----------------------|------------|
| Company / 2022 formats | `Accounting Policies` |
| Ind AS Annual / Quarterly | `Corp Info & Acctg Policies` |
| Legacy LLP | `Acctg Policies` |

### Step 3: Add the customization

1. Click **Add**.
2. Set **Report Type** (`BalanceSheet`) and **Report Section** to **Accounting Policies**.
3. Upload the `.xlsx` file in **Report** and set **Position** (leave `0` for the system default).
4. Click **Submit**, then generate [Balance sheet](balance-sheet.md) and confirm the policies sheet was replaced (not duplicated).

## Related links

- [Balance sheet](balance-sheet.md)
- [Manage company](../company/index.md)
- [Fixed asset register](../depreciation/register.md)

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| Excel file should contain a sheet named… | Wrong sheet title | Rename the sheet to one of the accepted names above |
| Upload a valid excel file | Wrong extension | Save as `.xlsx` before upload |
| Note not in BS | Wrong company or format | Verify company bar and report format |
| Already configured | A policies file already exists for this company | Edit or delete the existing row before adding another |

See also [Common issues](../../faq/common-issues.md).

**Need more help?** Contact [support@finautoindia.com](mailto:support@finautoindia.com). Do not share API keys or PAN in email.
