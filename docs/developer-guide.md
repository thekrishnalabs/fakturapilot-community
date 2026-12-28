# FakturaPilot — Developer Guide

This guide gives developers the context needed to understand and contribute to the public FakturaPilot project without exposing private application code.

## Repository role

This repository is the public community and documentation layer for FakturaPilot.

It is suitable for:

- documentation improvements;
- public product discussions;
- reproducible issue reports using synthetic data;
- roadmap feedback;
- standards-related questions;
- safe examples that contain no personal or financial information.

It is not the private application repository and should not be treated as a source-code mirror.

## Conceptual architecture

At a high level, FakturaPilot consists of these product concerns:

| Concern | Responsibility |
| --- | --- |
| Web workspace | User-facing invoice and document workflows |
| Identity boundary | Secure account and business-workspace separation |
| Invoice domain | Customers, invoice data, statuses and lifecycle rules |
| Document pipeline | Rendering, structured export and file inspection |
| Validation layer | Format checks, business-rule guidance and readable errors |
| Storage layer | Controlled persistence of documents and attachments |
| Communication layer | Supported email and customer-facing delivery workflows |
| Billing layer | Plan, credit or payment lifecycle where applicable |
| Community layer | Public documentation, feedback and support routing |

The public documentation describes these concerns conceptually. Private implementation details, credentials, internal endpoints and customer data remain outside this repository.

## Important formats

### XRechnung

A structured XML invoice profile used in German e-invoicing workflows. Developers should treat profile versions, business rules and validator behaviour as versioned concerns.

### ZUGFeRD / Factur-X

A hybrid invoice approach that combines a human-readable PDF with embedded structured invoice data. Correct packaging and matching data are important; a visually correct PDF alone is not enough.

### PDF/A-3b

A document packaging profile commonly relevant to hybrid invoice workflows. PDF/A conformance and embedded-file relationships should be tested independently from XML business-rule validation.

### DATEV-oriented exports

Downstream accounting exports have their own field, encoding and mapping expectations. They should be verified against the relevant target workflow rather than assumed equivalent to e-invoice validation.

## Contribution workflow

1. Search existing issues and discussions.
2. Use synthetic or fully redacted examples.
3. Describe the observed behaviour, expected behaviour and business impact.
4. Link the relevant format or product documentation when known.
5. Keep the change focused on public documentation or community material.
6. Do not include credentials, customer files, personal data or private infrastructure details.
7. Submit a pull request with a clear summary and verification notes.

See [CONTRIBUTING.md](../CONTRIBUTING.md).

## Reporting a technical issue

Include:

- the product area;
- the format involved;
- the smallest synthetic example;
- expected result;
- actual result;
- browser or environment details when relevant;
- screenshots only after removing sensitive data;
- whether the issue is reproducible.

Do not include:

- real customer invoices;
- tax IDs or bank details;
- passwords, API keys, access tokens or session data;
- private URLs or internal infrastructure information.

## Validation language

Use precise language in public reports:

- “preliminary check failed” is not the same as “legally invalid”;
- “recipient rejected the invoice” is different from “XML is malformed”;
- “PDF opens correctly” is not proof of PDF/A conformance;
- “XML exists” is not proof that business rules pass;
- “export generated” is not proof that a downstream accounting import succeeds.

## Security

Never open a public issue for a suspected vulnerability. Follow [SECURITY.md](../SECURITY.md) and use the private reporting channel.

## Developer FAQ

### Can I self-host FakturaPilot from this repository?

No. This repository does not contain the application source or a self-hosting distribution.

### Can I use the brand or code commercially?

No rights are granted by this repository unless a separate written license says otherwise.

### Can I submit code?

Public pull requests should focus on documentation and community materials unless maintainers explicitly request another contribution.

### Where should product users ask questions?

Use [GitHub Discussions](https://github.com/thekrishnalabs/fakturapilot-community/discussions) for public product questions and [private support](https://fakturapilot.de/kontakt) for account, billing, privacy or customer-specific matters.
