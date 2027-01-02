---
title: Ledgers
client_version: "9.0"
controller: ledger
function: index
keywords:
  - ledgers
  - trial balance
  - auto-code
  - export
symptoms:
  - ledger codes missing
  - balance sheet unclassified ledgers
---

# Ledgers

View and edit ledger accounts for the selected company and financial year, run auto-code, and export trial balance data.

## Prerequisites

- Company and financial year selected
- Trial balance data imported ([Excel](../import/excel.md) or [Tally](../import/tally.md))

## Steps

### Step 1: Open ledgers

1. Go to **Trial Balance → Ledgers**.
2. Review balances in the grid; use search and sort as needed.

### Step 2: Auto-code (optional)

1. If ledgers lack schedule codes, use **Auto Code** in the page header when that action is enabled.
2. Use **Carry Codes** to copy codes from another year when ledger names match.
3. Tick **Override** only when you want existing codes replaced.
4. Review mapped codes before generating reports. Locked financial years hide these coding actions.

### Step 3: Export

1. Use the grid **Excel** export to download ledger data for review or round-trips.
2. Re-import changes on **Import → From Excel** using the **Ledgers** card.

![Ledgers grid with page header, company bar, and trial balance columns](../../assets/images/trial-balance/ledgers-index-01.png)

*Screenshot: FinAuto Client v9.0 — Trial Balance → Ledgers*

## Related links

- [Import from Tally](../import/tally.md)
- [Import Excel](../import/excel.md)
- [Coding rules](../../configuration/coding.md)
- [Balance sheet](../reports/balance-sheet.md)

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| Unclassified ledger on balance sheet | Missing code | Run auto-code or assign codes manually / in Tally |
| Empty grid | Wrong FY or no import | Confirm FY; re-import trial balance |
| Auto-code disabled | Feature off or metadata not refreshed | Enable **Enable Auto Code Feature** on **Configuration → Service**, then click **Update** |

See also [Common issues](../../faq/common-issues.md).

**Need more help?** Contact [support@finautoindia.com](mailto:support@finautoindia.com). Do not share API keys or PAN in email.
