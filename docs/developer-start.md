# Entwicklerstart

[README](../README.md) · [API-Ausblick](api-roadmap.md) · [Formate](formats.md)

![Geplanter Integrationsablauf](../assets/api-vision.webp)

## Heute erkunden

1. Lesen Sie die [Produktübersicht](project-overview.md) und den [Architekturüberblick](developer-guide.md).
2. Prüfen Sie die [Formatübersicht](formats.md) für XRechnung und ZUGFeRD / Factur-X.
3. Testen Sie die [E-Rechnungsprüfung](https://fakturapilot.de/e-rechnung-pruefen) mit synthetischen Daten.
4. Lesen Sie den [MCP-Leitfaden](mcp.md) zum separaten, zustandslosen Werkzeugkonzept.

## Integration vorbereiten

Die öffentliche API ist geplant. Es gibt hier noch keinen veröffentlichten API-Vertrag. Die folgende Darstellung ist ein fachliches Beispiel für die Datenanalyse im eigenen System.

| Fachliches Feld | Synthetischer Wert | Bedeutung |
| --- | --- | --- |
| Rechnungsnummer | DEMO-001 | Referenz im eigenen System |
| Währung | EUR | Währung der Beträge |
| Leistung | Webdesign | Beschreibung der Position |
| Menge | 2 | Anzahl der Einheiten |
| Nettopreis | 100,00 EUR | Preis je Einheit vor Steuer |

Die Feldnamen sind fachliche Beispiele und keine zugesicherten API-Parameter. Steuerbehandlung und Pflichtfelder hängen vom konkreten Fall ab.

## Bei Veröffentlichung prüfen

- Offizielle Endpunkte und Versionierung
- Authentifizierung und Berechtigungen
- Datenschema und unterstützte Profile
- Fehlerantworten und Wiederholungsregeln
- Limits, Preise und Datenschutzbedingungen

## Kontakt

Fragen zur Dokumentation können in den [Diskussionen](https://github.com/thekrishnalabs/fakturapilot-community/discussions) gestellt werden. Sicherheitsmeldungen bitte gemäß [SECURITY.md](../SECURITY.md) vertraulich senden.
