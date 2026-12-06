# Herold — Dokumentation

Dieses Verzeichnis enthält die Projektdokumentation von **Herold**, einem sprachbasierten Aufgaben-Dispatcher für lokale KI-Agenten (Laravel 13 + Inertia.js + Vue 3). Die Dokumentation ist in zwei Schichten aufgeteilt:

| Verzeichnis | Schicht | Struktur | Zweck |
|-----------|-------|-----------|---------|
| [`spec/`](spec/) | Spezifikation — *was* und *warum* | [Siedersleben-Bausteine](spec/SIEDERSLEBEN.md) | Implementierungsfreie Beschreibung von Zielen, Prozessen, Daten, Oberfläche, Nachbarsystemen und querschnittlichen Anforderungen. |
| [`arch/`](arch/) | Architektur — *wie* | [arc42](https://arc42.org/) + ADRs | Lösungsstrategie, Komponenten, Laufzeitsicht, Verteilung und Architekturentscheidungen. |

Die Trennung ist beabsichtigt und verbindlich: Details auf Code-Ebene (Dateipfade, Klassennamen, Bibliotheks-APIs, Codecs, SQL) gehören **nicht** nach `spec/`. Sie stehen in `arch/` (ADRs) oder im Code selbst. Die Begründung und das Bausteinverzeichnis finden sich in [`spec/README.md`](spec/README.md), die fortlaufende Liste der Entscheidungen in [`arch/A09-architekturentscheidungen.md`](arch/A09-architekturentscheidungen.md).

Diagramme werden als PlantUML-Quellen neben den Dokumenten versioniert (`*/diagrams/`), die gerenderten PNGs liegen in den benachbarten Verzeichnissen `*/diagrams-png/`. Neu erzeugt werden sie mit [`scripts/generate-diagrams.sh`](../scripts/generate-diagrams.sh).

---

## Verwendung als durchgängiges Beispiel für WK_1106

Diese Dokumentation dient zugleich als **fortlaufendes Praxisbeispiel** für die Lehrveranstaltung **WK_1106 — Wirtschaftsinformatik-Projekt I (Softwaretechnik)** an der THM (B.Sc. Wirtschaftsinformatik, Prof. Dr. Carsten Lucke). Kurs-Repository: <https://github.com/carstenlucke/thm_wkb_wk-1106>.

Sie veranschaulicht den Dokumentationsstil, die Granularität und die Rückverfolgbarkeit, die von den studentischen Projektteams erwartet werden:

- **Spezifikation nach Siedersleben** — siehe [`spec/`](spec/) und das Bausteinverzeichnis in [`spec/README.md`](spec/README.md). Nicht zutreffende Bausteine (z. B. *B2 Batch*, *S2 Datenmigration*) sind ausdrücklich als solche gekennzeichnet und kurz begründet, statt stillschweigend zu fehlen.
- **Architektur nach arc42 + ADRs** — siehe [`arch/`](arch/), mit den Entscheidungen in [`arch/A09-architekturentscheidungen.md`](arch/A09-architekturentscheidungen.md). Jedes ADR hält Kontext, Alternativen, Entscheidung, Begründung und Konsequenzen fest.
- **Rückverfolgbarkeit Spezifikation ↔ Architektur ↔ Code** — die Anwendungsfälle aus `spec/F2-anwendungsfaelle.md` werden in der Architektur als **Interaktionen über Komponenten hinweg** realisiert (Laufzeit-/Sequenzsicht), nicht als 1:1-Abbildung auf eine einzelne Komponente. Die **logischen Komponenten** der Architektur sind ihrerseits im Quellcode und in der Verzeichnisstruktur wiederzuerkennen. Kennungen (Anwendungsfall-IDs, Datentypnamen aus `spec/D2-datentypen.md`) werden über alle drei Schichten hinweg konsistent gehalten.
- **Diagramme als versionierte Quellen**, nicht als undurchsichtige Bilder.

### Hinweis

Herold ist ein **laufendes Projekt** und nicht abgeschlossen. Die Dokumente entwickeln sich weiter und sind nicht in jedem Detail eine fehlerfreie Vorlage. Sie zeigen den **Stil, den Detaillierungsgrad und die Verknüpfung von Spezifikation, Architektur, ADRs und Code**, die die Lehrveranstaltung erwartet — als Anregung gedacht, nicht als Kopiervorlage.

Die formalen Anforderungen der Lehrveranstaltung (Meilensteine, Abgaben, Bewertung) finden sich im [Kurs-Repository WK_1106](https://github.com/carstenlucke/thm_wkb_wk-1106) und in den Kursmaterialien in Moodle.
