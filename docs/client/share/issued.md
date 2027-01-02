---
title: Issued Capital
client_version: "9.0"
controller: share
function: capital_issued
keywords:
  - issued shares
  - allotment
symptoms:
  - issued exceeds authorized
---

# Issued capital

Record shares issued to shareholders up to authorized limits.

## Prerequisites

- [Authorized capital](authorized.md) configured
- Allotment dates and counts from board resolutions

## Steps

### Step 1: Open issued capital

1. Go to **Share → Issued Capital**.
2. Confirm the page title is **Share Capital Issued**, then review issued classes. **No Shares** is calculated from capital and face value.

![Issued capital grid](../../assets/images/share/issued-01.png)

### Step 2: Add issuance

1. Click **Add** and enter **Ref No**, **Issued Capital**, **Issue Date**, **Share Type**, **Percentage**, and **Face Value**.
2. Confirm **No Shares** after save.
3. Update [Subscribed capital](subscribed.md) and [Payments](payments.md) as needed.

## Related links

- [Authorized capital](authorized.md)
- [Transfer logs](transfer-logs.md)
- [Holding report](holding-report.md)

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| Validation on share count | Exceeds authorized | Increase authorized capital |
| Holding % wrong | Missing transfer log | Post transfers in [Transfer logs](transfer-logs.md) |

See also [Common issues](../../faq/common-issues.md).

**Need more help?** Contact [support@finautoindia.com](mailto:support@finautoindia.com). Do not share API keys or PAN in email.
