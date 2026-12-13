# P1 — Ziele und Rahmenbedingungen

Grundlegender Baustein der Herold-Spezifikation nach Siedersleben. Er beantwortet: Warum wird das System gebaut, für wen ist es gedacht, und welche Randbedingungen stecken den Lösungsraum ab?

---

## P1.1 Auftrag

Herold ist ein Einzelbenutzer-Dispatcher, der Sprachnotizen in Issues überführt. Der Benutzer nimmt im Browser eine Sprachnotiz auf; das System transkribiert sie, leitet daraus strukturierten Inhalt ab und legt das Ergebnis per Push als GitHub Issue in einem privaten Repository ab. Lokale KI-Coding-Agenten (z. B. Claude Code, OpenCode) lesen die Issues über die nativen Schnittstellen von GitHub und arbeiten sie ab.

Herold nimmt den kognitiven Aufwand ab, sauber formulierte Tickets einzutippen — sei es abseits der Tastatur (beim Gehen, beim Fahren) oder am Schreibtisch, wo eine gesprochene Notiz schneller ist, als strukturiertes Markdown von Hand zu verfassen.

---

## P1.2 Geschäftsziele

| ID | Ziel |
|----|------|
| G-01 | Eine Aufgabenabsicht in dem Moment festhalten, in dem sie entsteht — Sprechen statt Tippen. |
| G-02 | Rohe Sprache ohne manuelles Umformatieren in ein strukturiertes, für Agenten lesbares Ticket überführen. |
| G-03 | Den Betriebsaufwand nahe null halten (läuft auf dem vorhandenen Shared Hosting, keine zusätzlichen Dienste zu betreiben). |
| G-04 | Offen bleiben für weitere Nachrichtentypen (allgemein, YouTube, Tagebuch, …), und zwar allein über Konfiguration. |
| G-05 | Vorhandene Agenten-Infrastruktur nutzen (GitHub Issues, die Agenten bereits nativ lesen) statt einer eigenen Agentenschnittstelle. |

---

## P1.3 Stakeholder und Benutzer

| Rolle | Beschreibung | Interaktion mit Herold |
|------|-------------|-------------------------|
| **Anwender** | Einziger menschlicher Benutzer. Besitzt und betreibt das System. | Nimmt Notizen über die Browser-Oberfläche auf, sieht sie durch, bearbeitet und versendet sie. |
| **Lokale KI-Agenten** | Claude Code, OpenCode usw. | Keine direkte Interaktion. Lesen Tickets aus GitHub. |
| **Hosting-Anbieter** | Betreiber des Shared Hostings. | Stellt die Laufzeitumgebung gemäß [CON-3b-01](P1-randbedingungen.md#con-3b-01-shared-hosting-produktion) bereit: HTTPS am öffentlichen Web-Zugang, einen Out-of-Band-Schreibkanal in die Dateiablage des Hosts und optional einen eingeschränkten Shell-Zugang. |
| **Externe Dienste** | OpenAI, GitHub. | Werden genutzt, während eine Notiz verarbeitet oder versendet wird; der Anwender wartet auf das Ergebnis. |

Mehrbenutzerbetrieb liegt ausdrücklich außerhalb des Umfangs (siehe [CON-3a-04](P1-randbedingungen.md#con-3a-04-einzelbenutzersystem)).

---

## P1.4 Umfang

### Im Umfang

- Browser-Oberfläche zum Aufnehmen, Durchsehen, Bearbeiten und Versenden von Sprachnotizen.
- Verarbeitung auf Anforderung des Anwenders (Transkription → Generierung von Inhalten) und Versand an GitHub, jeweils abgeschlossen, während der Anwender wartet.
- Konfigurationsgesteuerte Nachrichtentypen mit typspezifischen Prompts und Metadaten.
- Einzelbenutzer-Authentifizierung (API-Schlüssel + TOTP) mit Wiederherstellung über Out-of-Band-Zugriff auf den Host.
- Einweg-Push zu GitHub Issues — kein Zurücklesen, keine Synchronisation.

### Außerhalb des Umfangs

| ID | Nicht-Ziel | Begründung |
|----|----------|-----------|
| NG-01 | Mehrbenutzerkonten, Rollen, Berechtigungen | Persönliches Werkzeug für einen einzigen Anwender. |
| NG-02 | Agenten-Steuerungs-API, Agentengedächtnis, Onboarding von Agenten | Agenten nutzen GitHub nativ (siehe [CON-3c-03](P1-randbedingungen.md#con-3c-03-lokale-ki-agenten-claude-code-opencode-)). |
| NG-03 | Lokaler Ticket-Lebenszyklus (Statusabgleich, Kommentare, Schließen) | GitHub ist die einzige Ticket-Ablage (siehe [CON-3c-02](P1-randbedingungen.md#con-3c-02-github-issues-api)). |
| NG-04 | Asynchrone Verarbeitung (verzögerte oder zeitgesteuerte Verarbeitung im Hintergrund) | Sprachnotizen sind kurz genug, um verarbeitet zu werden, während der Anwender wartet; Shared Hosting bietet keine zeitgesteuerte oder langlaufende Verarbeitung (siehe [CON-3b-01](P1-randbedingungen.md#con-3b-01-shared-hosting-produktion)). |
| NG-05 | Offline-Nutzung, Installation als eigenständige App | Konnektivität wird vorausgesetzt; der Mehraufwand ist nicht gerechtfertigt. |
| NG-06 | Native Mobile-Apps | Eine responsive Web-Oberfläche für Smartphone und Desktop genügt. |
| NG-07 | Berichte, Exporte, Druckausgabe | Kein Anwendungsfall für Berichte. |
| NG-08 | Migration von Altdaten | Greenfield-Projekt. |
| NG-09 | Lange Audioaufnahmen (Besprechungen, Vorlesungen, Podcasts) | Herold versendet Sprachnotizen, die eine Aufgabenabsicht im Moment festhalten. Die Transkription langer Aufnahmen ist ein anderes Problemfeld und ließe sich nicht verarbeiten, während der Anwender wartet (siehe [NFR-12a-01](N1-nichtfunktional.md)). |

---

## P1.5 Randbedingungen

Die ausführlichen Randbedingungen mit Begründung stehen als Anhang in [`P1-randbedingungen.md`](P1-randbedingungen.md), gegliedert nach Volere-Abschnitt 3 (Vorgegebene Randbedingungen). Der Anhang ist die maßgebliche Quelle; dieser Abschnitt ist ein Verzeichnis.

| ID | Randbedingung |
|----|------------|
| CON-3a-03 | Ressourcenschonende Datenbank — kein separater Server, minimaler Betriebsaufwand |
| CON-3a-04 | Einzelbenutzersystem |
| CON-3b-01 | Shared Hosting (Produktion) — Apache + PHP als einzige Laufzeitumgebung; keine Container-Laufzeitumgebung, kein Scheduler, keine Build-Toolchain, Deployment über Out-of-Band-Zugriff auf die Dateiablage |
| CON-3c-01 | OpenAI-APIs (Whisper für die Transkription, Chat Completion für die Textgenerierung), isoliert hinter einer einzigen Integrationsgrenze |
| CON-3c-02 | GitHub Issues API (fine-grained PAT) |
| CON-3c-03 | Lokale KI-Agenten beziehen Tickets ausschließlich über GitHub |
| CON-3e-01 | Mobil und Desktop gleichermaßen unterstützt |
| CON-3g-01 | Vorhandenes Hosting (kein Budget für eigene Infrastruktur) |
| CON-3g-02 | OpenAI-API-Kosten ohne Steuerung (geringes Volumen eines einzelnen Benutzers) |

Die serverseitige Sprache ist durch den Host festgelegt (CON-3b-01). Technologieentscheidungen innerhalb dieser Laufzeitumgebung (Framework, UI-Stack, Datenbankprodukt, Build-Toolchain, Werkzeuge für die lokale Entwicklung, Versionen der Abhängigkeiten) sind *Entwurfsentscheidungen* und gehören nach [`docs/arch/`](../arch/); architektonisch bedeutsame Entscheidungen und ihre Begründung sind in [Kapitel 9 — Architekturentscheidungen](../arch/A09-architekturentscheidungen.md) festgehalten.

---

## P1.6 Erfolgskriterien

| ID | Kriterium |
|----|-----------|
| SC-01 | Eine im Browser aufgenommene Sprachnotiz führt zu einem wohlgeformten GitHub Issue mit Typ-Label, Titel und Markdown-Body — ohne manuelles Umformatieren. |
| SC-02 | Die Ende-zu-Ende-Latenz (Aufnahme → Issue angelegt) wird von den externen APIs bestimmt (typischerweise wenige Sekunden für kurze Notizen, ~10–15 s für Notizen bis ~2 Minuten); Herold fügt keine zusätzliche Wartezeit hinzu. |
| SC-03 | Ein neuer Nachrichtentyp erfordert nur einen Konfigurationseintrag und einen Prompt — keine Änderung an der Software oder an der Struktur der gespeicherten Daten. |
| SC-05 | Der Verlust von API-Schlüssel oder TOTP-Geheimnis lässt sich ohne Unterstützung des Anbieters beheben, allein mit dem Out-of-Band-Zugriff des Anwenders auf den Host und dem Wiederherstellungsablauf. |

Das frühere Kriterium SC-04 (gleiches Laufzeitverhalten in Entwicklung und Produktion) wurde aufgegeben: Es ist ein Entwurfsziel, das in den Architekturentscheidungen festgehalten ist, kein Erfolgskriterium des Produkts. Seine Kennung wird nicht wiederverwendet.

---

## P1.7 Annahmen

| ID | Annahme |
|----|------------|
| AS-01 | Der Anwender hat ein GitHub-Konto und kann ein fine-grained PAT für ein privates Repository ausstellen. |
| AS-02 | Der Anwender hat einen OpenAI-API-Schlüssel mit Zugriff auf Whisper und ein Chat-Modell. |
| AS-03 | Der Hosting-Anbieter liefert HTTPS aus — Voraussetzung für die Audioaufnahme im Browser, die UC-05 nutzt. |
| AS-04 | Sprachnotizen sind kurz genug, um innerhalb der Größengrenze von OpenAI für Audio zu bleiben (≤ 25 MB pro Aufnahme). |
| AS-05 | Die Hosting-Umgebung lässt einen einzelnen Verarbeitungs- oder Versandschritt innerhalb des Latenzbudgets von [NFR-12a-01](N1-nichtfunktional.md) (bis zu ~30 s) vollständig durchlaufen. |

---

## P1.8 Risiken

| ID | Risiko | Gegenmaßnahme |
|----|------|------------|
| R-01 | Ein Ausfall oder eine Ratenbegrenzung der OpenAI-API blockiert die gesamte Pipeline. | Der Status rückt nicht weiter; der Fehler wird an der Notiz festgehalten; der Anwender wiederholt den Vorgang (siehe [NFR-12d-01](N1-nichtfunktional.md)). Keine stillen Fehler. |
| R-02 | Ein Ausfall der GitHub-API verhindert den Versand. | Die Notiz bleibt im Status `processed`; der Anwender wiederholt den Versand. |
| R-03 | Die Hosting-Umgebung bricht einen Verarbeitungs- oder Versandschritt mittendrin ab. | Die Notiz und ihre Aufnahme bleiben erhalten, und der Anwender kann den Vorgang wiederholen. Erfolgt der Abbruch, nachdem das Issue angelegt, aber bevor die Notiz als versendet markiert wurde, erzeugt eine Wiederholung ein doppeltes Issue; das System nimmt nicht an, dass das Issue angelegt wurde ([UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden)), und dieses Restrisiko wird akzeptiert. |
| R-04 | Prompt-Injection-Inhalte in Transkripten gelangen in den Kontext von Agenten. | Inhalte von Sprachnotizen gelten als nicht vertrauenswürdig: Aktives Markup wird entfernt, bevor Inhalte gespeichert oder versendet werden, und im Issue sind vom Anwender stammende Inhalte sichtbar von der durch die Anwendung erzeugten Struktur abgegrenzt ([AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung), [NFR-15b-04](N1-nichtfunktional.md)). |
| R-05 | Der Verlust von API-Schlüssel oder TOTP sperrt den Anwender aus. | Out-of-Band-Wiederherstellungsablauf mit einem einmal verwendbaren Wiederherstellungs-Token ([UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen); siehe auch [NFR-14a-02](N1-nichtfunktional.md)). |
