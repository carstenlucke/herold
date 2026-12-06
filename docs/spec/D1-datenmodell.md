# D1 — Datenmodell

> **Status: Entwurf.** Die Bausteingrenzen folgen dem Bauplan nach Siedersleben; Details können sich noch verschieben, während sich F2/F3 festigen.

D1 erfasst die *Information*, die Herold orchestriert — unabhängig davon, wo diese Information physisch liegt. Das Modell umfasst zwei Datenbestände:

- **Herold-Daten** — Information, die Herold selbst hält. Der größte Teil liegt in der lokalen Datenbank; Audioaufnahmen liegen in der lokalen Dateiablage und werden über `VoiceNote.audioPath` referenziert; das `RecoveryToken` liegt als einzelnes, flüchtiges Artefakt in der lokalen Dateiablage und ist die einzige Entität, die der Anwender Out-of-Band ablegt.
- **Ticket-Daten** — Information, die einem Nachbarsystem (GitHub Issues) gehört, in die Herold schreibt und auf die Herold zurückverweist.

Konfigurationsparameter, die der Host-Betreiber Out-of-Band bereitstellt (Prompt und Zusatzfeld-Struktur je Typ, GitHub-Zugangsdaten und Ziel-Repository, OpenAI-Modellkennungen), sind **nicht** als D1-Entitäten modelliert. Sie sind Konstanten des laufenden Systems auf Spezifikationsebene und werden über UC-12 eingesehen.

Das Diagramm und die Tabellen unten zeigen **ausschließlich Entitätstypen**. Nichttriviale fachliche Datentypen, die als Attributtypen referenziert werden — z. B. `Identifier`, `OpaqueSecret`, `NoteStatusDT`, `IssueStateDT`, `MessageTypeDT`, `TypeSpecificData` — sind in [D2](D2-datentypen.md) katalogisiert. Triviale Typen (`Text`, `Integer`, `Boolean`, `Date`, `Email`, `URL`, `Timestamp`, `Markdown`) werden in ihrer üblichen Bedeutung verwendet und nicht gesondert definiert. Speicherentscheidungen und das physische Schema gehören in die Architekturebene — siehe [A08 § 8.1, Domänenmodell und Persistenz](../arch/A08-querschnittliche-konzepte.md#81-domänenmodell-und-persistenz) — und in den Code, nicht hierher.

![D1 Informationsmodell](diagrams-png/d1-information-model.png)

---

## D1.1 Herold-Daten

Information, die Herold selbst besitzt und persistiert.

### VoiceNote

Die zentrale Entität. Eine Instanz je aufgenommener Sprachnotiz, von der Aufnahme bis zum Versand.

| Attribut | Typ | Anmerkungen |
|-----------|------|-------|
| `id` | Identifier | Stabil, zeitlich sortierbar. |
| `type` | MessageTypeDT | Der gebundene Nachrichtentyp. Siehe [D2.4](D2-datentypen.md#d24-messagetypedt). |
| `status` | NoteStatusDT | Siehe [D2.5](D2-datentypen.md#d25-notestatusdt). |
| `audioPath` | Text [0..1] | Verweis in die lokale Audioablage. Wird bei der Aufnahme gesetzt; wird zusammen mit der Notiz durch UC-11 entfernt. Unterliegt [NFR-15a-03](N1-nichtfunktional.md) *Validierung des Audio-Uploads*. |
| `transcript` | Text [0..1] | Wird gesetzt, sobald [S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api) antwortet. Längenbegrenzt gemäß [N2.3](N2-querschnittskonzepte.md#n23-validierung). |
| `processedTitle` | Text [0..1] | Wird gesetzt, sobald [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api) antwortet; bearbeitbar in [UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten). Längenbegrenzt gemäß [N2.3](N2-querschnittskonzepte.md#n23-validierung). |
| `processedBody` | Markdown [0..1] | Wird gesetzt, sobald [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api) antwortet; bearbeitbar in [UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten); bereinigt gemäß [NFR-15b-04](N1-nichtfunktional.md); längenbegrenzt gemäß [N2.3](N2-querschnittskonzepte.md#n23-validierung). |
| `metadata` | TypeSpecificData [0..1] | Datensatz aus benannten Slots je `MessageTypeDT`. Slot-Bestand und Slot-Typen sind auf Spezifikationsebene festgelegt — siehe [D2.7](D2-datentypen.md#d27-typespecificdata). Validiert in [UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen) und [UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten) gemäß [N2](N2-querschnittskonzepte.md) *Validierung*. |
| `githubIssueNumber` | Integer [0..1] | Verweist auf `GitHubIssue.number`. Je Repository eindeutig. Wird zusammen mit `githubIssueUrl` befüllt, wenn die Notiz `sent` erreicht. |
| `githubIssueUrl` | URL [0..1] | Verweist auf `GitHubIssue.url`. Stabile, aufrufbare URL des versendeten Issues. |
| `errorMessage` | Text [0..1] | Letzte Fehlerursache; wird bei erfolgreicher Wiederholung geleert. |
| `createdAt` | Timestamp | |
| `updatedAt` | Timestamp | |

**Assoziationen:**
- `..> GitHubIssue` — `githubIssueNumber` (→ `number`) und `githubIssueUrl` (→ `url`) verweisen auf ein Issue bei GitHub, sobald die Notiz versendet wurde.

**Statusinvarianten.** Zulässige Statuswerte und ihre erreichbaren Übergänge sind in [D2.5](D2-datentypen.md#d25-notestatusdt) *NoteStatusDT* definiert. Der Status wird nur bei erfolgreichem Abschluss der zugehörigen Aktion aus [UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen) / [UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten) / [UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden) weitergeschaltet; Fehler befüllen `errorMessage` und lassen den Status unverändert.

**Invarianten des Audiodokuments.**

- `audioPath` wird bei der Aufnahme ([UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen)) gesetzt und bleibt für die gesamte Lebensdauer an die Notiz gebunden; die Aufnahme lässt sich während dieser gesamten Lebensdauer abspielen ([UC-10](F2-anwendungsfaelle.md#uc-10--sprachnotiz-ansehen)).
- Es gibt kein zeitgesteuertes Aufräumen, keine Aufbewahrungsfrist und kein durch `processed` ausgelöstes Löschen. Format- und Größenbeschränkungen an der Upload-Grenze regelt [NFR-15a-03](N1-nichtfunktional.md) *Validierung des Audio-Uploads*.
- Die Aufnahme wird zusammen mit der Notiz durch [UC-11](F2-anwendungsfaelle.md#uc-11--sprachnotiz-löschen) in einem einzigen Alles-oder-nichts-Schritt entfernt: Entweder sind beide weg oder keines von beiden. Das Entfernen ist unumkehrbar.
- Die Aufnahme existiert nie ohne ihre zugehörige `VoiceNote`, und eine `VoiceNote` ohne ihr Audiodokument ist nie beobachtbar.

![D1 Audiodokument — Lebenszyklus](diagrams-png/d1-audio-lifecycle-states.png)

### Operator

Der einzige menschliche Benutzer. Gemäß [CON-3a-04](P1-randbedingungen.md) *Einzelbenutzersystem* gibt es höchstens eine Anwender-Instanz.

Die Authentifizierung ([NFR-15a-01](N1-nichtfunktional.md) *Zwei-Faktor-Authentifizierung im Browser*) erfolgt über **API-Schlüssel + TOTP**. Der erste Faktor ist der API-Schlüssel, dessen Hash in `apiKeyHash` gehalten wird; der zweite Faktor ist das TOTP, dessen gemeinsames Geheimnis in `totpSecret` gehalten wird.

| Attribut | Typ | Anmerkungen |
|-----------|------|-------|
| `id` | Identifier | |
| `name` | Text | |
| `email` | Email | |
| `apiKeyHash` | OpaqueSecret [0..1] | Prüfwert für den ersten Faktor. Der Anwender legt bei der Anmeldung (UC-01) den API-Schlüssel im Klartext vor; das System vergleicht dessen Hash in konstanter Zeit gemäß [D2.6](D2-datentypen.md#d26-opaquesecret). Wird bei der Erstinstallation aus der Host-Konfiguration befüllt; durch UC-03 erneuert. |
| `totpSecret` | OpaqueSecret [0..1] | Gemeinsames Geheimnis des zweiten Faktors. Wird in UC-02 Schritt 1 vorläufig gebunden und in Schritt 5 bestätigt; durch UC-03 geleert. |
| `totpConfirmedAt` | Timestamp [0..1] | Markiert den Abschluss von UC-02. Solange nicht gesetzt, kann UC-01 nicht erfolgreich abschließen. |
| `totpLastAcceptedStep` | Integer [0..1] | Zeitschritt des zuletzt akzeptierten Codes für den zweiten Faktor (UC-01 Schritt 5, UC-02 Schritt 5). Ein Code, dessen Zeitschritt kleiner oder gleich diesem Wert ist, wird abgewiesen; so schließt jeder Code höchstens eine Anmeldung ab ([NFR-15a-01](N1-nichtfunktional.md)). Der Wert steigt nur; UC-03 lässt ihn unverändert, weil Zeitschritte monoton wachsen und der Wert auch für ein neu eingerichtetes Geheimnis gültig bleibt. |

### RecoveryToken

Ein einzelnes, flüchtiges Artefakt in der lokalen Dateiablage, das der Anwender Out-of-Band ablegt, wenn er ausgesperrt ist (Vorbedingung von UC-03). Es ist als eigene Entität modelliert, weil es — anders als alle übrigen Entitäten der Herold-Daten — *vom Anwender abgelegt* statt vom System erzeugt wird und in der Dateiablage statt in der Datenbank liegt.

| Attribut | Typ | Anmerkungen |
|-----------|------|-------|
| `token` | OpaqueSecret | Vom Anwender gewählte geheime Zeichenkette; der gesamte Inhalt des Artefakts. Wird bei der Einlösung in konstanter Zeit gemäß [D2.6](D2-datentypen.md#d26-opaquesecret) geprüft. |
| `placedAt` | Timestamp | Zeitpunkt, zu dem das Artefakt in der Dateiablage angelegt wurde; Grundlage für die Gültigkeitsdauer, die [NFR-15a-04](N1-nichtfunktional.md) *Ablauf des Wiederherstellungs-Tokens* durchsetzt. |

**Multiplizität.** Es existiert zu jedem Zeitpunkt höchstens ein `RecoveryToken`. Spätere Ablagen überschreiben das vorherige.

**Lebensdauer.**
- Wird vom Anwender Out-of-Band angelegt (direkter Schreibzugriff auf die Dateiablage des Hosts).
- Läuft gemäß [NFR-15a-04](N1-nichtfunktional.md) 60 Minuten nach `placedAt` ab.
- Wird vom System bei erfolgreicher Einlösung in UC-03 Schritt 4 gelöscht.
- Ein fehlendes Token, ein abgelaufenes Token und ein Token, dessen Geheimnis nicht mit der eingegebenen Zeichenkette übereinstimmt, erscheinen dem Anwender gemäß [NFR-15a-04](N1-nichtfunktional.md) alle als dieselbe generische Abweisung.

**Nebenwirkungen der Einlösung (UC-03):** Das Löschen des `RecoveryToken` löst in einem Schritt aus: (a) Leeren von `Operator.totpSecret` und `Operator.totpConfirmedAt`, (b) Erzeugen eines neuen API-Schlüssels, Persistieren seines Hashes in `Operator.apiKeyHash` und genau einmalige Anzeige des neuen API-Schlüssels im Klartext für den Anwender.

---

## D1.2 Ticket-Daten

Information, die einem Nachbarsystem gehört. Herold *schreibt* sie beim Versand und *navigiert* über die persistierte Referenz *zurück*, pflegt aber nicht ihren Lebenszyklus (vgl. P1-Nicht-Ziel [NG-03](P1-ziele-rahmenbedingungen.md) *Lokaler Ticket-Lebenszyklus*).

### GitHubIssue

| Attribut | Typ | Anmerkungen |
|-----------|------|-------|
| `number` | Integer | Je Repository. |
| `url` | URL | |
| `title` | Text | Wird in UC-08 aus `VoiceNote.processedTitle` zusammengesetzt. |
| `body` | Markdown | Wird in UC-08 aus `VoiceNote.processedBody` (bereinigt) zusammengesetzt. |
| `labels` | Set<Text> | Enthält ein Label je `MessageTypeDT`, das die Host-Konfiguration festlegt. |
| `state` | IssueStateDT | Siehe [D2.3](D2-datentypen.md#d23-issuestatedt). Aus Sicht von Herold nur lesbar. |

### GitHubRepository

| Attribut | Typ | Anmerkungen |
|-----------|------|-------|
| `owner` | Text | |
| `name` | Text | |

Das Repository ist auf Host-Ebene per Konfiguration festgelegt. Issues liegen innerhalb ihres Repositorys.

---

## D1.3 Außerhalb des Umfangs von D1

- **Physisches Schema** — Tabellenaufbau, Spaltentypen, Indizes, Migrationen: Architekturthema, dokumentiert in [A08 § 8.1, Domänenmodell und Persistenz](../arch/A08-querschnittliche-konzepte.md#81-domänenmodell-und-persistenz), nicht in D1.
- **Session- und frameworkinterne Speicherung** — Sessions, Job-Queue, Cache: keine fachliche Information.
- **Host-Konfiguration** — Prompt und Zusatzfeld-Struktur je Typ, GitHub-Zugangsdaten und Ziel-Repository, OpenAI-Modellkennungen: Konstanten des laufenden Systems auf Spezifikationsebene, keine D1-Entitäten. Einsehbar über UC-12.
- **Flüchtige API-Nutzdaten** an OpenAI — Anfrage und Antwort sind Transformationen, keine Entitäten; ihre *Ergebnisse* gehen in `VoiceNote` ein (Transkript, verarbeiteter Inhalt) und sind dort modelliert.
- **Zustandsänderungen auf GitHub-Seite nach dem Versand** — Kommentare, Label-Änderungen, Schließen, Löschen: außerhalb des Umfangs von Herold ([NG-03](P1-ziele-rahmenbedingungen.md)).

---

## D1.4 Querverweise

| Baustein | Bedeutung für D1 |
|-------|-----------------|
| [F1](F1-geschaeftsprozesse.md) | Die Aktivitäten A3, A6, A7, A8 schreiben in `VoiceNote`; A8 befüllt `githubIssueNumber` / `githubIssueUrl` und legt das `GitHubIssue` an. |
| [F2](F2-anwendungsfaelle.md) | Jeder Anwendungsfall liest oder schreibt eine oder mehrere der hier beschriebenen Entitäten. UC-11 ist der einzige, der löscht. |
| [F3](F3-anwendungsfunktionen.md) | [AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung) bereinigt `processedBody` vor der Persistierung und vor dem Versand. |
| [S1](S1-nachbarsysteme.md) | [S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api) befüllt `transcript`; [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api) befüllt `processedTitle` / `processedBody` / `metadata`; [S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api) befüllt `githubIssueNumber` / `githubIssueUrl`. |
| [N2](N2-querschnittskonzepte.md) | [N2.2](N2-querschnittskonzepte.md#n22-typgesteuerte-konfiguration) regelt die Nachrichtentyp-Bindungen, die `VoiceNote` nutzt; [N2.3](N2-querschnittskonzepte.md#n23-validierung) regelt, wie `metadata` an den schreibenden Grenzen geprüft wird; [N2.4](N2-querschnittskonzepte.md#n24-authentifizierung-und-session) und [N2.8](N2-querschnittskonzepte.md#n28-umgang-mit-geheimnissen) regeln `Operator` und `RecoveryToken`; [N2.5](N2-querschnittskonzepte.md#n25-fehlerbehandlung) regelt `errorMessage`; [N2.7](N2-querschnittskonzepte.md#n27-inhaltsbereinigung) regelt `processedBody`. |
| [N1](N1-nichtfunktional.md) | Zwei-Faktor-Authentifizierungsverfahren für `Operator` ([NFR-15a-01](N1-nichtfunktional.md)); Größengrenzen für Audio ([NFR-15a-03](N1-nichtfunktional.md)); Inhaltsbereinigung für `processedBody` und den versendeten Body ([NFR-15b-04](N1-nichtfunktional.md)); Gültigkeitsdauer des `RecoveryToken` ([NFR-15a-04](N1-nichtfunktional.md)). |
| [P1](P1-randbedingungen.md) | [CON-3a-04](P1-randbedingungen.md) *Einzelbenutzersystem* beschränkt `Operator` auf eine Instanz; [NG-03](P1-ziele-rahmenbedingungen.md) schließt den Lebenszyklus auf GitHub-Seite aus diesem Modell aus. |
| [P2](P2-architekturueberblick.md) | Benennt die Speicherbereiche (lokale Datenbank, Audioablage, GitHub), denen die beiden D1-Datenbestände entsprechen. |
| [E2](E2-glossar.md) | Definitionen für *Nachrichtentyp*, *Fine-grained PAT*, *Sprachnotiz*. |
