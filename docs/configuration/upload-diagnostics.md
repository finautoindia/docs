---
title: Upload Diagnostics
client_version: "9.0"
controller: settings
function: upload_diagnostics
keywords:
  - diagnostics
  - tickets
  - logs
  - support
symptoms:
  - support asks for logs
---

# Upload diagnostics

Send local error tickets and web2py logs from this PC to FinAuto cloud so support can inspect a failure.

## Prerequisites

- [Service configuration](service.md) with a valid API key

## Steps

### Step 1: Open diagnostics

1. Go to **Configuration → Upload Diagnostics**.
2. Review **Pending tickets** and **Log files to include**.

### Step 2: Upload

1. Leave **Clean local tickets after successful upload** checked if you want tickets removed after a successful send.
2. Click **Upload Tickets & Logs**.
3. Confirm the success message.

Files are zipped on the client before upload. A new upload replaces any previous package for this registered account. Log files stay on the PC even when tickets are cleaned.

## Related links

- [Service configuration](service.md)
- [Common issues](../faq/common-issues.md)

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| Upload fails | Service API key missing or invalid | Update [Service](service.md) and retry |
| No log files listed | Client has not written logs yet | Reproduce the issue, then reopen this page |

**Need more help?** Contact [support@finautoindia.com](mailto:support@finautoindia.com). Do not share API keys or PAN in email.
