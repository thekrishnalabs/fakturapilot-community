# E-invoice format guide

## Format map

| Format | Role | Check |
| --- | --- | --- |
| XRechnung | Structured German e-invoice specification | XML schema and applicable business rules |
| ZUGFeRD / Factur-X | Hybrid PDF with embedded structured invoice data | PDF packaging, embedded XML and profile rules |
| PDF/A-3b | Archival PDF profile supporting embedded files | Independent PDF/A validation |
| DATEV export | Accounting handoff format | Target import fields and mappings |

## Validation boundaries

A document can render correctly while its XML fails business rules. An XML file can pass a schema check while failing a profile rule. Verify the exact profile and validator version applicable to the recipient.

## Further reading

- [KoSIT](https://www.xoev.de/)
- [FeRD](https://www.ferd-net.de/)
- [FNFE-MPE](https://fnfe-mpe.org/)
- [Product documentation](https://fakturapilot.de/docs)

This guide provides technical context and does not constitute tax or legal advice.
