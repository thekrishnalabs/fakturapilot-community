<div align="center">

<img src="assets/logo-primary.webp" alt="FakturaPilot" width="260">

# FakturaPilot

### E-Invoicing Workspace für Deutschland

Rechnungen vorbereiten, strukturierte Formate verstehen und Dokumente im Arbeitsbereich verwalten.

[**Produkt entdecken ↗**](https://fakturapilot.de/) · [Dokumentation](https://fakturapilot.de/docs) · [E-Rechnung prüfen](https://fakturapilot.de/e-rechnung-pruefen)

[Deutsch](#deutsch) · [English](#english) · [Hindi / Hinglish](docs/hi.md)

<img src="assets/hero-v2.webp" alt="FakturaPilot Workspace Design in Aubergine und Lilac" width="100%">

<sub>Designkonzept mit Beispieldaten · Die tatsächliche Oberfläche kann abweichen.</sub>

</div>

---

## Deutsch

FakturaPilot ist ein gehosteter E-Rechnungs-Arbeitsbereich von Krishna Labs für Selbstständige und kleine Unternehmen. Dieses Repository ist der öffentliche Einstieg in Produktwissen, technische Konzepte und Community-Austausch.

### Warum FakturaPilot?

Eine lesbare Rechnung und ein strukturiertes Rechnungsformat erfüllen unterschiedliche Aufgaben. FakturaPilot verbindet die Vorbereitung, Prüfung und Verwaltung in einem geführten Ablauf.

![Arbeitsbereich im Überblick](assets/workspace-map.svg)

| Bereich | Zweck |
| --- | --- |
| Rechnungsassistent | Kundendaten, Positionen, Termine und Vorschau vorbereiten |
| XRechnung | Strukturierte XML-Rechnungen in unterstützten Abläufen erstellen |
| ZUGFeRD / Factur-X | PDF und eingebettete Rechnungsdaten kombinieren |
| Prüfung | Unterstützte Dateien und Hinweise untersuchen |
| Smart Inbox | Nachrichten und unterstützte Anhänge bearbeiten |
| Archiv | Finalisierte Dokumente wiederfinden |
| DATEV und Bank | Unterstützte Exporte und Abstimmungen vorbereiten |

Funktionen hängen vom Tarif und der Produktversion ab. Aktuelle Verfügbarkeit finden Sie auf der Produktwebsite.

### Der Rechnungsablauf

![Animierter Rechnungsablauf](assets/workflow.webp)

1. **Entwurf** — Geschäftsdaten und Positionen erfassen.
2. **Prüfung** — Hinweise zu Feldern und Formaten prüfen.
3. **Export** — das verfügbare Format auswählen.
4. **Archiv** — finalisierte Dokumente bei verfügbarer Archivfunktion abrufen.

![Dokumentformate](assets/document-formats.svg)

XRechnung, ZUGFeRD und Factur-X haben versionsabhängige Anforderungen. PDF/A-Prüfung und XML-Geschäftsregeln sind getrennt zu berücksichtigen. Prüfen Sie die Vorgaben des Empfängers.

### Entwicklerstart

![Geplanter Integrationsablauf](assets/api-vision.webp)

- [Erste Schritte für Entwickler](docs/developer-start.md)
- [Integrations-Checkliste](docs/integration-checklist.md)
- [Vertrauen und häufige Fragen](docs/trust-faq.md)

### Für Entwickler in Deutschland

Die technischen Leitfäden erklären Dokumentformate, Datenflüsse und Vertrauensgrenzen. Nutzen Sie ausschließlich synthetische Beispiele in öffentlichen Diskussionen.

| Einstieg | Inhalt |
| --- | --- |
| [Entwicklerleitfaden](docs/developer-guide.md) | Konzeptionelle Architektur und Zugriffsschutz |
| [Formatleitfaden](docs/formats.md) | XML, Hybrid-PDF und Validierung |
| [MCP](docs/mcp.md) | Stateless-Werkzeuge für bereitgestellte Daten |
| [API-Ausblick](docs/api-roadmap.md) | Geplante Integration und offene Fragen |

### FakturaPilot API · In Planung

![Konzeptioneller API-Ablauf](assets/api-vision.webp)

Eine öffentliche API für die Integration in eigene Anwendungen ist vorgesehen. Mögliche Einsatzgebiete sind ERP-Anbindungen und interne Finanzprozesse. Endpunkte, Authentifizierung, Preise, Limits und Veröffentlichungstermin sind noch nicht bekanntgegeben.

[API-Ausblick lesen](docs/api-roadmap.md) · [Interesse diskutieren](https://github.com/thekrishnalabs/fakturapilot-community/discussions)

### Vertrauen und Community

- [Fehler melden](https://github.com/thekrishnalabs/fakturapilot-community/issues/new?template=bug_report.yml) mit anonymisierten Beispielen.
- [Verbesserung vorschlagen](https://github.com/thekrishnalabs/fakturapilot-community/issues/new?template=feature_request.yml).
- [Sicherheitsprobleme vertraulich melden](SECURITY.md).
- [Beiträge](CONTRIBUTING.md) · [Verhaltensregeln](CODE_OF_CONDUCT.md) · [Roadmap](ROADMAP.md)

---

## English

FakturaPilot brings invoice preparation, structured exports, document retrieval and supported accounting workflows into a focused hosted workspace.

![Invoice workflow](assets/workflow.webp)

Explore the [product overview](docs/project-overview.md), [workflows](docs/workflows.md), [format guide](docs/formats.md) and [developer guide](docs/developer-guide.md).

### Developer API

A public API is planned for integrating e-invoicing into business applications. The [API preview](docs/api-roadmap.md) explains the conceptual journey. Endpoints, authentication, pricing and release timing remain unpublished. The [MCP design](docs/mcp.md) has a separate scope.

### Trust and availability

Feature access depends on plan and release. Validation guidance does not guarantee recipient acceptance or replace professional tax advice. Never post real invoices, bank details, personal identifiers or credentials publicly.

---

## Repository scope

This public repository contains product documentation, visual assets and community feedback. Application source and operational configuration remain private. See the [brand guide](BRAND_GUIDE.md) for asset usage.

<div align="center">

**FakturaPilot · A Krishna Labs product**

[Website](https://fakturapilot.de/) · [Kontakt](https://fakturapilot.de/kontakt)

</div>
