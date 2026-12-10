# NextReport

**NextLife-Modul.**

**Sprache wählen:** [English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

![NextReport: Erstellt datenschutzgerechte Berichte](assets/module-cover.webp)

## Rolle in NextLife

Berichtet über freigegebene Erkenntnisse, ohne vertrauliche Details offenzulegen.

### Umfang und Schutzmaßnahmen

Nur autorisierte Quellen verwenden und Zeitraum und Grenzen angeben. Nur freigegebene Informationen in einer für die Zielgruppe geeigneten Detailtiefe veröffentlichen.

## Zugehörige Module

- [NextAgora](https://github.com/human-centered-computing/nextagora/blob/main/README.de.md) · Offener Raum, um Ideen vor der Planung zu diskutieren, zu prüfen und zu verbessern.
- [NextAudit](https://github.com/human-centered-computing/nextaudit/blob/main/README.de.md) · Prüft Nachweise und die jeweils konkrete Fassung unabhängig. Es trifft keine Freigabeentscheidungen.
- [NextResult](https://github.com/human-centered-computing/nextresult/blob/main/README.de.md) · Bewertet anhand von Rückmeldungen und weiteren Nachweisen, welchen Nutzen und welche Schäden Menschen erfahren.

## Vorhandene Dokumentation

> Dieses private Repository wurde anhand der Framework-Spezifikation eingerichtet. Implementierung, Veröffentlichung und Betriebsreife erfordern eine gesonderte Prüfung. Originalmaterial und Historie bleiben im Framework erhalten.
>
> [Quellspezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextReport/README.de.md) · [Planung und Analyse](https://github.com/human-centered-computing/nextroadmap/tree/main/NextReport)

> **Lokalisierungsstandard:** Englisch ist die maßgebliche Standard- und Ausweichsprache; Deutsch, Türkisch und Arabisch sind obligatorische auswählbare Übersetzungen. Bestehende zusätzliche Sprachen können beibehalten werden. Siehe [HCC-Richtlinie](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design).

## Modulbeziehungen

![NextReport: Erstellt datenschutzgerechte Berichte. Freigegebene Zusammenfassungen.](assets/module-relationships.de.svg)

## Repository und Modulabhängigkeiten

- **Eigenständiges Produkt-Repository:** [NextReport](https://github.com/human-centered-computing/nextreport)
- [Framework-Repository-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.de.md)

**Verbundene Module und Repositories (Entwurfsreferenzen, kein Nachweis laufender Integrationen):**

- [NextView](https://github.com/human-centered-computing/nextview) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextView/README.de.md)
- [NextData](https://github.com/human-centered-computing/nextdata) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextData/README.de.md)
- [NextResult](https://github.com/human-centered-computing/nextresult) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextResult/README.de.md)
- [NextAudit](https://github.com/human-centered-computing/nextaudit) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextAudit/README.de.md)

## Zweck

NextReport ist der NextLife-Anwendungsarbeitsbereich für Betriebsberichte, Analyseergebnisse und exportierbare Zusammenfassungen.

## Entwurfs- und Abnahmekriterien (vorgeschlagen)

Definieren Sie Berichtsherkunft, Zeiträume, Berechtigungen und Unsicherheiten. Betriebskennzahlen allein belegen keinen menschlichen Nutzen; verknüpfen Sie die Wirkungsevaluation mit NextResult.

## Architektur

Anwendungsspezifische Konfiguration, Schnittstellen und Integrationen gehören hierher. Gemeinsame Open-Source-Core-Komponenten bleiben unabhängig versioniert und werden über den zentralen [Core-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md) referenziert, statt in dieses Modul kopiert zu werden.

## Bestehende Arbeiten

Das persönliche NextLife-Repository enthält einen [bestehenden NextReport-Anwendungsarbeitsbereich](https://github.com/muratdelen/NextLife/tree/main/apps/NextReport). Er dient als Referenz für spätere Bewertung und Migration; **sein Quellcode und seine Konfiguration wurden noch nicht hierher kopiert**. Prüfen Sie Abhängigkeiten, Lizenzen, Datenschutz und Geheimnisse vor jeder Migration.

**Status:** Nur Dokumentationsgerüst; dieses Repository enthält noch keine migrierte Anwendungsimplementierung.
