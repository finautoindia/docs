---
title: AIS / TDS reconciliation
client_version: "9.0"
controller: ais_tds
function: index
keywords:
  - ais
  - tds
  - form 26as
  - reconciliation
symptoms:
  - ais tds menu missing
  - feature is not enabled
  - statement pan mismatch
---

# AIS / TDS reconciliation

Reconcile the company selected in FinAuto Client with the Annual Information Statement (AIS) and Form 26AS. The screens are part of FinAuto Client. There is no separate reconciliation installer or window.

The menu appears only when the FinAuto licence includes **AIS / TDS reconciliation**. Balance Sheet does not turn this feature on. An admin grants or removes the feature on the subscription. After the client syncs features, access follows that licence.

## Before you import

1. Select the company and financial year in the client bar.
2. Open **AIS / TDS**.
3. Confirm the company PAN and the April–March period.
4. Import only after that confirmation. PAN and statement files are not placed in the address bar.

Use the same company name that is open in Tally. A PAN alone does not select the books when the same PAN has more than one branch.

## Books

On **Books**, refresh from Tally when TallyPrime is running with that company open, or import XML (Data Interchange) masters and Day Book vouchers for the confirmed period.

Cancelled, optional and order vouchers do not inflate income. Income differences and TDS differences are shown separately.

If Tally is busy or not running, the page reports that and you can retry or use XML files.

## Statements

Load AIS as the structured transaction CSV or JSON, or Form 26AS Part I as PDF, readable text, or verified CSV. If the file shows a PAN or financial year that does not match the confirmed company and period, the load is rejected.

## Review and export

On **Review**, map a statement identity to a books party when needed, and accept a difference with a reason and remarks. **Export** downloads an Excel working paper with the reconciliation rows, differences and remarks.

## TAN add-on

The coding add-on used for financial-statement import is separate from the optional TAN field add-on. Reconciliation can read a deductor TAN from ledger notes when the TAN add-on is not loaded. Turn on **Read optional Tally TAN field** only after that add-on is loaded in Tally.

## Local data

Books, statements, review decisions and backups stay in a local reconciliation folder for the Windows user. Using reconciliation does not upload those files to the FinAuto server. FinAuto Client updates leave that folder in place.

## Updates

Reconciliation is installed and updated with FinAuto Client, including **Configuration → Updates**. A testing build that expires on a fixed date is not part of the customer client.
