# FakturaPilot — Product Overview

## Executive summary

FakturaPilot is a focused SaaS product for electronic invoicing. It is built for freelancers and small businesses in Germany that need a practical way to create, inspect, organize and export invoices without adopting a complete accounting platform.

This document explains the product's purpose, audience, boundaries and operating principles for users, reviewers and developers.

## The core problem

Electronic invoicing is not just “export a PDF”. A useful workflow must account for:

- structured invoice data;
- machine-readable XML formats;
- readable documents for humans;
- validation and error interpretation;
- customer and invoice records;
- document storage and retrieval;
- email and export workflows;
- privacy and tenant separation;
- changing standards and business rules.

Small businesses often experience these concerns as separate tools and confusing terminology. FakturaPilot brings the most relevant workflow into one focused SaaS experience.

## Product thesis

FakturaPilot is intentionally narrower than an ERP. The product prioritizes:

1. clarity over feature sprawl;
2. guided workflows over technical jargon;
3. structured output over PDF-only output;
4. safe document handling over public data exposure;
5. practical validation guidance over unsupported compliance claims;
6. multilingual access for real users and teams.

## Intended audience

### Users

- freelancers and solo professionals;
- German small businesses;
- service businesses issuing recurring invoices;
- teams that need a lightweight invoice workspace.

### Technical audience

- developers integrating e-invoicing workflows;
- reviewers evaluating product architecture;
- contributors improving public documentation;
- people learning XRechnung, ZUGFeRD and Factur-X concepts.

## Product boundaries

FakturaPilot is not:

- a replacement for professional tax or accounting advice;
- a guarantee that an invoice will be accepted by every recipient;
- a generic ERP or full accounting ledger;
- a public source-code or self-hosting distribution;
- a license to reuse private production code.

## Conceptual user journey

1. A user configures their business and customer context.
2. The user prepares an invoice in the workspace.
3. The product applies relevant field and format checks.
4. The user exports or sends a supported invoice representation.
5. The document remains available through the appropriate archive workflow.
6. The user can inspect issues and improve the next invoice.

## Capability map

| Area | Product purpose |
| --- | --- |
| Invoice creation | Prepare business invoices with structured data |
| XRechnung | Support German structured XML workflows |
| ZUGFeRD / Factur-X | Combine human-readable PDF and embedded invoice data |
| Inspection | Help users understand supported invoice files |
| Validation guidance | Identify likely format and field problems |
| Archive | Keep finalized documents accessible |
| Exports | Provide supported downstream document formats |
| Community | Collect safe, actionable product feedback |

## Trust model

The product handles business documents, so trust is a first-class concern:

- keep customer data private;
- isolate accounts and business workspaces;
- avoid exposing credentials or invoice content in public channels;
- make destructive or financially sensitive workflows explicit;
- distinguish preliminary checks from legal or tax certification;
- document limitations instead of hiding them.

## What this public repository provides

- product context;
- public documentation;
- community contribution rules;
- issue templates and discussions;
- a non-binding roadmap;
- security reporting guidance;
- public brand and positioning materials.

It does not provide the private application source, production secrets, customer records or a self-hosted deployment package.

## Related links

- [Product website](https://fakturapilot.de/)
- [Technical product documentation](https://fakturapilot.de/docs)
- [Invoice checker](https://fakturapilot.de/e-rechnung-pruefen)
- [Public roadmap](../ROADMAP.md)
- [Community guide](community.md)
