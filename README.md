<div align="center">

<img src="assets/logo-primary.webp" alt="FakturaPilot" width="280">

<img src="assets/banner.svg" alt="FakturaPilot — e-invoicing, simplified" width="100%">

# FakturaPilot

### A focused e-invoicing workspace for freelancers and small businesses in Germany.

[![Product](https://img.shields.io/badge/Product-FakturaPilot-0f766e?style=flat-square)](https://fakturapilot.de/)
[![XRechnung](https://img.shields.io/badge/XRechnung-supported-2563eb?style=flat-square)](https://fakturapilot.de/docs)
[![ZUGFeRD%20%2F%20Factur--X](https://img.shields.io/badge/ZUGFeRD%20%2F%20Factur--X-supported-0f766e?style=flat-square)](https://fakturapilot.de/docs)
[![Community](https://img.shields.io/badge/Public%20community-hub-475569?style=flat-square)](https://github.com/thekrishnalabs/fakturapilot-community)
[![Languages](https://img.shields.io/badge/README-EN%20%7C%20HI%20%7C%20DE-475569?style=flat-square)](#language-navigation)

[Website](https://fakturapilot.de/) · [Product docs](https://fakturapilot.de/docs) · [Invoice checker](https://fakturapilot.de/e-rechnung-pruefen) · [Community discussions](https://github.com/thekrishnalabs/fakturapilot-community/discussions)

</div>

<p align="center">
  <img src="assets/core-workspace.png" alt="FakturaPilot Core Workspace product concept" width="100%">
</p>

<p align="center"><sub>Core Workspace concept — example data for product communication and developer context.</sub></p>

---

## Language navigation

- [English](#english)
- [हिन्दी / Hinglish](#hindi--hinglish)
- [Deutsch](#deutsch)

---

# English

## What is FakturaPilot?

FakturaPilot is a focused SaaS workspace for creating, checking and managing electronic invoices. It helps freelancers and small businesses move from document-based invoicing to structured e-invoicing workflows without adopting a full accounting suite.

The product is designed around a simple idea:

> Make structured invoicing understandable and practical for small businesses.

FakturaPilot is a Krishna Labs product. This repository is its public community and documentation hub.

## Why was it built?

Traditional invoicing tools often force small businesses to choose between:

- simple PDF tools that do not produce structured e-invoices;
- complex accounting platforms built for larger finance teams; or
- fragmented workflows across documents, validators, email and archives.

FakturaPilot was created to close that gap with a focused workflow for people who need to issue, inspect and organize electronic invoices with less operational friction.

## What problem does it solve?

| Problem | FakturaPilot's direction |
| --- | --- |
| Invoices are created only as visual PDFs | Support structured and hybrid e-invoice formats |
| Validation errors are difficult to understand | Surface practical checks and clearer guidance |
| Small-business workflows are mixed with enterprise accounting | Keep the product focused on invoicing |
| Documents, exports and communication are scattered | Bring core invoice work into one workspace |
| German e-invoicing terminology is intimidating | Explain workflows in accessible language |
| Users need multilingual access | Provide German, English and French product experiences |

## Explore the workspace

[Product showcase](docs/showcase.md) · [User workflows](docs/workflows.md) · [Format guide](docs/formats.md) · [Developer MCP guide](docs/mcp.md)

## Product capabilities

- **Invoice workflows** — create and manage invoice documents in a focused workspace.
- **XRechnung** — work with structured XML invoice workflows for German e-invoicing.
- **ZUGFeRD / Factur-X** — support hybrid invoices that combine a readable PDF with embedded structured data.
- **Invoice checker** — inspect supported XML and hybrid invoice files in the browser.
- **Validation guidance** — make common format and field issues easier to identify.
- **Small-business workflows** — support scenarios relevant to German freelancers and small businesses, including Kleinunternehmer workflows where available.
- **Archive and export** — keep access to finalized documents and supported exports.
- **Multilingual experience** — German, English and French product communication.

Availability varies by product version and plan. Always check the [official website](https://fakturapilot.de/) for current functionality.

## Who is it for?

### Primary users

- freelancers and solo professionals;
- small businesses operating in Germany;
- service providers who send recurring invoices;
- teams that need a lightweight e-invoicing workflow;
- developers and technical users evaluating e-invoice workflows.

### Who it is not for

- companies looking for a complete ERP or accounting replacement;
- users seeking a self-hosted open-source billing system;
- anyone treating preliminary checks as a legal or tax certification.

## High-level product model

FakturaPilot is a hosted SaaS product. At a conceptual level, the workflow connects:

1. a browser-based workspace;
2. secure account and tenant boundaries;
3. invoice creation and document management;
4. structured and hybrid export workflows;
5. validation and inspection guidance;
6. controlled storage, email and billing integrations.

The production implementation is intentionally kept private. This public repository documents the product, standards, feedback process and public-facing direction without exposing application source code, credentials or customer data.

Read the detailed [product overview](docs/project-overview.md) and [developer guide](docs/developer-guide.md).

## Standards and formats

The repository discusses common German and European e-invoicing concepts, including:

- XRechnung;
- ZUGFeRD;
- Factur-X;
- structured XML invoices;
- hybrid PDF invoices;
- PDF/A-3b document packaging;
- DATEV-oriented export workflows where applicable.

Standards and validator rules evolve. Product documentation and official standards should be checked before making compliance decisions. FakturaPilot guidance is not legal, tax or accounting advice.

## This repository is for

- product understanding and public positioning;
- user feedback and reproducible issue reports;
- documentation improvements;
- developer-oriented product context;
- public roadmap discussion;
- responsible security reporting.

This is **not** the application source repository and **not** a self-hosted distribution. No software license is granted by this repository.

## Start here

| Goal | Link |
| --- | --- |
| Understand the product | [Product overview](docs/project-overview.md) |
| Understand the conceptual architecture | [Developer guide](docs/developer-guide.md) |
| View the product showcase | [Core Workspace showcase](docs/showcase.md) |
| Use the official visual language | [Brand guide](BRAND_GUIDE.md) |
| Use the product | [FakturaPilot website](https://fakturapilot.de/) |
| Read technical references | [Product documentation](https://fakturapilot.de/docs) |
| Check an invoice | [Invoice checker](https://fakturapilot.de/e-rechnung-pruefen) |
| Suggest an improvement | [Feature request](https://github.com/thekrishnalabs/fakturapilot-community/issues/new?template=feature_request.yml) |
| Report a reproducible bug | [Bug report](https://github.com/thekrishnalabs/fakturapilot-community/issues/new?template=bug_report.yml) |
| Ask a product question | [Discussions](https://github.com/thekrishnalabs/fakturapilot-community/discussions) |
| Report a vulnerability | [Security policy](SECURITY.md) |

## Public contribution rules

- Use synthetic or fully redacted examples only.
- Never upload real invoices, customer data, tax IDs, bank details, tokens or credentials.
- Describe the user problem and expected outcome, not only a preferred implementation.
- Keep pull requests limited to public documentation and community materials unless maintainers request otherwise.
- Use private support for account, billing and privacy matters.

See [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and [docs/community.md](docs/community.md).

---

# Hindi / Hinglish

## FakturaPilot kya hai?

FakturaPilot Germany ke freelancers aur small businesses ke liye focused e-invoicing SaaS workspace hai. Iska purpose invoice banana, check karna, manage karna aur structured e-invoice formats ko samajhna easy banana hai—bina kisi heavy accounting suite ke.

Simple words mein:

> Chhote business ko professional, structured aur understandable invoicing workflow dena.

Ye Krishna Labs ka product hai. Ye repository public community aur documentation hub hai; actual production application source yahan available nahi hai.

## Ye kyun banaya gaya?

Bahut se small businesses ko teen problems hoti hain:

- simple PDF tools structured e-invoice nahi banate;
- enterprise accounting software unnecessary complex hota hai;
- invoice, validation, email aur archive alag-alag tools mein bikhre rehte hain.

FakturaPilot in problems ke beech ek focused workflow provide karta hai—jisme electronic invoices ko create, inspect aur organize karna practical ho.

## Kis ke liye hai?

- German freelancers;
- solo professionals;
- small businesses;
- service providers;
- e-invoicing samajhne wale developers;
- lightweight invoice workflow chahne wali teams.

Ye full ERP, complete accounting replacement ya open-source self-hosted billing software nahi hai.

## Main capabilities

- XRechnung workflows;
- ZUGFeRD / Factur-X hybrid invoices;
- XML aur supported hybrid PDF inspection;
- validation guidance;
- invoice archive aur exports;
- German, English aur French product experience;
- small-business workflows, jahan product version mein available ho.

Current features ke liye [official website](https://fakturapilot.de/) check karein.

## Developers ke liye

Public repo ka goal source code expose karna nahi, balki product ka context clearly explain karna hai:

- product kis problem ko solve karta hai;
- e-invoicing workflow high level par kaise organized hai;
- community kaise contribute kar sakti hai;
- safe bug reports kaise submit karne hain;
- public roadmap aur documentation kahan milengi.

Details: [Product overview](docs/project-overview.md) aur [Developer guide](docs/developer-guide.md).

## Important safety note

Public issues mein real invoices, customer details, tax number, bank details, passwords, API keys ya tokens kabhi upload na karein. Security issue ke liye [SECURITY.md](SECURITY.md) follow karein.

Preliminary validation legal, tax ya recipient acceptance guarantee nahi hoti.

---

# Deutsch

## Was ist FakturaPilot?

FakturaPilot ist ein fokussierter SaaS-Arbeitsbereich für elektronische Rechnungen. Die Lösung richtet sich an Selbstständige und kleine Unternehmen in Deutschland, die strukturierte Rechnungen erstellen, prüfen und verwalten möchten, ohne eine vollständige Buchhaltungs- oder ERP-Suite einzuführen.

FakturaPilot ist ein Produkt von Krishna Labs. Dieses Repository ist das öffentliche Community- und Dokumentationszentrum.

## Warum wurde es entwickelt?

Viele kleine Unternehmen arbeiten entweder mit einfachen PDF-Werkzeugen ohne strukturierte E-Rechnung oder mit umfangreichen Systemen, die für ihren Bedarf zu komplex sind. FakturaPilot soll die Lücke dazwischen schließen: ein verständlicher, fokussierter und praxisnaher E-Rechnungs-Workflow.

## Zentrale Bereiche

- XRechnung;
- ZUGFeRD / Factur-X;
- Prüfung unterstützter XML- und hybrider PDF-Dateien;
- verständlichere Hinweise zu Validierungsproblemen;
- Archivierung und unterstützte Exporte;
- Workflows für Selbstständige und kleine Unternehmen;
- deutsche, englische und französische Produktkommunikation.

Der aktuelle Funktionsumfang kann sich je nach Produktversion und Tarif unterscheiden. Maßgeblich ist die [offizielle Website](https://fakturapilot.de/).

## Für Entwickler und die Community

Dieses öffentliche Repository dokumentiert das Produkt, die technischen Konzepte, die Roadmap und den Feedback-Prozess. Es enthält weder den privaten Anwendungscode noch eine Self-Hosting-Distribution.

- [Produktübersicht](docs/project-overview.md)
- [Entwicklerleitfaden](docs/developer-guide.md)
- [Community-Leitfaden](docs/community.md)
- [Beiträge leisten](CONTRIBUTING.md)
- [Sicherheitsrichtlinie](SECURITY.md)

Bitte veröffentlichen Sie niemals echte Rechnungen, personenbezogene Daten, Steuerdaten, Bankdaten oder Zugangsdaten in öffentlichen Beiträgen.

---

<div align="center">

**FakturaPilot · A Krishna Labs product**

[Visit FakturaPilot](https://fakturapilot.de/) · [Contact](https://fakturapilot.de/kontakt) · [Join discussions](https://github.com/thekrishnalabs/fakturapilot-community/discussions)

</div>
