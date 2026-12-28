<div align="center">

<img src="assets/logo-primary.webp" alt="FakturaPilot" width="260">

# FakturaPilot

### Electronic invoicing for the way small businesses work.

Create, inspect and organize structured invoices in one focused workspace for Germany.

[**Visit website ↗**](https://fakturapilot.de/) &nbsp;·&nbsp; [**Product documentation ↗**](https://fakturapilot.de/docs) &nbsp;·&nbsp; [**Invoice checker ↗**](https://fakturapilot.de/e-rechnung-pruefen)

<br>

![XRechnung](https://img.shields.io/badge/XRechnung-261B36?style=flat-square)
![ZUGFeRD / Factur-X](https://img.shields.io/badge/ZUGFeRD%20%2F%20Factur--X-6941C6?style=flat-square)
![Community](https://img.shields.io/badge/Community%20Hub-D6C4F4?style=flat-square&labelColor=261B36)

[English](#overview) · [Deutsch](docs/de.md) · [Hindi / Hinglish](docs/hi.md)

</div>

---

## Overview

FakturaPilot is a hosted invoicing workspace by Krishna Labs. It brings invoice preparation, structured exports and document workflows together for freelancers and small businesses in Germany.

The project addresses a practical gap between creating a readable invoice and preparing structured data for electronic exchange. Guided workflows help users review their information before exporting or delivering a document.

![FakturaPilot Core Workspace design concept](assets/core-workspace.png)

*Core Workspace design concept with illustrative data. Screens illustrate product direction and may differ from the current application.*

## Product workspace

| Area | What it helps you do |
| --- | --- |
| Invoice assistant | Prepare customer details, line items and invoice previews |
| Structured exports | Work with XRechnung XML and ZUGFeRD / Factur-X hybrid formats |
| Invoice checker | Inspect supported files and understand validation messages |
| Document archive | Retrieve finalized invoice documents |
| Smart Inbox | Review incoming messages and supported attachments |
| Accounting workflows | Explore supported DATEV exports and bank reconciliation |
| Customer workflows | Manage customer information and supported delivery flows |

Availability depends on the product version and plan. Consult the [official website](https://fakturapilot.de/) for current offerings.

## How the workflow fits together

![Animated invoice workflow from draft through validation, export and archive](assets/workflow.webp)

*Illustrated workflow. Available actions depend on your plan.*

```mermaid
flowchart TD
  A[Business and customer details] --> B[Invoice assistant]
  B --> C[Review and validation]
  C --> D[Supported export]
  D --> E[Delivery and archive]
```

## For developers

Explore the product's technical concepts, invoice formats and integration boundaries.

| Resource | Explore |
| --- | --- |
| [Developer guide](docs/developer-guide.md) | Conceptual architecture and trust boundaries |
| [Format guide](docs/formats.md) | XML, hybrid PDF and validation concepts |
| [MCP guide](docs/mcp.md) | Stateless tool design and availability boundaries |
| [Product workflows](docs/workflows.md) | Invoice and document journeys |
| [Product overview](docs/project-overview.md) | Audience, goals and product principles |

Validation guidance does not replace independent checks or professional tax advice. The MCP interface requires separate activation and verification.

## Community

- [Discuss the product](https://github.com/thekrishnalabs/fakturapilot-community/discussions)
- [Report a bug](https://github.com/thekrishnalabs/fakturapilot-community/issues/new?template=bug_report.yml)
- [Suggest an improvement](https://github.com/thekrishnalabs/fakturapilot-community/issues/new?template=feature_request.yml)
- [Public roadmap](ROADMAP.md) · [Contributing](CONTRIBUTING.md) · [Security policy](SECURITY.md)

Use fictional or redacted examples in public discussions. Send security reports privately through the security policy.

## Repository scope

This repository hosts public product documentation, brand materials and community feedback. The hosted application's source and operational configuration remain private. No software license is granted here.

---

<div align="center">

**FakturaPilot · A Krishna Labs product**

[Website](https://fakturapilot.de/) · [Contact](https://fakturapilot.de/kontakt) · [Brand guide](BRAND_GUIDE.md)

</div>
