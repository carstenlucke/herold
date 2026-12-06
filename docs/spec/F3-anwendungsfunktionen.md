# F3 — Anwendungsfunktionen

Anwendungsfunktionen im Sinne von Siedersleben (Kapitel 4.4): atomare, wiederverwendbare Verhaltenseinheiten, die aus einem oder mehreren Anwendungsfällen (F2) aufgerufen werden und **aus Sicht des Anwenders genug algorithmische Substanz** besitzen, um eine eigene Beschreibung außerhalb des Anwendungsfalls zu rechtfertigen. F3 beschreibt bewusst **keine** Masken, Controller oder Speicherung; diese gehören in [B1](B1-dialogspezifikation.md), [F2](F2-anwendungsfaelle.md) bzw. in die Architekturdokumentation.

Gemäß dem Kriterium von Siedersleben ist F3 echten Anwendungsalgorithmen vorbehalten. Belange, die **nicht** in F3 gehören, sind in ihren jeweiligen Hauptbausteinen erfasst:

- **Aufrufe von Nachbarsystemen** (Transkription, Inhaltsgenerierung, Versand von Issues) — siehe [S1](S1-nachbarsysteme.md). Der Algorithmus liegt in diesen Fällen außerhalb von Herold.
- **Statusautomaten und Lebenszyklus-Invarianten von Entitäten** — siehe [D1](D1-datenmodell.md) und [D2](D2-datentypen.md). Der Statusautomat für `VoiceNote` ist [D2.5](D2-datentypen.md#d25-notestatusdt); der Lebenszyklus des Audiodokuments ist unter [D1.1 *VoiceNote*](D1-datenmodell.md#voicenote) erfasst.
- **Typgesteuertes Verhalten und Eingabevalidierung** — siehe [D2.4](D2-datentypen.md#d24-messagetypedt), [D2.7](D2-datentypen.md#d27-typespecificdata) und [N2](N2-querschnittskonzepte.md) *Typgesteuerte Konfiguration* / *Validierung*.
- **Reines CRUD auf dem Anwendungsdatenspeicher** — Implementierung, nicht Spezifikation.

Übrig bleibt eine Funktion — die Markdown-Bereinigung —, die echt algorithmisch ist, lokal läuft und in mehreren Anwendungsfällen wiederverwendet wird.

---

## F3.1 Funktionskatalog

| ID | Funktion | Zweck |
|----|----------|---------|
| [AF-03](#af-03--markdown-bereinigung) | Markdown-Bereinigung | Beliebiges Markdown auf eine sichere Teilmenge reduzieren, die sich für die Speicherung und den nachgelagerten Versand eignet. |

Die früheren Bezeichner AF-01, AF-02, AF-04, AF-05, AF-06, AF-07 und AF-08 wurden aufgegeben und ihre Inhalte, wie in der Einleitung aufgeführt, nach S1, D1/D2 oder N2 verlagert; AF-03 behält seinen Bezeichner, damit eingehende Verweise (NFR-15b-04) nicht brechen.

---

## F3.2 Funktionsbeschreibung

### AF-03 — Markdown-Bereinigung

| Abschnitt | Inhalt |
|---------|---------|
| **Zweck** | Beliebiges Markdown vor dem Speichern oder Versenden auf eine sichere, vorhersehbare Teilmenge reduzieren. |
| **Eingaben** | Rohe Markdown-Zeichenkette. |
| **Ausgaben** | Bereinigte Markdown-Zeichenkette. |
| **Regeln und Invarianten** | - Entfernt Konstrukte, die ausführbare oder darstellungsbezogene Nebenwirkungen haben können (Skriptinhalte, rohes HTML außerhalb einer Positivliste, javascript-URLs usw.), wie von [NFR-15b-04](N1-nichtfunktional.md) *Bereinigung des Issue-Inhalts* gefordert.<br>- Idempotent: Die Anwendung der Funktion auf ihre eigene Ausgabe liefert dieselbe Ausgabe.<br>- Bewahrt die Absicht des Anwenders für die legitime Teilmenge (Überschriften, Listen, Links, Code-Blöcke, Hervorhebungen). |
| **Verwendet von** | [UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten) *Sprachnotiz verarbeiten* (bereinigt generierten Inhalt); [UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten) *Generierten Inhalt bearbeiten* (bereinigt Änderungen des Anwenders); [UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden) *Sprachnotiz versenden* (bereinigt den Inhalt unmittelbar vor dem Push über [S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api)). |

---

## F3.3 Außerhalb des Umfangs von F3

- **Authentifizierung und Prüfung der Zwei-Faktor-Authentifizierung.** Querschnittsbelang; siehe [N2.4](N2-querschnittskonzepte.md#n24-authentifizierung-und-session) und die einschlägigen NFRs in [N1](N1-nichtfunktional.md).
- **Aufrufe von Nachbarsystemen.** Transkription, Inhaltsgenerierung und Versand an GitHub stehen in [S1](S1-nachbarsysteme.md), nicht hier. Den Algorithmus liefert in diesen Fällen das Drittsystem.
- **Statusübergänge und Lebenszyklen von Entitäten.** Der Statusautomat von `VoiceNote` ([D2.5](D2-datentypen.md#d25-notestatusdt)) und der Lebenszyklus des Audiodokuments ([D1.1 *VoiceNote*](D1-datenmodell.md#voicenote)) sind Invarianten der Entitäten, keine Anwendungsfunktionen.
- **Typgesteuerte Auflösung der Konfiguration und typbezogene Eingabevalidierung.** Querschnittskonzepte; siehe [N2.2](N2-querschnittskonzepte.md#n22-typgesteuerte-konfiguration) und [N2.3](N2-querschnittskonzepte.md#n23-validierung), gestützt auf [D2.4](D2-datentypen.md#d24-messagetypedt) und [D2.7](D2-datentypen.md#d27-typespecificdata).
- **Persistenzoperationen.** Laden und Speichern von Sprachnotiz-Datensätzen, Statusaktualisierungen als Datenbankoperation und Datei-Ein-/Ausgabe für Audio sind Implementierungsbelange.
- **Darstellung, Navigation, Maskenlayout.** Gehören in [B1](B1-dialogspezifikation.md).
- **Behandlung von HTTP-Routen, Controller, Middleware.** Implementierung, nicht Spezifikation.

---

## F3.4 Querverweise

| Baustein | Bedeutung für F3 |
|-------|-----------------|
| [F1](F1-geschaeftsprozesse.md) | Aktivität A7 begründet AF-03 (Prüfung des generierten Inhalts durch den Anwender vor dem Versand). |
| [F2](F2-anwendungsfaelle.md) | [UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten), [UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten), [UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden) rufen AF-03 auf. |
| [S1](S1-nachbarsysteme.md) | AF-03 bereinigt den von [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api) erzeugten Inhalt, bevor er über [S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api) versendet wird. |
| [N1](N1-nichtfunktional.md) | [NFR-15b-04](N1-nichtfunktional.md) *Bereinigung des Issue-Inhalts* ist die verbindliche Anforderung an AF-03. |
| [N2](N2-querschnittskonzepte.md) | [N2.7](N2-querschnittskonzepte.md#n27-inhaltsbereinigung) ist die übergreifende Strategie, die AF-03 an jeder Speicher- und Versandgrenze einplant. |
| [E2](E2-glossar.md) | Definitionen für *Sprachnotiz*, *Nachrichtentyp*. |
