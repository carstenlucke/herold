# Herold — Spezifikation

Spezifikation von Herold, gegliedert nach dem Bausteinmodell von **Johannes Siedersleben**. Jeder Baustein erfasst eine klar abgegrenzte Sicht auf das System und steht in einer eigenen Datei. Dieses Dokument ist der Orchestrator: Es führt in das Modell ein, verzeichnet alle Bausteine und hält fest, welche Bausteine nicht anwendbar sind.

Die Referenzbeschreibung des Bausteinmodells steht in [`SIEDERSLEBEN.md`](SIEDERSLEBEN.md). Quelle: SIEDERSLEBEN, J. (Hrsg.) 2003. *Softwaretechnik — Praxiswissen für Softwareingenieure.* München: Carl Hanser Verlag.

---

## E1 — Leseanleitung

### Zielgruppe

- Der Anwender (einziger Benutzer) — um zu verstehen, was Herold tut und warum.
- Künftige Maintainer (Menschen oder KI-Agenten) — um sich anhand einer stabilen begrifflichen Landkarte in der Codebasis zurechtzufinden.
- Reviewer — um Umfang, Randbedingungen und Entscheidungen unabhängig vom Quellcode zu beurteilen.

### Lesereihenfolge

1. Mit **P1** beginnen — Ziele, Umfang, Randbedingungen, Erfolgskriterien.
2. Mit **P2** fortfahren — das strukturelle Gerüst, das alles Weitere einrahmt.
3. **F1–F3** für die funktionale Sicht lesen (Prozesse, Anwendungsfälle, Funktionen).
4. **D1–D2** beim Lesen jedes anderen Bausteins als Datenreferenz nutzen.
5. **B1** für Einzelheiten der Benutzeroberfläche, **S1/S3** für Integration und Rollout, **N1/N2** für übergreifende Qualitäten heranziehen.
6. **E2** ist ein Glossar — Begriffe bei Bedarf nachschlagen.

### Konventionen

- Bausteine werden durch Siederslebens Kürzel aus Buchstabe und Ziffer bezeichnet (`P1`, `F2`, …).
- Eine Datei je Baustein, benannt nach dem Muster `<code>-<topic>.md`.
- Die Spezifikation beschreibt, **was** das System ist und **warum**, nicht Implementierungsdetails. Entscheidungen auf Architektur- und Codeebene stehen in [`docs/arch/`](../arch/) (ADRs und das eigene Architekturdokument).
- Sprache: Deutsch; die Bausteine tragen die deutschen Bausteinnamen nach Siedersleben. Code, Code-Kommentare und UI-Texte bleiben Englisch.

### Statuslegende für den folgenden Index

| Symbol | Bedeutung |
|--------|---------|
| ✅ | Baustein liegt in diesem Verzeichnis vor. |
| 🛠 | Baustein ist geplant, aber noch nicht geschrieben. |
| ⛔ | Baustein ist für Herold nicht anwendbar (Begründung unten). |

---

## Bausteinindex

### 1. Projektgrundlagen

| Baustein | Titel | Status | Datei |
|-------|-------|--------|------|
| P1 | Ziele und Rahmenbedingungen | ✅ | [`P1-ziele-rahmenbedingungen.md`](P1-ziele-rahmenbedingungen.md) (Anhang: [`P1-randbedingungen.md`](P1-randbedingungen.md)) |
| P2 | Architekturüberblick | ✅ | [`P2-architekturueberblick.md`](P2-architekturueberblick.md) |

### 2. Abläufe und Funktionen

| Baustein | Titel | Status | Datei |
|-------|-------|--------|------|
| F1 | Geschäftsprozesse | ✅ | [`F1-geschaeftsprozesse.md`](F1-geschaeftsprozesse.md) |
| F2 | Anwendungsfälle | ✅ | [`F2-anwendungsfaelle.md`](F2-anwendungsfaelle.md) |
| F3 | Anwendungsfunktionen | ✅ | [`F3-anwendungsfunktionen.md`](F3-anwendungsfunktionen.md) |

### 3. Daten

| Baustein | Titel | Status | Datei |
|-------|-------|--------|------|
| D1 | Datenmodell | ✅ | [`D1-datenmodell.md`](D1-datenmodell.md) |
| D2 | Datentypenverzeichnis | ✅ | [`D2-datentypen.md`](D2-datentypen.md) |

### 4. Benutzerschnittstelle

| Baustein | Titel | Status | Datei |
|-------|-------|--------|------|
| B1 | Dialogspezifikation | ✅ | [`B1-dialogspezifikation.md`](B1-dialogspezifikation.md) |
| B2 | Batch | ⛔ | — |
| B3 | Druckausgaben | ⛔ | — |

### 5. Schnittstellen zu Alt- und Nachbarsystemen

| Baustein | Titel | Status | Datei |
|-------|-------|--------|------|
| S1 | Nachbarsystem-Schnittstellen | ✅ | [`S1-nachbarsysteme.md`](S1-nachbarsysteme.md) |
| S2 | Datenmigration | ⛔ | — |
| S3 | Inbetriebnahme / Rollout | ✅ | [`S3-inbetriebnahme.md`](S3-inbetriebnahme.md) |

### 6. Übergreifende Aspekte

| Baustein | Titel | Status | Datei |
|-------|-------|--------|------|
| N1 | Nichtfunktionale Anforderungen | ✅ | [`N1-nichtfunktional.md`](N1-nichtfunktional.md) |
| N2 | Querschnittskonzepte | ✅ | [`N2-querschnittskonzepte.md`](N2-querschnittskonzepte.md) |

### 7. Ergänzende Bausteine

| Baustein | Titel | Status | Datei |
|-------|-------|--------|------|
| E1 | Leseanleitung | ✅ | dieses Dokument (Abschnitt oben) |
| E2 | Glossar | ✅ | [`E2-glossar.md`](E2-glossar.md) |

---

## Nicht anwendbare Bausteine

Die folgenden Bausteine des Siedersleben-Modells werden für Herold bewusst nicht erstellt. Die Begründung ist hier festgehalten, damit ihr Fehlen als beabsichtigt und dokumentiert erkennbar ist.

### B2 — Batch

Herold hat keine Batch-Verarbeitung. Jeder Schritt der Verarbeitungspipeline wird abgeschlossen, während der Anwender wartet ([NFR-12a-01](N1-nichtfunktional.md)). Die Produktionsumgebung erlaubt keine zeitgesteuerten Jobs, und Herold kennt keine verzögerte oder zeitgesteuerte Verarbeitung ([CON-3b-01](P1-randbedingungen.md#con-3b-01-shared-hosting-produktion)).

### B3 — Druckausgaben

Herold erzeugt keine Reports, PDFs oder sonstigen Druckerzeugnisse. Die einzige Ausgabe ist ein GitHub-Issue, das S1 abdeckt.

### S2 — Datenmigration

Herold ist eine Neuentwicklung (Greenfield) ohne Vorgängersystem und ohne zu migrierende Altdaten. Das erste Deployment beginnt mit einer leeren Datenbank.
