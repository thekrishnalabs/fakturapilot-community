<div align="center">

<img src="assets/logo-primary.webp" alt="FakturaPilot" width="250">

# FakturaPilot

### Structured invoicing. A clearer workflow.

A focused e-invoicing workspace for freelancers and small businesses in Germany.

[**Explore FakturaPilot ↗**](https://fakturapilot.de/) · [Documentation](https://fakturapilot.de/docs) · [Invoice checker](https://fakturapilot.de/e-rechnung-pruefen)

[English](#overview) · [Deutsch](docs/de.md) · [Hindi / Hinglish](docs/hi.md)

<br>

<img src="assets/hero-v2.webp" alt="FakturaPilot workspace design concept in aubergine and lilac" width="100%">

<sub>Workspace design concept · Illustrative data</sub>

</div>

---

## Overview

FakturaPilot brings invoice preparation, structured document exports and related workflows into a hosted workspace by Krishna Labs. It is designed for people who need to move from business details to usable electronic invoices with clear review steps.

## Why FakturaPilot?

A visual invoice and a structured electronic invoice serve different purposes. Small teams need a practical way to prepare both, understand validation feedback and retrieve their documents.

| Challenge | Product approach |
| --- | --- |
| PDF-only workflows lack structured data | Support XML and hybrid invoice formats |
| Technical errors are difficult to interpret | Present field-level and format guidance |
| Documents and delivery are scattered | Organize invoice, archive and inbox workflows |
| Full accounting suites can be complex | Keep the experience focused on invoicing |

## Who it is designed for

- **Freelancers** can prepare invoices and review structured output through a guided flow.
- **Small businesses** can organize customer records and retrieve finalized documents where available.
- **Finance teams** can review supported accounting exports and reconciliation workflows.
- **Developers** can explore invoice formats and the boundaries of the proposed MCP interface.

## Inside the workspace

![Workspace map: customers, invoices, Smart Inbox and archive](assets/workspace-map.svg)

The workspace connects customer context with invoice preparation and document retrieval. Smart Inbox provides a separate place to review incoming messages and supported attachments. Feature availability depends on the account and release.

## Workspace capabilities

| Area | Purpose |
| --- | --- |
| Invoice assistant | Prepare customer details, positions, dates and previews |
| XRechnung | Generate structured XML in supported workflows |
| ZUGFeRD / Factur-X | Combine readable PDF and embedded invoice data |
| Invoice checker | Inspect supported invoice files and review findings |
| Archive | Retrieve finalized documents where storage is available |
| Smart Inbox | Review incoming messages and supported attachments |
| DATEV and banking | Prepare supported accounting handoffs and reconciliation |
| Customer workflows | Manage customer information and supported delivery options |

Availability varies by plan and release. Check the [product website](https://fakturapilot.de/) for current offerings.

## From draft to document

![Animated invoice workflow](assets/workflow.webp)

1. **Draft** — enter business and customer details, then add line items.
2. **Validate** — review missing fields and format feedback.
3. **Export** — choose an available document format.
4. **Archive** — retrieve finalized files through the supported workspace.

A readable PDF does not by itself establish e-invoice conformance. Check the applicable profile and recipient requirements independently.

## Understanding document formats

![Comparison of XRechnung, ZUGFeRD, Factur-X and PDF/A-3b](assets/document-formats.svg)

| Format | What to know |
| --- | --- |
| XRechnung | Structured XML for German electronic invoicing workflows. Applicable business rules matter alongside schema validity. |
| ZUGFeRD / Factur-X | Hybrid invoices combine a readable PDF with embedded structured invoice data. |
| PDF/A-3b | A PDF archival profile relevant to hybrid document packaging. PDF/A validation and XML validation are separate checks. |
| DATEV | Accounting handoff requires the correct export mapping and verification in the receiving workflow. |

Read the [format guide](docs/formats.md) for more context. Requirements and profile versions can change, so verify against the recipient's current specification.

## Common journeys

### Prepare an invoice

1. Set business details and select or create a customer.
2. Enter line items, dates and applicable tax information.
3. Review the preview and address validation feedback.
4. Finalize using an available export format and retrieve the document.

### Review an incoming document

1. Open the invoice checker or review a supported attachment in Smart Inbox.
2. Inspect extracted fields and any reported issues.
3. Confirm the relevant profile and recipient requirements before relying on the result.

### Hand off to accounting

Select the relevant finalized invoices and use an available DATEV export. Check the receiving system's import result and reconcile exceptions with your accounting team.

See the [workflow guide](docs/workflows.md) for more details.

## For developers

The public documentation explains product concepts and technical boundaries.

| Guide | Contents |
| --- | --- |
| [Developer guide](docs/developer-guide.md) | Conceptual architecture and trust boundaries |
| [Format guide](docs/formats.md) | XML, hybrid PDF, PDF/A and accounting export concepts |
| [MCP guide](docs/mcp.md) | Supplied-data tools and activation boundaries |
| [Workflow guide](docs/workflows.md) | Invoice and document journeys |
| [Product overview](docs/project-overview.md) | Audience, rationale and scope |
| [Brand guide](BRAND_GUIDE.md) | Visual identity and usage |

The MCP package describes stateless tools for drafting, calculation, preliminary validation and XML reading. Hosted availability requires separate verification.

### Integration boundaries

The public MCP design covers four supplied-data operations.

| Tool | Purpose |
| --- | --- |
| `create_invoice_draft` | Prepare an ephemeral draft |
| `calculate_invoice` | Calculate line and tax totals |
| `validate_invoice` | Run preliminary invoice checks |
| `read_einvoice` | Read supported XML header fields |

These tools are designed around caller-provided data. Saved records, paid finalization and email delivery are outside the public tool scope. Hosted availability requires verification.

### Privacy and trust

Use synthetic examples when exploring the documentation. Account boundaries, document access and billing entitlements are important application concerns. Public issues should never contain real invoices, identifiers or credentials. See the [security policy](SECURITY.md).

## Community

- [Discuss the product](https://github.com/thekrishnalabs/fakturapilot-community/discussions)
- [Report a bug](https://github.com/thekrishnalabs/fakturapilot-community/issues/new?template=bug_report.yml)
- [Suggest an improvement](https://github.com/thekrishnalabs/fakturapilot-community/issues/new?template=feature_request.yml)
- [Roadmap](ROADMAP.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

Use synthetic examples in public reports. Keep invoices, personal information, banking details and credentials private.

## Repository scope

This is the public showcase and community documentation hub. Application source and operational configuration remain private. This repository grants no software license. Product guidance does not replace legal or tax advice.

---

<div align="center">

**FakturaPilot · A Krishna Labs product**

[Website](https://fakturapilot.de/) · [Contact](https://fakturapilot.de/kontakt)

</div>
