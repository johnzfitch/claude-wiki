---
title: "SOX controls doc: the result"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__sox-controls-doc__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# SOX controls doc: the result

| Process narrative Order to Cash (Revenue and Accounts Receivable) |  |  |  |
| --- | --- | --- | --- |
| **Entity**<br>Lakeshore Software, Inc. | **Documentation**<br>Narrative + RCM + flowchart | **Reference**<br>SOX 404 · Revenue & AR cycle | **Version**<br>FY26 v1.0 (draft) |
| **Prepared by**<br>Claude draft; review: Astrid Harris, SOX PMO | **Walkthrough**<br>18 Apr 2026, AR team | **Process owner (reviewer)**<br>Omar Johansson, Controller | **Supersedes**<br>FY25 v2.1 |

## Scope and systems

Order to cash from customer master through cash application and credit memos: ten steps, controls `OTC-C01`–`OTC-C10`. Systems: NetSuite (ERP and billing), Salesforce (orders), JPMorgan lockbox (receipts). The narrative, the RCM, and the flowchart use the same step numbers, so the files agree.

## Narrative — steps 1–5

**4.1 Customer master · step 1.** New customers are created in NetSuite from signed order forms; field changes are logged and reviewed quarterly `[OTC-C01]`.

**4.2 Credit approval · step 2.** Finance sets a credit limit before first fulfillment; orders over limit hold automatically until released `[OTC-C02]`.

**4.3 Order entry · step 3.** Salesforce orders sync to NetSuite; billing terms are matched to the signed order form before invoicing `[OTC-C03]`.

**4.4 Fulfillment · step 4.** Provisioning events gate billing — no invoice starts without an activation record `[OTC-C04]`.

**4.5 Invoicing · step 5.** Invoices generate from rate cards; manual price overrides require Sales VP and Controller approval `[OTC-C05]`.

## Narrative — steps 6–8

**4.6 Revenue recognition · step 6.** Schedules follow ASC 606 templates; the month-end recognition run is reviewed by the Revenue Manager `[OTC-C06]`.

**4.7 Collections · step 7.** Dunning at 15/30/45 days past due; disputes tracked in the collections queue `[OTC-C07]`.

### 4.8 Cash application · step 8

The JPMorgan lockbox file is received at 7:00 each morning and loaded to NetSuite, which matches receipts to open invoices on invoice number and amount. Unmatched receipts fall to an exceptions queue worked by the AR Specialist and cleared within two business days `[OTC-C08]`.

OTC-C08

Lockbox file auto-matched on invoice number and amount; exceptions cleared within 2 business days

Owner **AR Specialist**  
Frequency **Daily**  
Key **No**

## Narrative — steps 9–10

### 4.9 Credit memos and adjustments · step 9

Credit memos for pricing corrections, returns and goodwill adjustments are created in NetSuite by the AR Specialist or the AR Supervisor, with the originating case or RMA number in the memo field. Memos under $5,000 are approved by the AR Supervisor; memos of $5,000 and above route by workflow to the Controller, currently the Assistant Controller in an acting capacity `[OTC-C09]`. Approved memos post to the customer account and appear on the daily credit-memo register.

OTC-C09

Credit memos under $5,000 approved by AR Supervisor; $5,000 and above by Controller (acting: Assistant Controller)

Owner **AR Supervisor / Controller**  
Frequency **Per memo**  
Key **Yes**

### 4.10 Month-end AR close · step 10

The AR subledger is reconciled to the general ledger and the aging is reviewed at each close; reconciling items are cleared or explained before sign-off `[OTC-C10]`.

OTC-C10

AR subledger reconciled to GL; aging reviewed and reconciling items dispositioned before close sign-off

Owner **Assistant Controller**  
Frequency **Monthly**  
Key **Yes**

## Risk and control matrix

| Step | Risk | Control | Owner | Frequency | Key |
| --- | --- | --- | --- | --- | --- |
| 1 | Fictitious or duplicate customers | `OTC-C01` quarterly review of master-file changes | Revenue Manager | Quarterly | No |
| 2 | Sales to uncreditworthy customers | `OTC-C02` automated over-limit order hold | Finance Manager | Per order | No |
| 3 | Billed terms differ from contract | `OTC-C03` order-to-contract match before invoicing | AR Specialist | Per order | Yes |
| 4 | Billing before delivery | `OTC-C04` activation-record gate (automated) | Billing system | Per order | No |
| 5 | Unauthorized pricing | `OTC-C05` dual approval of price overrides | Controller | Per override | Yes |
| 6 | Revenue misstated | `OTC-C06` review of month-end recognition run | Revenue Manager | Monthly | Yes |
| 7 | Stale receivables unnoticed | `OTC-C07` dunning cadence and dispute queue | AR Specialist | Daily | No |
| 8 | Receipts misapplied | `OTC-C08` auto-match + exception queue | AR Specialist | Daily | No |
| 9 | Improper credits reduce AR | `OTC-C09` tiered memo approval | AR Supervisor / Controller | Per memo | Yes |
| 10 | Subledger differs from GL | `OTC-C10` monthly AR reconciliation | Assistant Controller | Monthly | Yes |

Full matrix with test attributes: OTC-RCM-FY26.xlsx. Step numbers match the narrative sections 4.1–4.10 and the flowchart on page 5.

## Flowchart — steps 1–10

1 Customer master setup C01  
2 Credit approval C02  
3 Order entry & match C03  
4 Fulfillment gate C04  
5 Invoicing C05  
6 Revenue recognition C06  
7 Collections C07  
8 Cash application C08 · F2  
9 Credit memos C09 · F1 F3  
10 Month-end AR close C10

Read left-to-right, top-to-bottom; amber boxes carry a flag below.

## Flags

F1 · Segregation of duties — step 9  
The AR Supervisor can both *create* and *approve* credit memos under $5,000. Route sub-$5,000 approvals to a role that cannot create memos, or drop the self-approval threshold to $0.

F2 · Missing control — step 8  
Nothing verifies that lockbox deposits per the bank equal receipts applied in NetSuite; a dropped file surfaces only at month-end. Proposed `OTC-C11`: daily completeness check, AR Supervisor, Key.

F3 · Undocumented delegation — step 9  
$5,000-and-above approvals sit with the Controller but are exercised by the Assistant Controller in an acting capacity. Document the delegation with an end date, or move the authority formally.
