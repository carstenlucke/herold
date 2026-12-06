# F1 — Geschäftsprozesse

Reale Arbeitsabläufe, an denen Herold beteiligt ist, im Sinne von Siedersleben (Kapitel 4.3): Ein Geschäftsprozess ist eine zeitlich und logisch geordnete Folge von Aktivitäten, beschrieben **unabhängig von jedem IT-System**. Ein Prozess kann ganz, teilweise oder gar nicht durch IT unterstützt werden — und die meisten nichttrivialen Prozesse nutzen **mehrere** IT-Systeme im Zusammenspiel.

Herold ist eines dieser unterstützenden IT-Systeme. Der hier dokumentierte Prozess reicht deshalb über die Systemgrenze von Herold hinaus: Er beginnt, bevor der Anwender den Browser öffnet, und endet, nachdem ein nachgelagerter Konsument auf das entstandene GitHub Issue reagiert hat. Herold bildet das Segment *Aufnahme und Versand* des Prozesses — wichtig, aber nicht das Ganze.

Die Bausteine, die diesen Prozess in von Herold umgesetztes Verhalten überführen, sind **F2** (Anwendungsfälle — die systemgestützten Aktivitäten) und **F3** (Anwendungsfunktionen — die über mehrere Anwendungsfälle hinweg wiederverwendeten Algorithmen).

---

## F1.1 Prozess: Von der Sprachnotiz zum Issue

Herold unterstützt einen **einzigen Geschäftsprozess**: die sprachgestützte Erfassung einer Idee, einer Beobachtung oder einer Aufgabe und deren Versand als GitHub Issue an einen nachgelagerten Konsumenten — typischerweise einen KI-Agenten, gelegentlich einen menschlichen Leser. Das Herold-interne Segment ist unabhängig davon, welche Art von Notiz erfasst wird, stets dasselbe; die Variation liegt im *Typ-Label*, das dem Issue angehängt wird und die Behandlung durch den nachgelagerten Konsumenten steuert (siehe F1.2).

### F1.1.1 Akteure

| Akteur | Art | Rolle |
|-------|------|------|
| **Anwender** | Mensch | Stößt den Prozess an; spricht; prüft; versendet. |
| **Mobilgerät / Browser** | IT-System (Client) | Nimmt Audio auf; stellt die Oberfläche dar. |
| **Herold** | IT-System | Speichert die Notiz; orchestriert Transkription und Inhaltsgenerierung; überträgt an GitHub. |
| **OpenAI Whisper API** | IT-System (Drittanbieter) | Sprache-zu-Text. |
| **OpenAI Chat Completion API** | IT-System (Drittanbieter) | Generierung von Titel und Body gemäß dem Prompt des Nachrichtentyps. |
| **GitHub Issues** | IT-System (Drittanbieter) | Endgültige Ticket-Ablage. |
| **Nachgelagerter Konsument** | IT-System (typischerweise ein KI-Agent) oder Mensch | Liest das Issue, interpretiert das Typ-Label und handelt entsprechend. |

Herold selbst, der KI-Agent, GitHub und OpenAI sind hier als Akteure aufgeführt. Siedersleben behandelt jedes IT-System als Akteur des Geschäftsprozesses, gleichrangig mit Menschen.

### F1.1.2 Aktivitäten

In zeitlicher Reihenfolge aufgeführt. Die Spalte **Unterstützung** nennt den Akteur, der die Aktivität maßgeblich ausführt; als *manuell* gekennzeichnete Aktivitäten sind nicht systemgestützt, auch wenn ein IT-System beiläufig beteiligt ist.

| # | Aktivität | Unterstützung | Anmerkungen |
|---|----------|---------|-------|
| A1 | Anwender fasst eine Absicht (Idee, Aufgabe, Beobachtung) | manuell | Vor Herold; keine IT-Unterstützung. |
| A2 | Anwender öffnet Herold, um eine neue Notiz zu beginnen | Browser → Herold | Einstiegspunkt; Klammer zwischen A1 und den von Herold unterstützten Aktivitäten. |
| A3 | Anwender nimmt die Sprachnotiz auf (wählt den Nachrichtentyp und füllt erforderliche Zusatzfelder aus) | Browser | Status `recorded`. Der Nachrichtentyp wird als Parameter der Aufnahme erfasst, nicht als eigene Aktivität; er steuert den Prompt (A6) und das ausgehende Label (A8). Die Aufnahme wird beim Empfang gemäß [NFR-15a-03](N1-nichtfunktional.md) *Validierung des Audio-Uploads* validiert. Die Aufnahme muss gemäß [NFR-13a-01](N1-nichtfunktional.md) *Mobile und Desktop-Nutzung* in mobilen und Desktop-Browsern funktionieren. |
| A4 | Anwender stößt die Verarbeitung an | Herold | Die Verarbeitung beginnt; der Anwender wartet auf das Ergebnis ([NFR-12a-01](N1-nichtfunktional.md) *Synchrone Verarbeitung*). |
| A5 | Audio wird transkribiert | OpenAI Whisper | Die Verarbeitung wartet auf das Transkript. Ein Fehlschlag wird dem Anwender ohne Zustandsänderung angezeigt ([NFR-12d-01](N1-nichtfunktional.md) *Synchrone Fehlerbehandlung*). |
| A6 | Das Transkript wird in Titel + Body (und optionale Zusatzfelder) strukturiert | OpenAI Chat | Der Prompt ist typspezifisch. Fehlerbehandlung gemäß [NFR-12d-01](N1-nichtfunktional.md). |
| A7 | Anwender prüft und bearbeitet den generierten Inhalt | Herold | Status `processed`; Markdown wird beim Speichern gemäß [NFR-15b-04](N1-nichtfunktional.md) *Bereinigung des Issue-Inhalts* bereinigt. |
| A8 | Anwender versendet die Notiz | Herold → GitHub | Status `sent`; Issue-Referenz wird festgehalten. Der Push setzt die Bereinigung voraus ([NFR-15b-04](N1-nichtfunktional.md)) und wird abgeschlossen, während der Anwender wartet ([NFR-12a-01](N1-nichtfunktional.md)). |
| A9 | Nachgelagerter Konsument liest das Issue und handelt entsprechend dem Typ-Label | Nachgelagerter Konsument | Außerhalb der Kontrolle von Herold. |
| A10 | Prozessabschluss | Nachgelagerter Konsument oder Anwender | Issue geschlossen, archiviert oder einfach aufbewahrt, je nach Typ. |

**A1 sowie A9–A10 sind bewusst aufgenommen.** Sie rahmen den Beitrag von Herold ein und machen deutlich, dass der Prozess mit oder ohne Herold existiert — Herold ersetzt in A2–A8 das *Tippen*, nicht den Arbeitsablauf selbst.

### F1.1.3 Dokumente

Konkrete Artefakte, die den Prozess durchlaufen.

| Dokument | Entsteht in | Format |
|----------|-----------|--------|
| **Audioaufnahme** | A3 | Browser-native Audioaufnahme. |
| **Transkript** | A5 | Reiner Text. |
| **Strukturierter Inhalt** | A6 | Titel, Body und optionale Zusatzfelder gemäß dem Schema des Nachrichtentyps. |
| **Sprachnotiz-Datensatz** | A3, fortgeschrieben bis A8 | Persistenter Datensatz mit Status, Typ, Inhalt und Issue-Referenz. |
| **GitHub Issue** | A8 | Titel + Markdown-Body + Typ-Label, in einem privaten Repository. |
| **Nachgelagertes Artefakt** | A9–A10 | Typabhängig und außerhalb von Herold (z. B. Pull Request, Vault-Notiz, archiviertes Issue). |

### F1.1.4 Datenspeicher

| Speicher | Eigentümer | Enthält |
|-------|-------|-------|
| **Lokale Audioablage** | Herold | Audioaufnahme, gespeichert zusammen mit dem Sprachnotiz-Datensatz. Wird nur entfernt, wenn die Notiz gelöscht wird (siehe UC-11 in [F2](F2-anwendungsfaelle.md)). |
| **Anwendungsdatenspeicher** | Herold | Sprachnotiz-Datensätze, Status, generierter Inhalt, Issue-Referenzen, Typ-Metadaten. |
| **GitHub-Repository (Issues)** | GitHub | Einziges externes Ziel. Maßgebliche Quelle für die versendete Notiz. |
| **Gedächtnis / Notiz-App des Anwenders** | Anwender | Vor dem Prozess (A1) und nachträgliche Prüfung des Ergebnisses beim Konsumenten. |

### F1.1.5 Aktivitätsdiagramm

UML-Aktivitätsdiagramm mit einer Schwimmbahn je Akteur. Der Ablauf ist linear, mit einer vom Anwender gesteuerten Prüfschleife bei A7.

Die Bezeichnungen **A1–A10** nummerieren die eigentlichen Schritte des Geschäftsprozesses, unabhängig davon, welcher Akteur sie ausführt. A1 (Anwender), A9 und A10 (nachgelagerter Konsument) sind bewusst gemeinsam mit den von Herold unterstützten Schritten A2–A8 nummeriert: Sie rahmen den Beitrag von Herold ein und zeigen, dass der Prozess mit oder ohne Herold existiert.

Die drei **unnummerierten Knoten** im Diagramm — `Transkript persistieren`, `Strukturierten Inhalt persistieren`, `Issue persistiert` — sind *keine* Geschäftsaktivitäten. Es sind interne Übergabeschritte, die aufeinanderfolgende nummerierte Aktivitäten verbinden und den Fluss der Artefakte zwischen den Akteuren sichtbar machen. Insbesondere vermittelt Herold zwischen den beiden OpenAI-Diensten: Das Transkript aus A5 kehrt zur Speicherung zu Herold zurück, bevor A6 aufgerufen wird.

Anwender und Browser teilen sich eine Schwimmbahn, weil der Browser im Prozess keine eigenständige Handlungsmacht hat — er stellt die Oberfläche dar und nimmt im Auftrag des Anwenders Audio auf. Die Akteursliste in F1.1.1 unterscheidet beide dennoch, da der Browser ein eigenständiger IT-Akteur mit eigenem Beitrag bleibt (Audioaufnahme, Darstellung der Oberfläche); das Zusammenlegen der Schwimmbahn ist eine Darstellungsentscheidung, keine Neudefinition der Akteure.

![F1-Aktivitätsdiagramm — Von der Sprachnotiz zum Issue](diagrams-png/f1-activities.png)

---

## F1.2 Rolle des Nachrichtentyps

Der **Nachrichtentyp** der Notiz (`general`, `todo`, `diary`, `youtube`, `obsidian`, …) ist ein *Parameter* des Prozesses, kein eigener Prozess. Er bewirkt zweierlei:

- **Innerhalb von Herold** (A3, A6, A8): Er wählt den Vorverarbeitungs-Prompt, der Titel und Body formt, legt die optionalen Zusatzfelder fest, die der Anwender ausfüllen kann, und bestimmt das GitHub-Label, das dem versendeten Issue angehängt wird.
- **Außerhalb von Herold** (A9–A10): Er signalisiert dem nachgelagerten Konsumenten, welche Art der Behandlung angemessen ist. Ein auf Programmierung ausgerichteter Agent kann `todo` als Arbeitspaket behandeln und einen Pull Request erzeugen; ein Obsidian-Synchronisationsagent kann mit `obsidian` gelabelte Issues in einen Vault übernehmen; ein tagebuchkundiger Konsument kann `diary`-Issues in ein Journal einordnen; Typen ohne konfigurierten Konsumenten bleiben einfach als archiviertes Issue erhalten.

Ein neuer Nachrichtentyp führt keinen neuen Geschäftsprozess ein — er ergänzt den bestehenden um ein neues Paar aus Label und Prompt. Das Ökosystem der nachgelagerten Konsumenten, das außerhalb von Herold betrieben wird, entscheidet, was mit jedem Label geschieht. Die Menge der verfügbaren Nachrichtentypen ist konfigurierbar.

Deshalb dokumentiert F1 nur einen Prozess: Der Herold-interne Ablauf ist typunabhängig, und das typspezifische Verhalten liegt entweder *vor* Herold (in der Wahl des Anwenders) oder *nach* Herold (in der Logik des Konsumenten).

---

## F1.3 Grenzen

Aktivitäten und Belange, die bewusst **nicht** Teil dieses Prozesses sind:

- **Auswahl, Konfiguration und Ausführung von Agenten.** Der Anwender wählt und betreibt den nachgelagerten Agenten unabhängig. Siehe P1-Nicht-Ziel [NG-02](P1-ziele-rahmenbedingungen.md) *Agentensteuerungs-API*.
- **Triage und Labeling von Issues über das Nachrichtentyp-Label hinaus.** Herold hängt genau ein Typ-Label sowie Titel/Body an. Jede weitere Triage (Priorität, Meilenstein, Zuständigkeit) erfolgt in GitHub durch den Anwender oder den Agenten.
- **Issue-Lebenszyklus nach dem Versand.** Statussynchronisation, Kommentare und Schließen werden in GitHub erledigt; Herold liest nichts zurück. P1-Nicht-Ziel [NG-03](P1-ziele-rahmenbedingungen.md) *Lokaler Ticket-Lebenszyklus*.
- **Prozessübergreifende Koordination.** Jede Sprachnotiz ist eine Prozessinstanz. Herold kennt kein Konzept verwandter Notizen, Threads oder Kampagnen.
- **Arbeitsabläufe mit mehreren Anwendern.** Einzelbenutzersystem gemäß [CON-3a-04](P1-randbedingungen.md) *Einzelbenutzersystem*.

---

## F1.4 Vermiedene Anti-Patterns

Gemäß den Warnungen von Siedersleben (Kapitel 4.3):

- Dieser Baustein ist **kein Flussdiagramm**. Die textuelle Beschreibung rund um die Aktivitätstabelle trägt die Aussage; das Diagramm dient der Veranschaulichung.
- F1 ist **nicht die Spezifikation**. F1 ist der erste Schritt. Die funktionale Oberfläche wird in **F2** festgelegt, algorithmische Details in **F3**, Daten in **D1**.
- Kein Code, kein SQL, keine Klassennamen. Aktivitäten werden aus fachlicher Sicht beschrieben; Implementierungsentscheidungen liegen in [`docs/arch/`](../arch/).

---

## F1.5 Querverweise

| Baustein | Bedeutung für F1 |
|-------|-----------------|
| [P1](P1-ziele-rahmenbedingungen.md) | Ziele G-01, G-02, G-05 — warum dieser Prozess existiert. |
| [P2](P2-architekturueberblick.md) | NB-01 bis NB-05 — jeder Akteur aus F1.1.1 ist einem Nachbarsystem zugeordnet. |
| [F2](F2-anwendungsfaelle.md) | Die Anwendungsfälle UC-05 bis UC-08 realisieren die Aktivitäten A2–A8; die Zugangs-UCs (UC-01 bis UC-04) rahmen den Prozess ein. |
| [F3](F3-anwendungsfunktionen.md) | [AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung) *Markdown-Bereinigung* läuft innerhalb von A6, A7 und an der Versandgrenze in A8. |
| [S1](S1-nachbarsysteme.md) | [S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api) und [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api) werden innerhalb von A5/A6 aufgerufen; [S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api) wird in A8 aufgerufen. |
| [D1](D1-datenmodell.md) | Sprachnotiz-Datensatz, Lebenszyklus des Audiodokuments, Issue-Referenz, Metadaten des Nachrichtentyps. Statusübergänge ([D2.5](D2-datentypen.md#d25-notestatusdt)) werden durch A3, A6 und A8 ausgelöst. |
| [N1](N1-nichtfunktional.md) | Latenzbudget von Ende zu Ende für A4–A8 ([NFR-12a-01](N1-nichtfunktional.md) *Synchrone Verarbeitung*); reaktionsfähige Aufnahme in A3 auf Mobilgeräten und Desktop ([NFR-13a-01](N1-nichtfunktional.md) *Mobile und Desktop-Nutzung*); Randbedingungen für den Audio-Upload in A3 ([NFR-15a-03](N1-nichtfunktional.md) *Validierung des Audio-Uploads*). |
