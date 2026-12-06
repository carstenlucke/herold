# D2 — Fachliche Datentypen

> **Status: Entwurf.** Abgeglichen mit den Entitätsattributen, die in [D1](D1-datenmodell.md) katalogisiert sind.

D2 katalogisiert die **nichttrivialen fachlichen Datentypen**, die in D1 als Attributtypen referenziert werden. Triviale Standardtypen — `Text`, `Integer`, `Boolean`, `Date`, `Email`, `URL`, `Timestamp`, `Markdown` — werden in ihrer üblichen Bedeutung verwendet und hier nicht katalogisiert. (`Date` bezeichnet ein Kalenderdatum ohne Uhrzeitanteil; `Timestamp` bezeichnet einen Zeitpunkt.)

Jeder Eintrag nennt den *Wertebereich*, die *Gleichheits- und Ordnungssemantik* und die *Umgangsregeln*, die ein Nutzer des Typs einhalten muss. Implementierungsentscheidungen (Spaltentypen, Kodierung, Bibliothek) sind nicht Gegenstand von D2 — sie gehören nach `docs/arch/` und in den Code.

Die Katalogeinträge sind alphabetisch aufgeführt; die Abschnittsnummerierung folgt dieser Reihenfolge.

---

## D2.1 Typkatalog

| Typ | Art | Definiert in |
|------|------|-----------|
| `Identifier` | Opaker, zeitlich sortierbarer Schlüssel | [§ D2.2](#d22-identifier) |
| `IssueStateDT` | Aufzählung | [§ D2.3](#d23-issuestatedt) |
| `MessageTypeDT` | Aufzählung der Nachrichtentypen | [§ D2.4](#d24-messagetypedt) |
| `NoteStatusDT` | Aufzählung | [§ D2.5](#d25-notestatusdt) |
| `OpaqueSecret` | Opaker Wert mit Sicherheitssemantik | [§ D2.6](#d26-opaquesecret) |
| `TypeSpecificData` | Datensatz mit festgelegter Struktur | [§ D2.7](#d27-typespecificdata) |

---

## D2.2 Identifier

Wird als Primärschlüsseltyp jeder Entität in [D1](D1-datenmodell.md) verwendet: `VoiceNote.id`, `Operator.id`, …

**Wertform.** Opaker Wert. Nutzer dürfen seine interne Form weder parsen noch strukturell vergleichen noch ihr eine Bedeutung beimessen.

**Erzeugung.** Wird in dem Moment erzeugt, in dem die zugehörige Entität angelegt wird; wird während der Lebensdauer der Entität nie neu vergeben und nach dem Löschen nie wiederverwendet.

**Gleichheit.** Byteweise Gleichheit; bei textueller Darstellung unter Beachtung der Groß-/Kleinschreibung.

**Ordnung.** Identifier sind *zeitlich sortierbar*: Von zwei Werten *a* und *b*, die zu verschiedenen Zeitpunkten erzeugt wurden, ist der später erzeugte größer. Die lexikografische Ordnung ist daher eine gültige Ordnung nach Erstellungszeit. Eine Erzeugung im selben Augenblick ist zulässig, die relative Ordnung solcher Werte ist jedoch nicht festgelegt.

**Querverweise.** Die Sortierbarkeit ist die Grundlage für die Sortierung nach Aktualität in UC-09 (*Sprachnotizen durchsehen*).

---

## D2.3 IssueStateDT

*(IssueStateDT = Datentyp für den Issue-Zustand.)* Spiegelt den Lebenszyklus-Zustand eines `GitHubIssue` ([D1.2](D1-datenmodell.md#githubissue)) bei GitHub wider. Aus Sicht von Herold nur lesbar — Herold ändert diesen Wert nicht (siehe P1-Nicht-Ziel [NG-03](P1-ziele-rahmenbedingungen.md) *Lokaler Ticket-Lebenszyklus*).

| Wert | Bedeutung |
|-------|---------|
| `open` | Das Issue ist bei GitHub derzeit offen. |
| `closed` | Das Issue wurde bei GitHub geschlossen. |

**Gleichheit und Ordnung.** Nur Gleichheit.

---

## D2.4 MessageTypeDT

*(MessageTypeDT = Datentyp für den Nachrichtentyp.)* Aufzählung der Nachrichtentyp-Kategorien, denen eine `VoiceNote` ([D1.1](D1-datenmodell.md#voicenote)) zugeordnet werden kann. Jeder Wert ist ein stabiler ASCII-Slug in Kleinbuchstaben.

| Wert | Bedeutung |
|-------|---------|
| `general` | Freie Notiz. |
| `youtube` | Notiz zu einem YouTube-Video. |
| `diary` | Tagebucheintrag, optional mit Datum. |
| `obsidian` | Notiz, die für einen Obsidian-Vault bestimmt ist. |
| `todo` | Aufgabe oder To-do, optional mit Frist. |

**Bindungen je Wert.** Jeder Wert von `MessageTypeDT` trägt drei Verhaltensbestandteile:

| Bindung | Quelle | Genutzt von |
|---------|--------|-------------|
| Slot-Bestand für `VoiceNote.metadata` | Spezifikation ([D2.7](#d27-typespecificdata)) | [UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen) (Aufnahmeformular), [UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten) (Validierung beim Speichern) |
| Generierungs-Prompt | Host-Konfiguration (Out-of-Band) | [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api) *Chat Completion API* |
| GitHub-Label | Host-Konfiguration (Out-of-Band) | [S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api) *Issues API* |

**Auflösungsregel.** Alle Nutzer beziehen diese Bindungen über diesen einen Katalog; Nachrichtentypen werden außerhalb davon nie fest kodiert. Unbekannte Kennungen werden an der Grenze abgewiesen, an der sie auftreten. Der konfigurierte Prompt und das Label sind für den Anwender über [UC-12](F2-anwendungsfaelle.md#uc-12--einstellungen-ansehen) sichtbar. Die übergreifende Strategie für typgesteuertes Verhalten ist in [N2](N2-querschnittskonzepte.md) *Typgesteuerte Konfiguration* dokumentiert.

**Gleichheit und Ordnung.** Nur Gleichheit.

**Erweiterbarkeit.** Diese Menge ist abgeschlossen; ein neuer Nachrichtentyp ist eine Spezifikationsänderung (Erweiterung der Aufzählung), begleitet von einem Konfigurationseintrag auf dem Host.

---

## D2.5 NoteStatusDT

*(NoteStatusDT = Datentyp für den Notizstatus.)* Hält die Position einer `VoiceNote` ([D1.1](D1-datenmodell.md#voicenote)) innerhalb der synchronen Pipeline aus Aufnehmen, Verarbeiten und Versenden fest.

| Wert | Bedeutung |
|-------|---------|
| `recorded` | Audio aufgenommen, wartet auf Verarbeitung. |
| `processed` | Strukturierter Inhalt generiert, wartet auf Durchsicht und Versand. |
| `sent` | An GitHub versendet; `VoiceNote.githubIssueNumber` und `VoiceNote.githubIssueUrl` sind befüllt. |

**Gleichheit und Ordnung.** Nur Gleichheit; die Werte sind nicht geordnet.

**Erreichbare Übergänge.** Die obige Menge ist abgeschlossen; neue Werte erfordern eine Spezifikationsänderung.

| Von        | Nach       | Auslöser                                                                 |
|------------|------------|--------------------------------------------------------------------------|
| (keiner)   | `recorded` | Absenden der Aufnahme ([UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen) Schritt 7). |
| `recorded` | `processed`| Erfolgreiche Transkription + Generierung des Inhalts ([UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten) Schritt 6). |
| `processed`| `sent`     | Erfolgreicher Versand an GitHub ([UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden) Schritt 5). |

Andere Übergänge sind nicht erreichbar; insbesondere gibt es keine Rückschritte und kein Überspringen von Zwischenzuständen. Der Status wird nie vorsorglich weitergeschaltet — jeder Übergang ist die Folge einer erfolgreichen Operation an der jeweiligen Grenze (Transkript + Inhalt befüllt für `processed`; Issue-Referenz befüllt für `sent`).

**Fehlerbehandlung (orthogonal zum Status).** Auslöser von Übergängen können fehlschlagen. Bei einem Fehler wird der Status **nicht weitergeschaltet**; stattdessen wird `VoiceNote.errorMessage` gemäß [NFR-12d-01](N1-nichtfunktional.md) *Synchrone Fehlerbehandlung* mit der Fehlerursache befüllt. Der Anwender kann es erneut versuchen, indem er denselben Anwendungsfall noch einmal ausführt; bei Erfolg wird `errorMessage` geleert und der dokumentierte Übergang findet statt. `errorMessage` ist daher ein orthogonales Fehlerkennzeichen an `VoiceNote`, kein eigener Zustand. Die übergreifende Strategie zur Fehlerbehandlung ist in [N2.5](N2-querschnittskonzepte.md#n25-fehlerbehandlung) dokumentiert.

![D2.5 NoteStatusDT — Zustandsdiagramm](diagrams-png/d2-notestatus-states.png)

---

## D2.6 OpaqueSecret

Eine Typkennzeichnung für Zugangsdaten bzw. geheimes Material (`Operator.apiKeyHash`, `Operator.totpSecret`, `RecoveryToken.token` sowie das in der Host-Konfiguration hinterlegte GitHub-Zugriffstoken).

**Umgangsregeln.**

- Werte werden nie in einer Oberfläche angezeigt. UC-12 *Einstellungen ansehen* zeigt das *Vorhandensein* eines `OpaqueSecret`, nie den Wert.
- Werte werden nie in ausgehenden API-Nutzdaten, Log-Zeilen, Fehlermeldungen oder Diagnoseausgaben zurückgegeben.
- Der Vergleich zur Prüfung erfolgt in konstanter Zeit.
- Ein einmal gespeicherter Wert ist ersetzbar, wird dem Anwender aber nie wieder ausgegeben. Wiederherstellungsabläufe ersetzen, statt offenzulegen.

**Gleichheit.** Gleichheit ist ausschließlich zur Prüfung definiert und wird in konstanter Zeit ermittelt. Eine direkte Gleichheit zweier `OpaqueSecret`-Werte außerhalb eines Prüfkontexts ist nicht definiert.

**Querverweise.** [N2.8](N2-querschnittskonzepte.md#n28-umgang-mit-geheimnissen), [NFR-15a-02](N1-nichtfunktional.md), [E2](E2-glossar.md) (*Fine-grained PAT*).

---

## D2.7 TypeSpecificData

Ein strukturierter Datensatz aus benannten, typisierten Slots, dessen **Slot-Bestand auf Spezifikationsebene je `MessageTypeDT` festgelegt ist** ([D2.4](#d24-messagetypedt)). Wird als Typ von `VoiceNote.metadata` ([D1.1](D1-datenmodell.md#voicenote)) verwendet.

**Strukturregeln.**

- Jeder für den gebundenen `MessageTypeDT` deklarierte Slot trägt einen Wert seines deklarierten Typs.
- Ein Slot ist *Pflicht*, [genau dann, wenn](E2-glossar.md#iff-genau-dann-wenn) er im Bestand so gekennzeichnet ist; *optionale* Slots dürfen fehlen.
- Über die für den gebundenen `MessageTypeDT` deklarierten Slots hinaus sind keine weiteren zulässig.

**Slot-Bestand je `MessageTypeDT`.** Die Slot-Typen sind triviale Standardtypen aus der Vorbemerkung von D2.

| `MessageTypeDT` | Slot | Typ | Pflicht | Bedeutung |
|-----------------|------|------|----------|---------|
| `general` | — | — | — | Keine Slots. |
| `youtube` | `youtubeUrl` | `URL` | ja | YouTube-Video, auf das sich die Notiz bezieht. |
| `diary` | `entryDate` | `Date` | nein | Kalenderdatum, dem der Eintrag zugeordnet ist; wird nach Möglichkeit durch [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api) aus dem Gesprochenen ermittelt. |
| `obsidian` | `vault` | `Text` | nein | Name des Ziel-Vaults in Obsidian; wird nach Möglichkeit durch [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api) aus dem Gesprochenen ermittelt. |
| `todo` | `deadline` | `Date` | nein | Fälligkeitsdatum der Aufgabe; wird nach Möglichkeit durch [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api) aus dem Gesprochenen ermittelt. |

Dieser Bestand ist abgeschlossen; das Hinzufügen oder Entfernen eines Slots ist eine Spezifikationsänderung. Übertragungs- und Speicherdarstellung des Datensatzes (Spaltentyp, Serialisierungsformat) sind Implementierungsthemen und werden hier nicht beschrieben.

**Validierungsregeln.**

- Strikt: Fehlende Pflicht-Slots, Slots, deren Wert nicht vom deklarierten Typ ist, und Slot-Namen, die für den gebundenen `MessageTypeDT` nicht deklariert sind, führen alle zum Scheitern.
- Die Audioaufnahme selbst wird hier über ihr Vorhandensein hinaus nicht validiert; Format- und Größenprüfungen an der Upload-Grenze regelt [NFR-15a-03](N1-nichtfunktional.md) *Validierung des Audio-Uploads*, und sie gelten für [S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api).
- Eine fehlgeschlagene Validierung zeigt dem Anwender die betroffenen Felder an; keine `VoiceNote` wird angelegt oder geändert, bevor die Eingabe akzeptiert ist.

**Zeitpunkt der Validierung.** Beim Absenden der Aufnahme ([UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen) Schritt 6) und beim Speichern einer Bearbeitung ([UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten) Schritt 4), in beiden Fällen gegen den obigen Slot-Bestand für den gebundenen `VoiceNote.type`. Die übergreifende Strategie zur Eingabevalidierung ist in [N2](N2-querschnittskonzepte.md) *Validierung* dokumentiert.

**Gleichheit.** Zwei Werte sind gleich, [genau dann, wenn](E2-glossar.md#iff-genau-dann-wenn) ihre deklarierten Slots gemäß der Gleichheit ihrer jeweiligen Slot-Typen gleiche Werte haben.

---

## D2.8 Notationskonventionen

Die folgenden Notationen für Multiplizität und Zusammensetzung werden in den Attributtabellen von D1 und D2 verwendet:

| Notation | Bedeutung |
|----------|---------|
| `T` | Genau ein Wert vom Typ `T`. |
| `T [0..1]` | Kein oder ein Wert. |
| `T [n..m]` | Zwischen *n* und *m* Werten. |
| `Set<T>` | Ungeordnete Sammlung von `T`, ohne Duplikate. |
| `List<T>` | Geordnete Sammlung von `T`. |

---

## D2.9 Querverweise

| Baustein | Bedeutung für D2 |
|-------|-----------------|
| [D1](D1-datenmodell.md) | Jeder Typ dieses Katalogs tritt in mindestens einer D1-Entität als Attributtyp auf. |
| [F2](F2-anwendungsfaelle.md) | Die Statusübergänge in [D2.5](#d25-notestatusdt) werden von [UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen), [UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten), [UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden) ausgelöst; der Slot-Bestand in [D2.7](#d27-typespecificdata) wird in [UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen) und [UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten) validiert. |
| [S1](S1-nachbarsysteme.md) | Die Bindungen je `MessageTypeDT` steuern [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api) (Prompt) und [S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api) (Label). |
| [N1](N1-nichtfunktional.md) | Die Umgangsregeln für `OpaqueSecret` werden durch nichtfunktionale Anforderungen zur Inhaltsbereinigung und Ratenbegrenzung bekräftigt; die Fehlerbehandlung in [D2.5](#d25-notestatusdt) verweist auf [NFR-12d-01](N1-nichtfunktional.md). |
| [N2](N2-querschnittskonzepte.md) | [N2.2](N2-querschnittskonzepte.md#n22-typgesteuerte-konfiguration) setzt die Auflösungsregel aus [D2.4](#d24-messagetypedt) um; [N2.3](N2-querschnittskonzepte.md#n23-validierung) setzt die Regeln aus [D2.7](#d27-typespecificdata) um; [N2.5](N2-querschnittskonzepte.md#n25-fehlerbehandlung) bildet den Rahmen für die Fehlerbehandlung in [D2.5](#d25-notestatusdt); [N2.8](N2-querschnittskonzepte.md#n28-umgang-mit-geheimnissen) bildet den Rahmen für die Umgangsregeln in [D2.6](#d26-opaquesecret). |
| [E2](E2-glossar.md) | Glossareinträge zu *Fine-grained PAT* und *Nachrichtentyp*. |
