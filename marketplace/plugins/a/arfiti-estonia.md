---
title: "Arfiti Estonia"
source_url: https://claude.com/marketplace/plugins/arfiti-estonia
description: "Estonia country pack for the Arfiti ERP: the monthly VAT return (KMD2 CSV and XSD-validated XML with the KMD INF annex, pre-close validation gate, EC Sales List), gross-to-net payroll with the TSD declaration, the annual report with XBRL for the e-Business Register, and a guided build of a full year's books."
updated: 2026-12-28
---

# Arfiti Estonia

Estonia country pack for the Arfiti ERP: the monthly VAT return (KMD2 CSV and XSD-validated XML with the KMD INF annex, pre-close validation gate, EC Sales List), gross-to-net payroll with the TSD declaration, the annual report with XBRL for the e-Business Register, and a guided build of a full year's books.

[Add to Claude](https://claude.ai/plugins/id/b66da462-df6d-45c4-a108-9b0ac52ddeb9%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Arfiti
- **Categories:** Finance, Financial services, Files and documents, Finances
- **Source:** [GitHub](https://github.com/arfiti-technologies/arfiti-plugins/tree/HEAD/arfiti-ee)
- **Listed:** December 2026
- **More info:** [Developer website](https://arfiti.com/plugins/arfiti-ee), [Documentation](https://arfiti.com/plugins/arfiti-ee), [Privacy policy](https://arfiti.com/legal/privacy), [Terms of service](https://arfiti.com/legal/terms)

## What’s included

### Connectors

- **Arfiti**: Connects to mcp.arfiti.com

### Skills

- **estonian-annual-report**: Prepares the majandusaasta aruanne (annual report) for Estonian Business Register filing via ariregister.rik.ee
- **estonian-payroll**: Calculates Estonian payroll (gross-to-net) with income tax, social tax, unemployment insurance, funded pension, and voluntary deductions. Submits results to the ERP via submit_calculation.
- **estonian-vat-declaration**: Prepares the monthly Estonian VAT return (KMD) in the official KMD2 format — pre-close validation gate, KMD2 machine CSV + XSD-validated XML with KMD INF annex, GL reconciliation, and file→lock workfl…
- **year-end-bookkeeping**: Builds a full year's accounting from scratch for an Estonian company (OU/AS). Guides through chart of accounts setup, opening balances, bank statement processing, source document posting, reconciliati…

### Commands

- **/calculate-payroll**: Calculate gross-to-net payroll for an Estonian legal entity and submit results to the ERP.
- **/check-prerequisites**: Check if the legal entity is ready for annual report preparation
- **/check-progress**: Check the overall progress of year-end bookkeeping across all 5 phases. Shows what's done, what's next, and any issues.
- **/fill-gaps**: Phase 4 of year-end bookkeeping. Identify missing bills, invoices, and special transactions. Post source documents and year-end adjustments.
- **/generate-tsd**: Generate the Estonian TSD payroll-tax filing for e-MTA from a calculated/approved payroll run — the data-based (APA) XBRL GL payments file from the 10/2026 taxation period, the legacy tsd_vorm XML for…
- **/generate-xbrl-file**: Generate XBRL files (.xbrl + .xsd) for upload to ariregister.rik.ee
- **/generate-xbrl-mapping**: Generate account-to-XBRL element mapping table for portal data entry
- **/prepare-annual-report**: Prepare the full Estonian annual report (majandusaasta aruanne) for a legal entity
- **/prepare-ec-sales-list**: Prepare the EC Sales List (Form VD) for intra-Community B2B supplies — a validated, KMD-reconciled data table for e-MTA portal entry
- **/prepare-vat-declaration**: Prepare and validate the monthly Estonian VAT return (KMD) for e-MTA — runs the pre-close validation gate, then generates the KMD2 machine CSV + XSD-validated XML and the KMD INF annex. Hands off the…
- **/process-bank-statements**: Phase 3 of year-end bookkeeping. Read bank statements, create vendors/customers, classify transactions, and post them. Processes month by month.
- **/reconcile-and-close**: Phase 5 of year-end bookkeeping. Verify trial balance, balance sheet, reconcile bank accounts, close fiscal periods, and hand off to the annual report skill of this pack.
- **/setup-entity**: Phase 1 of year-end bookkeeping. Import chart of accounts, create bank accounts, and configure posting profiles for an Estonian company.
- **/upload-opening-balance**: Phase 2 of year-end bookkeeping. Import and verify opening balances from the prior year's balance sheet. Skip this for first-year companies.
