---
title: Transfer Logs
client_version: "9.0"
controller: share
function: transfer_logs
keywords:
  - share transfer
  - transmission
  - buyback adjustment
symptoms:
  - holding percentage wrong
---

# Transfer logs

Record holder allotments, withdrawals, and buyback adjustments that drive the holding report.

## Prerequisites

- [Holders](holders.md) and [Issued capital](issued.md) configured
- Action dates and holder names as registered in **Share Holders**

## Steps

### Step 1: Open transfer logs

1. Go to **Share → Transfer Logs**.
2. Confirm the page title is **Share Transfer Logs**, then review historical rows for the company.

![Share transfer logs grid](../../assets/images/share/transfer-logs-01.png)

### Step 2: Add transfer

1. Click **Add** and enter **Ref No**, **Share Holder**, **Capital**, **Action Type** (`allot`, `withdraw`, or `buyback`), **Action Date**, **Share Type**, **Percentage**, and **Face Value**. **No Shares** is calculated.
2. For a transfer between holders, add a **withdraw** row for the seller and an **allot** row for the buyer on the same date.
3. For [Buyback](buyback.md), post **buyback** or **withdraw** rows for the affected holders on the **same date** as the buyback entry.

### Step 3: Validate holdings

1. Open [Holding report](holding-report.md) as of FY end.
2. Confirm percentages sum to 100% for each share class.

## Related links

- [Buyback](buyback.md)
- [Holding report](holding-report.md)

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| Negative holding | Withdraw or buyback capital too high | Correct the capital on the transfer row |
| Buyback imbalance | Missing transfer log | Add matching holder rows on the buyback date |

See also [Common issues](../../faq/common-issues.md).

**Need more help?** Contact [support@finautoindia.com](mailto:support@finautoindia.com). Do not share API keys or PAN in email.
