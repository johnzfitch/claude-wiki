---
title: "Manufacturing"
source_url: https://claude.com/solutions/manufacturing
description: "Claude connects to the systems your facility already runs and drafts the quotes, quality reports, production reports, and sourcing packages your team builds by hand, for them to review and approve."
updated: 2026-12-18
---

# Manufacturing

**Built for people who build things**

Claude helps your teams price new jobs, write up quality issues, and diagnose machine breakdowns from your facility’s records. It works through the steps, and your experts make the call.

## Designed to work on day one

### Works with your systems

Start from the ERP records, drawings, and procedures you have today. Claude meets your team where the work already happens. Vendors’ systems remain the system of record.

### Skills adapt to your procedures

Skills are a starting point. Your team adapts them to its own forms and procedures, picks one process to measure first, and builds new skills for work only your facility does.

### Drafts come with context

See where figures came from: drafts can link to the drawing, requirement, or record behind them. Claude can flag what a template might miss, like a failure that has happened before.

### Approvals stay with your team

Quality, estimating, and production teams can review drafts. On Team and Enterprise plans, owners can require approval before a plugin changes anything, or block changes.

[Visit the Trust Center](https://trust.anthropic.com/)

**Introducing Claude for Manufacturing**

Draft quotes, reports, and supplier requests that start in your systems and are built to end with your review.

[Read the announcement](../../blog/2026/claude-for-manufacturing.md)

## How manufacturing teams use Claude

### Inspection to CAPA: Turn a failed inspection into a draft 8D

Share an inspection finding and Claude writes the NCR against its requirement, checks past NCRs for the same failure, ranks likely causes with evidence for each, and drafts the 8D. Your quality engineer reviews and signs.

> **Prompt:** Draft the 8D for the INSP-1105 bore nonconformance.
>
> **Plugins:** [Infor](https://claude.com/marketplace/plugins/infor), [Microsoft 365](https://claude.com/marketplace/plugins/microsoft-365)

> **8D: DRAFT customer version**
>
> *Controlled 8D template: not on file; standard eight-discipline structure used.*
>
> **D1: Team (proposed roles; owner edits)**
>
> - Lead: quality engineering, unassigned
> - Finder: inspection
> - Production supervisor, unassigned
> - Boring-operation operator, unassigned
> - Metrology / calibration owner, unassigned
> - Reviewer: quality review
>
> **D2: Problem description**
>
> - **Requirement:** DWG-PN-305 Rev B, Sheet 1, detail A, zone C3: bore Ø12.000–12.025 mm.
> - Found 2026-11-05 09:10 EST, INSP-1105, by inspection: 4 of 8 sequentially sampled pieces from LOT-1105 (WO-305) above 12.025 mm (pieces 4, 5, 6, 8; max 12.034 mm, 0.009 mm over).
> - **Gauge:** the inspection gauge; calibration unverified, so measurement validity is unconfirmed.
> - **Scope:** whole lot suspect. Reported lot quantity: 200, unreconciled; wider suspect scope unknown. This does not establish that all pieces are defective.
> - **Prior nonconformance on the same part and characteristic:** 2 Oct 2026. Whether its CAPA held is unknown.
>
> **D3: Interim containment (plan confirmed; execution unverified)**
>
> - Reported done (supervisor, 09:25, unverified): operation stopped; red hold tag on lot rack; all 200 reported onsite, none shipped.
> - **Open, owners unassigned:** shipment-record check covering installed-at-customer, at-customer and in-transit (immediate); verify segregation, count lot, ERP hold (immediate); confirm none in finished goods (same day).
> - **Held:** 100% inspection, until the inspection gauge is verified. Not authorized: disposition, release, restart, inspection execution.
>
> **D4: Root cause**
>
> **Status:** ROOT CAUSE NOT VALIDATED. Ranked candidates below; the leading candidate is weakly ahead and not confirmed.
>
> **Occurrence, candidate 1 (leading, weak): setup offset error after insert change**
>
> - **Chain:** insert changed 08:40 → offset adjusted → offset left bore cutting oversize → parts ran oversize until 09:10 sample.
> - **Link 1** insert changed. For: process note C, 08:40. Against: none.
> - **Link 2** offset adjusted. For: note C says adjusted. Against: no offset log; value unknown. WEAK POINT: no record of the value set.
> - **Link 3** bore cut oversize. For: 4 of 8 over (A); an operator-reported suspicion of a setting error (unvalidated). Against: pieces 1–3 and 7 in limits; readings rise across 1–5 rather than step; which pieces were cut after 08:40 is unknown; gauge unverified.
> - **Confirm:** CNC offset history shows a changed bore offset at 08:40 AND retained post-08:40 pieces are oversize on a verified gauge.
> - **Rule out:** retained pieces re-measure within limits on a verified gauge, or pieces cut before 08:40 are equally oversize.
>
> **Occurrence, candidate 2 (unresolved, cannot be excluded): gauge reads high**
>
> - **Chain:** the inspection gauge out of calibration or mis-set → readings biased high → in-limit bores reported oversize.
> - **Link 1** gauge out of cal. For: certificate unavailable (A). Against: unavailable is not lapsed.
> - **Link 2** readings biased high. For: none. WEAK POINT. Note: a uniform +0.009 mm bias would put all 8 readings within limits (lowest becomes 12.002 mm), so the data cannot exclude it. Against: no evidence of bias.
> - **Confirm:** the inspection gauge reads a certified master outside its accuracy.
> - **Rule out:** the inspection gauge reads a certified master within its accuracy.
>
> **Occurrence, candidate 3 (weakest): progressive drift**
>
> - **Chain:** thermal growth or edge build-up after restart → bore grows across the run → later pieces oversize.
> - **Link 1** drift mechanism. For: none. WEAK POINT. Against: new insert at 08:40 argues against wear; no sensor or thermal data.
> - **Link 2** bore grows across run. For: readings rise across pieces 1–5. Against: rise does not continue (pieces 6–8: 12.029, 12.021, 12.030); six-points-increasing run rule not met (longest run 5).
> - **Confirm:** further sequential pieces on a verified gauge keep growing.
> - **Rule out:** a verified-gauge sequence shows a stable offset.
>
> **Cheapest discriminating test**
>
> Check the inspection gauge against a certified master, then re-measure retained pieces 1–8 on a verified instrument. Separates Candidate 2 from Candidates 1 and 3, and every other conclusion depends on it.
>
> **Escape / detection, candidate, not validated**
>
> Why it was not caught before 09:10: first-piece check after insert change is required by the work instruction per note C, but no first-piece approval exists for 08:40. Whether it was skipped, done and not recorded, or not applicable is unknown; the instruction's document-control record was not supplied.
>
> **Systemic, candidate, not validated**
>
> The prior nonconformance on this part and characteristic (2 Oct 2026) was closed after offset correction and retraining; its corrective action's effectiveness check has no results. Effectiveness unknown, not proven failed. Whether today's cause matches October's is not established.
>
> **D5: Permanent corrective actions**
>
> **Status:** PROPOSED, NOT CHOSEN. No owners, no dates. Contingent on the D4 test results.
>
> **P1: breaks Candidate 1, link 2 (offset value unrecorded/unverified)**
>
> After any insert change, record the offset value set and require a measured first piece on a verified gauge before the run continues.
>
> **P2: breaks Candidate 2, link 1 (gauge out of calibration)**
>
> **If confirmed:** quarantine the inspection gauge, recalibrate, and assess every inspection it performed since its last valid calibration.
>
> **Moved to D3 (containment, not corrective)**
>
> 100% inspection of the lot; ERP hold; shipment check.
>
> **Improvement, not corrective action**
>
> Review whether 8-piece sequential sampling is adequate for this characteristic.
>
> **D6: Implement and verify**
>
> **Placeholder.** Action implemented, implemented by and date, verification method and result, and verified by and date, all to be completed.
>
> **D7: Prevent recurrence**
>
> **Status:** PROPOSED, NOT APPROVED. The items below are QUESTIONS TO INVESTIGATE, not established facts. Missing evidence in the supplied extracts does not show how the prior CAPA was run.
>
> **Known (from supplied quality-history extract)**
>
> The prior nonconformance on this part (2 Oct 2026) was closed after offset correction and operator retraining. Its corrective action record lists retraining completed 4 Oct and an effectiveness field reading 'check next 3 lots'. No lot results, independent verification or closure evidence were supplied. Effectiveness is unknown, not proven failed.
>
> **Questions to investigate**
>
> - **Q1. Effectiveness check.** Did its corrective action's effectiveness check have an owner, a due date and a data source, and was it run? Records not supplied.
> - **Q2. Closure sequence.** When was the prior nonconformance closed relative to the effectiveness check, and what closure criteria applied? Records not supplied.
> - **Q3. Scope of the prior action.** Was retraining the only action under the prior corrective action, or were setup or first-piece controls also changed? The extract lists retraining; it may not be complete.
> - **Q4. Calibration visibility.** Was the inspection gauge's calibration status visible and checked at the point of use? Only the certificate's unavailability is known.
>
> **Candidate system changes (conditional on the answers; none selected)**
>
> - **If Q1 or Q2 shows a gap:** require effectiveness evidence before CAPA closure.
> - **If Q3 shows training-only control:** add a recorded first-piece release after insert or offset changes.
> - **If Q4 shows a gap:** record gauge calibration status with each inspection result.
>
> **D8: Close and recognize**
>
> **Placeholder.** Closure approval, date, effectiveness evidence reference and team recognition, all to be completed.
>
> **Redaction diff**
>
> **Gate 2: redaction diff approved by Quality Reviewer, 2026-11-05 10:07 EST.** Seven rows of personnel names and internal identifiers removed. Does not approve the 8D conclusions, corrective actions or release. Draft; unsent; no customer identified.

### RFQ to quote: Build a quote that shows its math

Forward an RFQ. Claude fills in your intake form, lists what’s missing from the drawing, and prices the job from cost history and similar past jobs. Your estimator reviews the draft quote before it goes out.

> **Prompt:** Build a quote workbook for PN-4471-B Rev 2 at 50 and 200 pieces.
>
> **Plugins:** Oracle NetSuite, [Microsoft 365](https://claude.com/marketplace/plugins/microsoft-365)

[Internal quote workbook in Excel with inquiry intake and bid check](https://assets.claude.ai/brand/artifacts/solutions/manufacturing/2-rfq-to-quote_spreadsheet.html?v=6)

### Open the morning report with last night’s numbers

Set the schedule once. Claude joins overnight production, downtime, and scrap exports into one report with output against plan and ranked OEE losses. Your supervisors start the day with it in hand.

> **Prompt:** Build the morning report workbook for Fairview 1103's Nov 2 shift.
>
> **Plugins:** [Infor](https://claude.com/marketplace/plugins/infor), [Microsoft 365](https://claude.com/marketplace/plugins/microsoft-365)

[Morning report workbook in Excel](https://assets.claude.ai/brand/artifacts/solutions/manufacturing/3-morning-report_email.html?v=4)

### Machine down: Rank likely causes when a machine goes down

Share recent sensor exports, maintenance history, photos, and your OEM manual. Claude ranks likely causes with evidence for a technician to check and decide on.

> **Prompt:** Diagnose why Mill 4 in cell B tripped on high spindle temperature.
>
> **Attachments:** Sensor Export (XLSX, 2.1 MB), OEM Manual (PDF, 8.4 MB)

> **Breakdown diagnosis, Mill 4, cell B**
>
> *Fairview Maintenance · Generated Nov 4, 2026 · data as of Nov 4, 2026 09:20 -05:00*
>
> **Do not reset or restart**
>
> - Isolation/lockout is **not confirmed.** Energy state is unknown, and the lube circuit may be under pressure.
> - Someone has asked to reset and finish the lot. This trip came with abnormal noise, which **TEST-CM-127** closed as "monitor" without a fix, and the noise has now returned with a trip. Do not bypass or repeatedly reset (OEM extract §4.2, sample).
> - The spindle and enclosure are still hot. Only qualified maintenance personnel inspect, after verified isolation and cool-down.
> - Restart criteria and machine limits must come from the actual OEM documentation. None were supplied.
>
> **What the data shows**
>
> - **TEST-DT-004 duration.** Value: Ongoing; Reading: End time unknown. Recorded as null, not zero. Not priced: no rate supplied.
> - **Lube pressure, bar.** Value: 3.2 → 0.9; Reading: Fell at every 5-min step while temp went 48→89 °C. Correlation, not cause.
> - **TEST-PM-020 overdue.** Value: 4 days; Reading: Lube filter inspection, 34 days since it was last done.
>
> **Ranked candidates**
>
> Advisory: technician step pending.
>
> - **1. Loss of spindle lubrication supply.** Confidence: low. First check: Reservoir level, wetness at the filter housing, local gauge. Cited: TEST-CM-119, TEST-PM-020.
> - **2. Restricted cooling path (inlet screen lint).** Confidence: low. First check: Visual check of the inlet screen, same visit. Cited: TEST-CM-101.
> - **3. Spindle bearing distress (maybe secondary).** Confidence: low. First check: After 1–2, per OEM procedure. Cited: TEST-CM-127.
> - **4. Instrumentation error.** Confidence: very low. First check: Logged vs local gauge. Cited: Guess.
>
> **PM proposal (draft, not applied)**
>
> Awaiting planner. Add reservoir level, a pressure reading and a check of the CM-119 fitting to **TEST-PM-020**. Keep the 30-day interval until the cause is confirmed, because the evidence does not show the interval is too long. Planner to confirm whether a cooling-screen PM exists. Define what "monitor" means for the CM-127 noise.
>
> **Sources**
>
> - **Photos.** Status: None attached.
> - **OEM manual.** Covers: Sample extract §4.2 only; no limits; Status: Extract only.
> - **Maintenance history (pasted).** Covers: Sep 3 – Oct 31; Status: No CMMS live; may miss recent tickets.
> - **Sensor window.** Covers: 08:50–09:20 -05:00; Status: Covers event; calibration unknown.
> - **Operator report / downtime log.** Covers: Nov 4 09:20; Status: Event-time.

### Trade study: Compare design variants on one slide

Set your target parameters. Claude generates variants in Autodesk Fusion from your engineer’s model, scores them side by side, and drafts the comparison for design review. Your design engineer checks it and shares it.

> **Prompt:** Compare the 3, 4 and 5 mm bracket wall thicknesses for PN-4471-B and recommend one in a short deck.
>
> **Plugin:** [Autodesk Fusion](https://claude.com/marketplace/plugins/autodesk-fusion)

[Bracket wall thickness trade study slides in PowerPoint](https://assets.claude.ai/brand/artifacts/solutions/manufacturing/5-trade-study_presentation.html?v=3)

## Claude works with your tools

Claude connects to ERP, CAD, and document systems.

> “Manufacturers need answers grounded in how their business really runs, and then the ability to act on them. Infor brings the industry depth and governed controls, allowing customers to access that industry-specific context in Claude or in Infor, wherever they choose to work. When AI begins managing your workflows, the system underneath matters more, not less.”
>
> — Kevin Samuelson, CEO of Infor

## Access starts and ends with your admins

Anthropic was founded to build AI that’s reliable and safe. In your facility, that means your admins set what Claude can reach and your team can review work before it goes out.

[Visit the Trust Center](https://trust.anthropic.com/)

### Choose what Claude can see

Your team chooses which systems to connect, and plugins generally follow each person’s permissions in those systems.

### Review every draft before it goes out

Claude drafts documents, like quotes and reports, for your manufacturing team to review and approve. It doesn’t operate equipment.

### Set who can use it

On Enterprise plans, admins can make the plugin available to one group or to everyone. Connectors are managed separately.

## More products and tools for manufacturing

### Infor in Claude plugin

Extend Infor to Claude. Ask questions, approve suggestions, and let Infor complete tasks like creating a purchase order or shifting production lines after unplanned downtime—without switching applications.

### Claude for Microsoft 365

Bring Claude to Word, Excel, PowerPoint, and Outlook, where your procedures, reports, and exports live.

### Claude Code

For engineering teams that write software and tests alongside the hardware they design.

### Claude Developer Platform

For teams building their own applications on Claude models, direct or through AWS, Google Cloud, and Microsoft Foundry.

## Introducing the Model Hardware Standard (Research preview)

A shared specification for AI agents to safely operate physical devices, now in a limited research preview with research labs and advanced manufacturers. It’s separate from the Claude for Manufacturing plugin, which drafts documents and doesn’t operate equipment.

[Read the announcement](../../news/2026/model-hardware-standard-research-preview.md)

## Manufacturing resources

- [The Model Hardware Standard, a research preview](../../news/2026/model-hardware-standard-research-preview.md) (Blog)
- [UST: writing and running the tests that check a hardware design](../../news/2026/ust-claude.md) (Customer story)
- [How to customize plugins in Claude](../../academy/tutorials/how-to-customize-plugins-in-cowork.md) (Tutorial)

## FAQs

### What is Claude for Manufacturing?

Claude for Manufacturing is Claude tailored to your facility. It’s AI for manufacturing teams, delivered as a plugin with [ready-made skills](../skills.md) for quoting, quality, operations, supply chain, and design. It connects to Oracle NetSuite, Microsoft 365, Autodesk Fusion, and Infor.

### What types of tasks can Claude for Manufacturing help me with?

With the [Claude for Manufacturing plugin](https://claude.com/marketplace/plugins), Claude drafts quotes, NCRs, 8Ds, and production reports from your facility’s records, and your team reviews each one.

### Does Claude replace our manufacturing quoting software?

No. Claude works from your ERP’s cost history, routings, and past jobs to draft a quote for your estimator to review. If you also run manufacturing estimating software, it stays in place, and Claude can work from the exports your team pulls from it.

### Where does Claude fit in a smart manufacturing plan?

Most smart manufacturing programs begin with sensors, new systems, and a data platform. Claude begins with the documents and exports your facility has today, so there’s no data project to finish first. Start with one process you measure, such as quoting or quality, and expand from there.

### Does Claude operate equipment in our facility?

No. Claude drafts documents for your team to review. It doesn’t run production control, operate equipment, or write to your systems of record. The [Model Hardware Standard](../../news/2026/model-hardware-standard-research-preview.md), a separate research preview, covers how AI could work with equipment in the future.

### Which plans include the plugin, and how do we install it?

The plugin is available on [paid plans](../pricing.md), including Enterprise bought through [AWS Marketplace](../partners/claude-on-aws.md). Admins install it from the [plugin directory](https://claude.com/marketplace/plugins). After that, anyone with access can say “set us up,” and Claude asks which systems you run, tests the connections, and lists anything still missing.

### We’re a process manufacturer. Is this for us?

Partly, today. The plugin fits best where each job gets its own quote, drawing, and routing, and where quality issues are written up as NCRs and 8Ds. Process manufacturers in food, CPG, chemicals, and steel can use the morning production report, breakdown diagnosis, and supplier skills right away. Skills are also adaptable, so your team can change the quoting and quality skills to match your batch records and procedures.
