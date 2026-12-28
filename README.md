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
