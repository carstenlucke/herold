# S1 — Nachbarsystem-Schnittstellen

S1 beschreibt die Schnittstellenverträge zwischen Herold und den Nachbarsystemen, die in [P2.2](P2-architekturueberblick.md#p22-nachbarsysteme) aufgezählt sind. Für jeden NB-XX-Eintrag, mit dem Herold aktiv kommuniziert, beschreibt dieser Baustein die **Operationen**, die Herold gegenüber dem System ausführt, die in jeder Richtung übertragenen **Nutzdaten** und die **Fehlersemantik**, die der aufrufende Anwendungsfall beachten muss.

S1 beschränkt sich bewusst auf die **Grenze** zwischen Herold und dem jeweiligen Nachbarn. Er beschreibt weder die umgebende Pipeline (das ist F2) noch die Entitäten, die in Herolds eigenen Datenbestand geschrieben werden (das ist D1), noch den Algorithmus, der zu versendende Inhalte aufbereitet (das ist [F3.AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung)).

Der folgende Systemkontext (übernommen aus [P2.1](P2-architekturueberblick.md#p21-systemkontext)) zeigt auf einen Blick, wo die in diesem Baustein beschriebenen Nachbarn liegen:

![Systemkontext — Herold](diagrams-png/p2-system-context.png)

Das C4-Kontextdiagramm ist eine Stufe gröber als der Bestand in S1. Die Zuordnung zu den S1-Abschnitten lautet:

- *Anwender* + die eingehende HTTPS-Kante → [S1.2](#s12-nb-01--browser-des-anwenders) *Browser des Anwenders* (die Person ist der Akteur; der Browser ist der Kanal, gegen den S1 den Vertrag festlegt).
- *OpenAI API* → in S1 aufgeteilt in [S1.3](#s13-nb-02--openai-whisper-api) *Whisper API* und [S1.4](#s14-nb-03--openai-chat-completion-api) *Chat Completion API*; die Kantenbeschriftung „Audio → Transkript; Prompt → Titel + Body“ deutet diese Aufteilung bereits an.
- *GitHub Issues* → [S1.5](#s15-nb-04--github-issues-api).
- *Lokale KI-Agenten* → [S1.6](#s16-nb-05--lokale-ki-agenten).

---

## S1.1 Konventionen

Die folgenden Konventionen gelten für jede unten aufgeführte Operation.

- **Synchron und blockierend.** Jeder Aufruf gegenüber einem Nachbarn erfolgt, während der Anwender auf den Abschluss der auslösenden Aktion wartet. Die Pipeline blockiert gemäß [NFR-12a-01](N1-nichtfunktional.md) *Synchrone Verarbeitung* bis zur Antwort. Es gibt weder Queues noch Hintergrundprozesse noch zeitgesteuerte Wiederholungen.
- **Fehlerweitergabe.** Fehler des Anbieters (Zeitüberschreitungen, 5xx, 4xx, Netzwerkfehler) werden an den umgebenden Anwendungsfall weitergereicht und dem Anwender gemäß [NFR-12d-01](N1-nichtfunktional.md) *Synchrone Fehlerbehandlung* und der übergreifenden Strategie in [N2.5](N2-querschnittskonzepte.md#n25-fehlerbehandlung) angezeigt. Der Status der Sprachnotiz wird bei einem Fehler nicht weitergeschaltet (siehe [D2.5](D2-datentypen.md#d25-notestatusdt) *NoteStatusDT*); `VoiceNote.errorMessage` wird befüllt.
- **Authentifizierung.** Jeder ausgehende Aufruf trägt Zugangsdaten aus der Host-Konfiguration, die Out-of-Band bereitgestellt werden (siehe [D2.6](D2-datentypen.md#d26-opaquesecret) *OpaqueSecret*). Zugangsdaten erscheinen gemäß [N2.8](N2-querschnittskonzepte.md#n28-umgang-mit-geheimnissen) nie in Nutzdaten, Log-Zeilen oder Meldungen an den Anwender.
- **Details auf Nutzdatenebene** (konkrete Endpunkt-URLs, Feldnamen von Anfrage und Antwort, Codec- und Formatdetails) sind Implementierungsthemen und gehören nach `docs/arch/` und in den Code, nicht hierher. S1 legt die Operationen und ihre Semantik fest; die Architekturebene bindet sie an konkrete Endpunkte.

---

## S1.2 NB-01 — Browser des Anwenders

Der Browser des Anwenders ist der einzige Kanal zum Menschen. Die Schnittstelle ist die in [B1](B1-dialogspezifikation.md) spezifizierte Dialogoberfläche; Audio wird im Browser aufgenommen und als Teil des Absendens in [UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen) hochgeladen. Über das in B1 Festgelegte hinaus ist hier kein weiterer Vertrag auf Protokollebene zu spezifizieren.

---

## S1.3 NB-02 — OpenAI Whisper API

Sprache-zu-Text für das Audiodokument, das zu einer `VoiceNote` ([D1.1](D1-datenmodell.md#voicenote)) gehört.

| Aspekt | Inhalt |
|--------|---------|
| **Operation** | `transcribe(audio, model, languageHint?) → transcript` |
| **Richtung** | Bidirektional (Anfrage: Audiodaten; Antwort: Transkripttext). |
| **Eingaben** | Das über `VoiceNote.audioPath` referenzierte Audiodokument; die Kennung des Transkriptionsmodells aus der Host-Konfiguration (gemäß [NFR-14c-01](N1-nichtfunktional.md) *Austauschbarkeit des KI-Anbieters*); ein optionaler Sprachhinweis. Format- und Größenbeschränkungen an der Upload-Grenze regelt [NFR-15a-03](N1-nichtfunktional.md) *Validierung des Audio-Uploads*. |
| **Ausgaben** | Ein Transkript als reiner Text, das der aufrufende Anwendungsfall in `VoiceNote.transcript` schreibt. |
| **Ausgelöst durch** | [UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten) Schritt 3. |
| **Semantik** | Das Transkript wird wortgetreu übernommen; an der Grenze findet keine redaktionelle Umformung statt. Der Aufrufer hinterlässt beim Anbieter über die Anfrage hinaus kein Audio. |
| **Fehlerbehandlung** | Jeder Fehler des Anbieters wird gemäß [NFR-12d-01](N1-nichtfunktional.md) an UC-06 weitergereicht. Die Notiz bleibt `recorded`; der Anwender kann es erneut versuchen. |

---

## S1.4 NB-03 — OpenAI Chat Completion API

Generierung von Titel und Markdown-Body aus einem Transkript, parametrisiert durch den Nachrichtentyp.

| Aspekt | Inhalt |
|--------|---------|
| **Operation** | `generate(transcript, model, prompt, extraFieldSchema?) → { title, body, extras? }` |
| **Richtung** | Bidirektional (Anfrage: Prompt + Transkript; Antwort: strukturierter Inhalt). |
| **Eingaben** | Das von [S1.3](#s13-nb-02--openai-whisper-api) erzeugte Transkript; die Kennung des Chat-Completion-Modells aus der Host-Konfiguration (gemäß [NFR-14c-01](N1-nichtfunktional.md) *Austauschbarkeit des KI-Anbieters*); der Prompt und das optionale Zusatzfeld-Schema, die an den `MessageTypeDT` der Notiz gebunden sind ([D2.4](D2-datentypen.md#d24-messagetypedt)). |
| **Ausgaben** | Titel, Markdown-Body und optional die nachrichtentypspezifischen Zusatzangaben, die [D2.7](D2-datentypen.md#d27-typespecificdata) deklariert. Der Body ist in diesem Stadium **nicht** bereinigt — [F3.AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung) muss vor der Persistierung und vor dem Versand laufen. Der Anwender kann jedes Feld über [UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten) überschreiben. |
| **Ausgelöst durch** | [UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten) Schritt 4. |
| **Semantik** | Sämtliches Wissen über Nachrichtentypen wird über die in [D2.4](D2-datentypen.md#d24-messagetypedt) festgelegte Auflösung bereitgestellt; an dieser Grenze werden Nachrichtentypen nie fest kodiert. |
| **Fehlerbehandlung** | Jeder Fehler des Anbieters wird gemäß [NFR-12d-01](N1-nichtfunktional.md) an UC-06 weitergereicht. Die Notiz bleibt `recorded`; der Anwender kann es erneut versuchen. |

---

## S1.5 NB-04 — GitHub Issues API

Einweg-Push einer durchgesehenen Sprachnotiz als GitHub-Issue.

| Aspekt | Inhalt |
|--------|---------|
| **Operation** | `createIssue(repository, title, body, label) → { number, url }` |
| **Richtung** | Ausgehend (die Antwort wird nur genutzt, um die Issue-Referenz festzuhalten). |
| **Eingaben** | Das fest vorgegebene Ziel-`GitHubRepository` ([D1.2](D1-datenmodell.md#githubrepository)); Titel und bereinigter Body der Notiz (gemäß [F3.AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung), gefordert von [NFR-15b-04](N1-nichtfunktional.md) *Bereinigung des Issue-Inhalts*); sowie genau ein Label, das aus dem `MessageTypeDT` der Notiz aufgelöst wird ([D2.4](D2-datentypen.md#d24-messagetypedt)). |
| **Ausgaben** | Nummer und URL des angelegten Issues, die der aufrufende Anwendungsfall in `VoiceNote.githubIssueNumber` / `VoiceNote.githubIssueUrl` schreibt (siehe [D1.1](D1-datenmodell.md#voicenote)). |
| **Ausgelöst durch** | [UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden) Schritt 4. |
| **Semantik** | Ausschließlich in eine Richtung. Herold liest den Issue-Zustand nach dem Anlegen nicht zurück; an dieser Grenze gibt es keine Synchronisationslogik (siehe P1-Nicht-Ziel [NG-03](P1-ziele-rahmenbedingungen.md) *Lokaler Ticket-Lebenszyklus*). Es wird genau ein Typ-Label gesetzt; die weitere Sichtung (Triage) liegt beim Abnehmer (F1.3). |
| **Fehlerbehandlung** | Jeder Fehler des Anbieters wird gemäß [NFR-12d-01](N1-nichtfunktional.md) an UC-08 weitergereicht. Die Notiz bleibt `processed`; der Anwender kann es erneut versuchen. Bei einem Netzwerkfehler mitten im Aufruf nimmt das System nicht an, dass das Issue angelegt wurde. |

---

## S1.6 NB-05 — Lokale KI-Agenten

Lokale KI-Agenten (Claude Code, OpenCode, …) sind in P2.2 der Vollständigkeit halber aufgeführt. Sie interagieren mit [GitHub Issues](#s15-nb-04--github-issues-api) — lesen versendete Tickets, kommentieren, schließen —, aber nie direkt mit Herold. Herold hat keinen Schnittstellenvertrag mit den Agenten und stellt ihnen keinen bereit.

---

## S1.7 Außerhalb des Umfangs von S1

- **Interne Orchestrierung der Pipeline.** Die Reihenfolge, in der die obigen Operationen aufgerufen werden, die Daten, die sie in `VoiceNote` übertragen, und der für den Anwender sichtbare Ablauf gehören in [F2](F2-anwendungsfaelle.md), nicht hierher.
- **Fachliche Algorithmen innerhalb von Herold.** [F3.AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung) *Markdown-Bereinigung* ist keine Interaktion mit einem Nachbarn; sie läuft lokal auf dem von S1.4 erzeugten Inhalt, bevor dieser persistiert oder über S1.5 übertragen wird.
- **Endpunkt-URLs, Feldnamen der Nutzdaten, Wiederholungsbudgets, Codec-Details.** Implementierungsthemen; siehe `docs/arch/` und Code.
- **Dialog auf Seiten des Anwenders.** Der Browser-Kanal ist in [B1](B1-dialogspezifikation.md) spezifiziert.

---

## S1.8 Querverweise

| Baustein | Bedeutung für S1 |
|-------|-----------------|
| [P2](P2-architekturueberblick.md) | P2.2 zählt die Nachbarsysteme auf; jeder NB-XX-Eintrag dort wird in einem S1-Abschnitt ausgeführt. |
| [F2](F2-anwendungsfaelle.md) | [UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten) ruft [S1.3](#s13-nb-02--openai-whisper-api) und [S1.4](#s14-nb-03--openai-chat-completion-api) auf; [UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden) ruft [S1.5](#s15-nb-04--github-issues-api) auf. |
| [F3](F3-anwendungsfunktionen.md) | [AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung) bereinigt den von S1.4 erzeugten Inhalt, bevor er über S1.5 versendet wird. |
| [D1](D1-datenmodell.md) | S1.3 befüllt `VoiceNote.transcript`; S1.4 befüllt `VoiceNote.processedTitle` / `processedBody` / `metadata`; S1.5 befüllt `VoiceNote.githubIssueNumber` / `githubIssueUrl`. |
| [D2](D2-datentypen.md) | Prompt und Label, die an einen `MessageTypeDT` gebunden sind ([D2.4](D2-datentypen.md#d24-messagetypedt)), steuern S1.4 bzw. S1.5; der Slot-Bestand in [D2.7](D2-datentypen.md#d27-typespecificdata) bestimmt die Struktur der optionalen Zusatzangaben, die S1.4 zurückgibt. |
| [N1](N1-nichtfunktional.md) | [NFR-12a-01](N1-nichtfunktional.md) *Synchrone Verarbeitung* regelt die blockierende Semantik; [NFR-12d-01](N1-nichtfunktional.md) *Synchrone Fehlerbehandlung* regelt die Fehlerweitergabe; [NFR-14c-01](N1-nichtfunktional.md) *Austauschbarkeit des KI-Anbieters* verlangt, dass die von S1.3 und S1.4 genutzte Modellkennung aus der Host-Konfiguration stammt; [NFR-15a-03](N1-nichtfunktional.md) *Validierung des Audio-Uploads* regelt das an S1.3 übergebene Audio; [NFR-15b-04](N1-nichtfunktional.md) *Bereinigung des Issue-Inhalts* regelt den an S1.5 übergebenen Body. |
| [N2](N2-querschnittskonzepte.md) | [N2.2](N2-querschnittskonzepte.md#n22-typgesteuerte-konfiguration) liefert Prompt und Label, die S1.4 und S1.5 nutzen; [N2.5](N2-querschnittskonzepte.md#n25-fehlerbehandlung) ist die übergreifende Strategie hinter der Fehlerweitergabe in S1.1; [N2.7](N2-querschnittskonzepte.md#n27-inhaltsbereinigung) verlangt, dass der an S1.5 übergebene Body [F3.AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung) durchlaufen hat; [N2.8](N2-querschnittskonzepte.md#n28-umgang-mit-geheimnissen) regelt die Zugangsdaten, die jeder ausgehende Aufruf trägt. |
| [P1](P1-ziele-rahmenbedingungen.md) | Das Nicht-Ziel [NG-03](P1-ziele-rahmenbedingungen.md) *Lokaler Ticket-Lebenszyklus* legt S1.5 als Einweg-Push fest. |
