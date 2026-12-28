# Developer tools and MCP

FakturaPilot has a proposed public, stateless Model Context Protocol interface for invoice-related tasks using caller-supplied data.

## Tool catalog

| Tool | Purpose |
| --- | --- |
| `create_invoice_draft` | Prepare an ephemeral structured draft |
| `validate_invoice` | Run preliminary field and business-rule checks |
| `read_einvoice` | Read supported UBL/CII XML header fields |
| `calculate_invoice` | Calculate line totals and VAT using decimal arithmetic |

## Scope

Public tools are designed for supplied data. They do not access saved customer records, finalize paid exports, send email or change subscriptions. XML parsing has input limits and rejects unsafe declarations.

## Availability

The package and local protocol tests exist in the private product project. Hosted endpoint activation and client directory approval require separate verification. No public connection URL is promised here.

## Safe examples

Use fictional parties and amounts. Avoid submitting real invoices, credentials, bank details or personal identifiers to external assistants.

[Developer guide](developer-guide.md) · [Product overview](project-overview.md)
