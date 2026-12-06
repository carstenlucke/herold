# 3 Kontextabgrenzung

[Kapitel 2](A02-randbedingungen.md) hat die *Randbedingungen* aufgezählt, an die die Architektur gebunden ist; Kapitel 3 ordnet das System in seine Umgebung ein. Es beantwortet nacheinander zwei Fragen:

- **Fachlicher Kontext** — mit *wem* oder *was* tauscht Herold Informationen aus, und was *bedeuten* diese Informationen?
- **Technischer Kontext** — *wie* (über welche Kanäle, mit welchen Protokollen und Zugangsdaten) wird jeder dieser Austausche abgewickelt?

Der fachliche Kontext ist bereits implementierungsfrei im Spezifikationsbaustein [`P2 — Architekturüberblick`](../spec/P2-architekturueberblick.md) festgelegt und in [`S1 — Nachbarsysteme`](../spec/S1-nachbarsysteme.md) ausgearbeitet. Dieses Kapitel gibt das Ergebnis wieder und ergänzt die technischen Bindungen, die die Spezifikation bewusst auslässt.

---

## 3.1 Fachlicher Kontext

Der fachliche Systemkontext ist auf Spezifikationsebene maßgeblich festgelegt. Zur Orientierung hier wiedergegeben:

![Systemkontext — Herold](../spec/diagrams-png/p2-system-context.png)

*Quelle: [`../spec/diagrams/p2-system-context.plantuml`](../spec/diagrams/p2-system-context.plantuml).*

Bestandsaufnahme (maßgeblich in [`P2.2`](../spec/P2-architekturueberblick.md#p22-nachbarsysteme); detaillierte Schnittstellenverträge in [`S1`](../spec/S1-nachbarsysteme.md)):

| Nachbar | Eingehende / ausgehende Informationen | Fachliches Ereignis |
|-----------|------------------------------|----------------|
| **Browser des Anwenders** (NB-01) | Sprachaufnahme, Auswahl des Nachrichtentyps, optionale Metadaten, Bearbeitungen | Anwender nimmt eine Sprachnotiz auf, prüft sie und versendet sie |
| **OpenAI Whisper API** (NB-02) | Audio → Transkripttext | Anwender löst `Process` für eine aufgenommene Notiz aus |
| **OpenAI Chat Completion API** (NB-03) | Prompt + Transkript → Titel, Markdown-Body, optionale Zusatzfelder | Anwender löst `Process` für eine aufgenommene Notiz aus |
| **GitHub Issues API** (NB-04) | Titel, bereinigter Body, genau ein Typ-Label → Issue-Nummer + URL | Anwender löst `Send` für eine verarbeitete Notiz aus |
| **Lokale KI-Agenten** (NB-05) | Lesen, kommentieren, schließen, ggf. weitere Issues anlegen — *auf GitHub* | Indirekt; außerhalb des Request-Pfads von Herold |

Herold hat **keine** weiteren Nachbarn. Es gibt kein E-Mail-Gateway, keinen Scheduler, kein Monitoring-Backend, kein gleichrangiges Unternehmenssystem und keine API für Agenten.

---

## 3.2 Technischer Kontext

Dieselben fünf Nachbarn, abgebildet auf die konkreten Kanäle, über die Herold mit jedem von ihnen kommuniziert. An dieser Grenze gelten folgende architektonische Festlegungen:

1. **Jeder ausgehende Kanal endet auf dem Server.** Zugangsdaten Dritter gelangen nie in den Browser ([NFR-15b-01](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen)).
2. **Jeder eingehende Kanal endet im selben Apache/PHP-Prozess.** Es gibt keinen separaten Eingang für Agenten — sie sind nur indirekt über GitHub angebunden ([ADR-003](A09-architekturentscheidungen.md#adr-003-github-issues-als-einzige-ticket-ablage)).
3. **Jeder ausgehende Kanal blockiert den HTTP-Request des Anwenders.** Keine Queue, kein zeitgesteuerter Wiederholungsversuch, kein Hintergrund-Worker ([ADR-002](A09-architekturentscheidungen.md#adr-002-parität-von-entwicklung-und-produktion----apache--synchrone-verarbeitung)).

![Technischer Kontext — Herold](diagrams-png/a03-technical-context.png)

*Quelle: [`diagrams/a03-technical-context.plantuml`](diagrams/a03-technical-context.plantuml).*

| Kanal | Transport | Nutzdaten | Authentifizierung |
|---------|-----------|---------|----------------|
| Anwender → Herold *(App-Shell / Seiten)* | HTTPS, vom Hosting-Anbieter bereitgestellt | Inertia.js-Seitennutzdaten (JSON-über-HTML-Hydration) | Laravel-Session-Cookie, gesetzt nach Prüfung von API-Schlüssel + TOTP ([ADR-010](A09-architekturentscheidungen.md#adr-010-selbst-implementiertes-totp-statt-einer-bibliothek)) |
| Anwender → Herold *(Audio-Upload)* | HTTPS, `multipart/form-data` | Vom Browser codierter Audio-Blob aus `MediaRecorder` | Dieselbe Session wie oben; Nutzdaten validiert gemäß [NFR-15a-03](../spec/N1-nichtfunktional.md#15a-zugriffsanforderungen) |
| Herold → OpenAI Whisper *(NB-02)* | HTTPS, `multipart/form-data` | Audio-Bytes + Modellkennung (im Adapter fest codiert — Risiko [R-07](A11-risiken-und-technische-schulden.md#111-risiken)) | OpenAI-API-Schlüssel aus der ausschließlich serverseitigen Umgebung |
| Herold → OpenAI Chat *(NB-03)* | HTTPS, `application/json` | Typspezifischer Vorverarbeitungs-Prompt + Transkript; optionales Schema der Zusatzfelder | OpenAI-API-Schlüssel (dieselben Zugangsdaten wie NB-02) |
| Herold → GitHub Issues *(NB-04)* | HTTPS, `application/json` | Titel, bereinigter Markdown-Body, genau ein Typ-Label | Fine-grained GitHub PAT (`Issues: Read & Write`), ausschließlich serverseitig |
| Lokale KI-Agenten → GitHub | `gh` CLI / GitHub REST | Issues lesen, kommentieren, schließen, ggf. neue Issues anlegen | Eigene GitHub-Zugangsdaten des Agenten — **kein** Kanal von Herold |

### 3.2.1 Invarianten auf Kanalebene

Für NB-02, NB-03 und NB-04 gilt gleichermaßen — unabhängig davon, welcher Anwendungsfall den Kanal öffnet:

- **Synchron und blockierend** gemäß [NFR-12a-01](../spec/N1-nichtfunktional.md#12a-anforderungen-an-geschwindigkeit-und-latenz). Die Pipeline wartet auf jede Antwort.
- **Kein Statuswechsel bei Fehlern.** Ein fehlgeschlagener Aufruf lässt `voice_notes.status` unverändert und befüllt `error_message`; der Anwender wiederholt den Schritt ausdrücklich. Strategie: [N2.5](../spec/N2-querschnittskonzepte.md#n25-fehlerbehandlung).
- **Zugangsdaten nur auf dem Server.** Jeder ausgehende Aufruf trägt ein vom Host bereitgestelltes Geheimnis aus der Serverumgebung, das nie über den Browser läuft. Strategie: [N2.8](../spec/N2-querschnittskonzepte.md#n28-umgang-mit-geheimnissen).
- **Geschwärzt in Logs.** Kein Log-Eintrag, der die Anwendung verlässt, enthält einen API-Schlüssel, ein PAT, einen Session-Wert, das TOTP-Geheimnis des Anwenders oder vom Anwender stammende Inhalte. Strategie: [N2.6](../spec/N2-querschnittskonzepte.md#n26-logging).
- **Anbieterportabilität.** Transkription (NB-02) und Generierung (NB-03) sind jeweils hinter einer eigenen Integrations-Nahtstelle isoliert, sodass ein Anbieterwechsel eine lokale Änderung bleibt. Getrieben durch [NFR-14c-01](../spec/N1-nichtfunktional.md#14c-anforderungen-an-die-anpassbarkeit) und das Qualitätsziel [QG-04](A01-einfuehrung-und-ziele.md#12-qualitätsziele).

Die interne Persistenz (SQLite, Audio-Dateiablage) bleibt auf dieser Ebene bewusst innerhalb der Blackbox Herold. Sie wird in [Kapitel 7 — Verteilungssicht](A07-verteilungssicht.md) beschrieben und prägt den Datenlebenszyklus, den [Kapitel 8 — Querschnittliche Konzepte](A08-querschnittliche-konzepte.md) behandelt.
