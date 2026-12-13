# E2 — Glossar

Definition der fachlichen und technischen Begriffe, die in der gesamten Herold-Spezifikation verwendet werden. Alphabetisch nach dem deutschen Begriff geordnet; wo sinnvoll, steht der englische Begriff in Klammern. Querverweise zeigen auf andere Glossareinträge oder auf den jeweiligen Spezifikationsbaustein.

---

### ADR — Architecture Decision Record

Ein kurzes Dokument, das eine einzelne Architekturentscheidung festhält: Kontext, Optionen, gewählte Option und Begründung. Die ADRs von Herold liegen in [`docs/arch/`](../arch/) (Kapitel 9). Die Spezifikation hängt nicht von einzelnen ADRs ab; sie verweist lediglich auf die Architekturdokumentation als den Ort, an dem Entwurfsentscheidungen festgehalten werden.

### Anwender (Operator)

Der einzige menschliche Benutzer von Herold. Es gibt genau ein Anwenderkonto; Mehrbenutzerbetrieb liegt außerhalb des Umfangs.

### Bereinigung des Issue-Inhalts (Issue Content Sanitization)

Die Integritätsanforderung [NFR-15b-04](N1-nichtfunktional.md) an den Body des versendeten Issues: Aktives Markup wird unschädlich gemacht, nicht vertrauenswürdiger (vom Anwender stammender) Inhalt wird sichtbar von der durch die Anwendung erzeugten Struktur abgegrenzt, und Material aus dem Prompt-Engineering wird ausgeschlossen. Das Unschädlichmachen des Markups ist Aufgabe der Anwendungsfunktion [AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung) *Markdown-Bereinigung*; die Abgrenzung ist Teil der Zusammenstellung des Issues ([N2.7](N2-querschnittskonzepte.md#n27-inhaltsbereinigung)). Zweck ist es, Versuche einer Prompt Injection zu neutralisieren, bevor sie in den Kontext eines lokalen KI-Agenten gelangen, der das Issue später liest.

### CRUD

Create, Read, Update, Delete — die vier grundlegenden Operationen auf persistenten Daten (Anlegen, Lesen, Ändern, Löschen).

### Dispatcher

Die Rolle von Herold im Systemkontext (etwa: Vermittler, Weiterleiter): Herold nimmt Spracheingaben auf und *versendet* sie als GitHub Issue. Den Lebenszyklus des entstehenden Tickets verantwortet Herold nicht.

### Fine-grained PAT

Ein GitHub Personal Access Token, das auf ein einzelnes Repository und einen minimalen Berechtigungssatz (`Issues: Read & Write`) beschränkt ist. Herold verwendet es zum Anlegen von Issues; gegenüber klassischen PATs wird es wegen des Zugriffs nach dem Prinzip der minimalen Rechte bevorzugt.

### GitHub Issue

Das externe Artefakt, das die Pipeline von Herold erzeugt. Die einzige Ticket-Ablage; Herold überträgt per Einweg-Push und liest nie zurück. Siehe [CON-3c-02](P1-randbedingungen.md#con-3c-02-github-issues-api).

### Herold

Dieses Projekt. Ein Dispatcher für einen einzelnen Benutzer, der Sprache in Issues überführt, mit schlanker Browser-Oberfläche; die konkrete Plattform ist eine Architekturfrage.

### iff (genau dann, wenn)

Mathematische Kurzform für *if and only if* — „genau dann, wenn“, eine Äquivalenz (Bikonditional). „*A* iff *B*“ bedeutet: *A* impliziert *B*, und *B* impliziert *A*. Wird in D2 verwendet, um Bedingungen für das Vorhandensein von Slots anzugeben (z. B. „ein Slot ist erforderlich genau dann, wenn er als erforderlich markiert ist“), damit die Regel symmetrisch ist: Die Eigenschaft gilt in genau diesen Fällen, nicht bloß unter anderem in diesen Fällen.

### Markdown

Leichtgewichtige Auszeichnungssprache, die mit Formatierung in reinem Text arbeitet (`# Heading`, `**bold**`, `- list`). Der generierte Body einer Sprachnotiz (`VoiceNote.processedBody`) ist stets Markdown-formatiert, passend zum nativen Format von GitHub Issues.

### Nachrichtentyp (Message Type)

Eine Kategorie von Sprachnotizen. Die Menge der Kategorien legt die Spezifikation als Aufzählung `MessageTypeDT` fest (siehe [D2.4](D2-datentypen.md#d24-messagetypedt)): `general`, `youtube`, `diary`, `obsidian`, `todo`. Auch der Bestand an Metadaten-Slots je Kategorie ist auf Spezifikationsebene festgelegt (siehe [D2.7](D2-datentypen.md#d27-typespecificdata)). Für jeden Wert konfiguriert der Host die lesbare Bezeichnung, das Icon, das GitHub-Label und den Vorverarbeitungs-Prompt; eine neue Kategorie erfordert sowohl eine Erweiterung der Spezifikation (neuer Aufzählungswert, neue Slot-Zeile) als auch einen entsprechenden Eintrag in der Host-Konfiguration.

### Notizstatus (Note Status)

Der Lebenszykluszustand einer Sprachnotiz. Werte: `recorded`, `processed`, `sent`. Die drei Zustände genügen, weil jeder Schritt abgeschlossen wird, während der Anwender wartet (keine Zwischenzustände); Fehlschläge werden im orthogonalen Kennzeichen `errorMessage` festgehalten statt als eigener Zustand (siehe [D2.5](D2-datentypen.md#d25-notestatusdt)).

### Out-of-Band

Außerhalb der regulären Nutzung der Anwendung über den Browser. Eine Out-of-Band-Aktion nutzt einen separaten Kanal — direkten Zugriff auf die Dateiablage oder die Shell des Hosts oder eine von Hand bearbeitete Host-Konfiguration — statt der Browser-Oberfläche. Das Gegenteil ist *In-Band*: über die Anwendung selbst. Der Begriff stammt aus der Telekommunikation, wo In-Band-Signalisierung den Kanal mit den Nutzdaten teilt und Out-of-Band-Signalisierung einen separaten Kanal verwendet. Herold nutzt Out-of-Band-Kanäle für die Host-Konfiguration (Prompt, Label, Icon und GitHub-Label je Typ), das Ablegen von Zugangsdaten und den Wiederherstellungsablauf (UC-03).

### Pipeline

Der dreistufige Ablauf `Record → Process → Send` (Aufnehmen → Verarbeiten → Versenden). Jeder Schritt wird abgeschlossen, während der Anwender wartet; siehe [NFR-12a-01](N1-nichtfunktional.md).

### Prompt Injection

Eine Angriffsklasse, bei der nicht vertrauenswürdige Eingaben Anweisungen enthalten, die ein nachgelagertes LLM beeinflussen sollen (hier: einen lokalen Agenten, der das GitHub Issue liest). Abgewehrt durch die Bereinigung des Issue-Inhalts (NFR-15b-04).

### Shared Hosting

Die Produktionsumgebung. Bietet HTTPS am öffentlichen Web-Zugang, einen Out-of-Band-Schreibkanal in die Dateiablage des Hosts und optional einen eingeschränkten Shell-Zugang für einmalige Wartungsarbeiten. Keine Container-Laufzeitumgebung, kein Scheduler, keine langlaufenden Prozesse. Siehe [CON-3b-01](P1-randbedingungen.md#con-3b-01-shared-hosting-produktion).

### Sprachnotiz (Voice Note)

Die zentrale Entität der Domäne (D1.1 `VoiceNote`). Eine Sprachnotiz bündelt das aufgenommene Audio, ihren Nachrichtentyp, typspezifische Zusatzfelder, das Transkript, den generierten Titel und Body, den Status und — nach dem Versand — die Referenz auf das bei GitHub angelegte Issue.

### Synchrone Verarbeitung (Synchronous Processing)

Strategie, bei der Whisper, Chat Completion und der Push an GitHub jeweils abgeschlossen werden, während der Anwender auf das Ergebnis wartet, statt in eine Hintergrundverarbeitung verschoben zu werden. Siehe [NFR-12a-01](N1-nichtfunktional.md).

### TOTP

Time-based One-Time Password, zeitbasiertes Einmalpasswort ([RFC 6238](https://datatracker.ietf.org/doc/html/rfc6238)). Ein 6-stelliger Code, den eine Authenticator-App (z. B. Google Authenticator) erzeugt und der 30 Sekunden gültig ist. Dient als zweiter Faktor bei der Browser-Anmeldung von Herold.

### Whisper

Das Sprache-zu-Text-Modell von OpenAI. Herold nutzt es, um Sprachnotizen in Text zu transkribieren; der konkrete Client ist eine Architekturfrage.

### Wiederherstellung (Recovery)

Der in UC-03 spezifizierte Notfallablauf (Break-Glass). Out-of-Band legt der Anwender ein einzelnes `RecoveryToken` (D1) in der lokalen Dateiablage ab; anschließend löst er das Token über den Browser ein, was atomar `Operator.apiKeyHash` austauscht und das gebundene TOTP löst. Privilegierter Shell-Zugang ist nicht erforderlich.
