---
title: Resolve Import Conflicts
client_version: "9.0"
controller: tally
function: resolve_conflict
keywords:
  - branch conflict
  - tally import
  - duplicate branch
symptoms:
  - branch conflict on import
---

# Resolve branch conflict

Resolve a branch naming conflict when Tally import finds an income tax number already linked to existing branches.

## Prerequisites

- A Tally import that opened **Resolve Branch Conflict**

## Steps

### Step 1: Open conflict resolution

1. After import, FinAuto opens **Resolve Branch Conflict** when the income tax number is already linked to existing branches.
2. Review the branch choices on that page.

![Resolve conflicts screen listing branch mapping options](../../assets/images/import/resolve-conflict-01.png)

### Step 2: Map branches

1. Choose an existing **Branch Name**, or choose **Create New Branch**.
2. Submit the form. FinAuto returns to **Import from Tally**.

## Related links

- [Import from Tally](tally.md)
- [Branches](../company/branches.md)

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| Conflicts repeat | PAN changed between imports | Align PAN on HQ and branches |
| New branch created unexpectedly | Branch renamed in Tally | Map to existing branch manually |

See also [Common issues](../../faq/common-issues.md).

**Need more help?** Contact [support@finautoindia.com](mailto:support@finautoindia.com). Do not share API keys or PAN in email.
