# 5 Bausteinsicht

Die Bausteinsicht verfeinert das System von oben nach unten und wechselt dabei je Verfeinerungsebene zwischen Blackboxes und Whiteboxes (Starke/Hruschka, *SW-Arch kompakt*, Kap. 5):

- **Ebene 0** ist die Kontextsicht aus [Kapitel 3](A03-kontextabgrenzung.md) — Herold als eine Blackbox unter seinen Nachbarn.
- **Ebene 1** ([§ 5.1](#51-whitebox-gesamtsystem)) öffnet diese Blackbox: die Whitebox *Herold* und, als [§ 5.1.1](#511-blackbox-browser-oberfläche)–[§ 5.1.6](#516-blackbox-log-schwärzung), die Blackbox-Beschreibungen ihrer sechs lokalen Bausteine.
- **Ebene 2** ([§ 5.2](#52-ebene-2)) öffnet vier dieser sechs Bausteine als Whiteboxes, jede mit eigenem Diagramm; die enthaltenen Elemente erscheinen dort als Blackboxes.
- **Ebene 3** ([§ 5.3](#53-ebene-3)) öffnet eine Blackbox der Ebene 2 — `AIService` —, deren innere Nahtstellenstruktur eine eigene Architekturentscheidung trägt.

Jeder Baustein entspricht einem konkreten Verzeichnis, einer Klasse, einer Datei oder einer Methode im Quellbaum; nichts davon ist bloß angestrebt. Die Verfeinerung ist bewusst asymmetrisch: Ein Zweig endet, sobald eine weitere Zerlegung nur noch den Code wiederholen würde (Begründungen jeweils am Ende jeder Ebene).

**Beschreibungsvorlagen.** Die Bausteine werden mit den Vorlagen von Starke/Hruschka beschrieben (*SW-Arch kompakt*, S. 35 Blackbox, S. 39 Whitebox); sie sind die ausführlichere Variante der Felder, die [arc42 v8](https://docs.arc42.org/section-5/) an dieser Stelle verlangt:

| Vorlage | Zeilen |
|----------|------|
| **Blackbox** (§§ 5.1.1–5.1.6) | Zweck/Verantwortlichkeit · Bereitgestellte Schnittstelle(n) · Benötigte Schnittstelle(n) · Qualitäts-/Leistungsmerkmale · Abhängigkeiten · Code-Artefakte · Erfüllte Anforderungen · Variabilität · Tests · Offene Punkte · Verfeinert in |
| **Whitebox** (§ 5.1, §§ 5.2.1–5.2.4, § 5.3.1) | Whitebox zu · Übersichtsdiagramm · Lokale Bausteine · Lokale Beziehungen und Abhängigkeiten · Entwurfsentscheidungen · Verworfene Entwurfsalternativen · Verweise · Offene Punkte |

Drei Abweichungen, alle beabsichtigt: Die beiden listenwertigen Whitebox-Zeilen werden als eigene Tabellen unterhalb der Vorlagentabelle dargestellt; die lokalen Blackboxes der Ebenen 2 und 3 verwenden die tabellarische Kurzform, die beide Quellen zulassen, weil eine vollständige Vorlage pro Datei nur den Code wiederholen würde; *Verfeinert in* ist als Navigationszeile ergänzt. Übergreifende Entscheidungen bleiben in [Kapitel 9](A09-architekturentscheidungen.md) und werden referenziert, nicht wiederholt (Buch, S. 40).

Die folgende Abbildung zeigt die vollständige Zerlegung auf einen Blick — das Verfeinerungsschema des Buches, angewandt auf Herold. Graue Ordner sind Blackboxes, umrahmte Pakete die Whiteboxes, die sie öffnen, und jede gestrichelte Kante *verfeinert* verbindet eine Blackbox auf Ebene *n* mit ihrer Whitebox auf Ebene *n + 1*:

![Bausteinsicht — Zerlegungsübersicht](diagrams-png/a05-decomposition-overview.png)

*Quelle: [`diagrams/a05-decomposition-overview.plantuml`](diagrams/a05-decomposition-overview.plantuml). Diese Übersicht zeigt nur die Struktur; die Beziehungen innerhalb jeder Whitebox sind in den Diagrammen der einzelnen Whiteboxes in [§ 5.1](#51-whitebox-gesamtsystem)–[§ 5.3](#53-ebene-3) dargestellt.*

---

## 5.1 Whitebox Gesamtsystem

![Bausteinsicht — Ebene 1](diagrams-png/a05-building-blocks.png)

| Whitebox | Inhalt |
|----------|---------|
| **Whitebox zu** | **Herold** — die Blackbox der Ebene 0 aus [Kapitel 3](A03-kontextabgrenzung.md). |
| **Übersichtsdiagramm** | Abbildung oben; Quelle [`diagrams/a05-building-blocks.plantuml`](diagrams/a05-building-blocks.plantuml). |
| **Lokale Bausteine** | Sechs Bausteine — Tabelle unten, als Blackboxes beschrieben in §§ 5.1.1–5.1.6. |
| **Lokale Beziehungen und Abhängigkeiten** | Die bausteinübergreifenden Schnittstellen — Tabelle unten. |
| **Entwurfsentscheidungen** | Ein Laravel-Monolith, eine Deployment-Einheit ([ADR-004](A09-architekturentscheidungen.md#adr-004-laravel-monolith-als-anwendungsplattform-mit-einer-einzigen-deployment-einheit)); Inertia trennt im Browser ausgeführten von auf dem Server ausgeführtem Code, ohne eine API-Schicht einzuführen ([ADR-001](A09-architekturentscheidungen.md#adr-001-inertiajs-als-frontend-brücke-keine-separate-api-schicht-für-die-browser-oberfläche)). Die Schnittlinien innerhalb des Monolithen folgen der Vier-Schichten-Strategie aus [§ 4.2](A04-loesungsstrategie.md#42-zerlegung-auf-oberster-ebene) und dem Grundsatz einer Integrations-Nahtstelle pro externem Nachbarn ([S1](../spec/S1-nachbarsysteme.md)); für den KI-Anbieter sind diese Nahtstellen zugleich die Portabilitätsgrenze, die [QG-04](A01-einfuehrung-und-ziele.md#12-qualitätsziele) verlangt. |
| **Verworfene Entwurfsalternativen** | SPA gegen eine separate JSON-API-Schicht, Blade + Alpine ([ADR-001](A09-architekturentscheidungen.md#adr-001-inertiajs-als-frontend-brücke-keine-separate-api-schicht-für-die-browser-oberfläche)); Queue-/Cron-basierte Verarbeitung ([ADR-002](A09-architekturentscheidungen.md#adr-002-parität-von-entwicklung-und-produktion----apache--synchrone-verarbeitung)); lokale Ticket-Ablage plus Agentengedächtnis ([ADR-003](A09-architekturentscheidungen.md#adr-003-github-issues-als-einzige-ticket-ablage)). |
| **Verweise** | Laufzeit: [Kapitel 6](A06-laufzeitsicht.md). Verteilung: [Kapitel 7](A07-verteilungssicht.md). Querschnittliche Regeln: [Kapitel 8](A08-querschnittliche-konzepte.md). |
| **Offene Punkte** | `Middleware/VerifyApiKey` gehört zum Verhalten keines Bausteins — [D-06](A11-risiken-und-technische-schulden.md#112-technische-schulden). |

**Lokale Bausteine** (auf dieser Ebene Blackboxes; beschrieben in §§ 5.1.1–5.1.6):

| # | Baustein | Code-Artefakte | Verantwortlichkeit (in einer Zeile) |
|---|-------|----------------|---------------------------|
| [5.1.1](#511-blackbox-browser-oberfläche) | **Browser-Oberfläche** | `resources/js/` | Alles, was im Browser des Anwenders ausgeführt wird. |
| [5.1.2](#512-blackbox-web-schicht) | **Web-Schicht** | `routes/web.php`, `app/Http/` | HTTP-Grenze, Authentifizierungsschranke, Validierung — und die Orchestrierung der Pipeline. |
| [5.1.3](#513-blackbox-fachdienste) | **Fachdienste** | `app/Services/` | Herold-eigene Logik zwischen Web-Schicht und Adaptern. |
| [5.1.4](#514-blackbox-integrationsadapter) | **Integrationsadapter** | `app/Services/` | Der einzige Code, der externe Endpunkte und Zugangsdaten kennt. |
| [5.1.5](#515-blackbox-persistenz) | **Persistenz** | `app/Models/`, `app/Enums/`, `storage/` | Eloquent-Modelle, SQLite-Schema, Audio-Dateiablage. |
| [5.1.6](#516-blackbox-log-schwärzung) | **Log-Schwärzung** | `app/Logging/` | Maskierung von Geheimnissen auf jedem Log-Kanal. |

**Lokale Beziehungen und Abhängigkeiten** (bausteinübergreifende Schnittstellen; jede wird in der Whitebox ausgeführt, zu der sie gehört):

| Schnittstelle | Zwischen | Vertrag |
|-----------|---------|----------|
| Inertia-Seitenprotokoll | Browser-Oberfläche ↔ Web-Schicht | Serverseitig gesteuerte Seiten-Props über HTTPS; keine separate JSON-API für den Browser (ADR-001). Zwei bewusste Ausnahmen: `GET /types` (Typkatalog ohne Prompts als JSON) und `GET /notes/{note}/audio` (Audio-Streaming). |
| Audio-Upload | Browser-Oberfläche → Web-Schicht | `POST /notes` als `multipart/form-data` (`audio`-Blob + `type` + `metadata`), validiert durch `StoreVoiceNoteRequest` ([§ 8.3](A08-querschnittliche-konzepte.md#83-validierung)). |
| KI-Nahtstelle | Web-Schicht / Fachdienste → Integrationsadapter | `transcribe(string $audioPath): string` und `chat(string $systemPrompt, string $userMessage, float $temperature): array` — die anwendungseigene Grenze aus [ADR-007](A09-architekturentscheidungen.md#adr-007-anwendungseigener-ki-adapter-über-laravel-http), hinter der der KI-Anbieter austauschbar ist; verfeinert in [§ 5.3.1](#531-whitebox-aiservice). |
| Ticket-Nahtstelle | Web-Schicht → Integrationsadapter | `createIssue(string $title, string $body, array $labels): array{number, html_url}` — der Einweg-Push aus [S1.5](../spec/S1-nachbarsysteme.md#s15-nb-04--github-issues-api). |
| Persistenzzugriff | Web-Schicht, Fachdienste → Persistenz | Eloquent-Modell-API und die Storage-Disk `local`; kein anderer Baustein schreibt dauerhaften Zustand. |
| Typkatalog | alle serverseitigen Bausteine → `config/herold.php` | Typspezifische Bindungen (Label, Icon, `github_label`, `extra_fields`, `preprocessing_prompt`); die zentrale Auflösungsstelle aus [N2.2](../spec/N2-querschnittskonzepte.md#n22-typgesteuerte-konfiguration), ausgeführt in [§ 8.2](A08-querschnittliche-konzepte.md#82-typgesteuerte-konfiguration). |
| Log-Strom | alle serverseitigen Bausteine → Log-Schwärzung | Nicht aufgerufen, sondern abgefangen: jeder Datensatz auf den Kanälen `single`, `daily` und `stderr` ([§ 8.7](A08-querschnittliche-konzepte.md#87-logging)). |

Die Browser-Oberfläche wird von der Deployment-Einheit *ausgeliefert*, aber im Browser *ausgeführt*; die Folgen dieser Trennung für das Deployment behandelt [Kapitel 7](A07-verteilungssicht.md). Das Zusammenspiel der Bausteine zur Laufzeit wird je Szenario in [Kapitel 6](A06-laufzeitsicht.md) nachgezeichnet.

### 5.1.1 Blackbox Browser-Oberfläche

| Blackbox | Inhalt |
|----------|---------|
| **Zweck/Verantwortlichkeit** | Rendert die Dialoge aus [B1](../spec/B1-dialogspezifikation.md), nimmt Audio im Browser auf und hält flüchtigen Formularzustand. Keine Geschäftsregeln, keine Geheimnisse, keine direkten Aufrufe externer Systeme. |
| **Bereitgestellte Schnittstelle(n)** | Die Benutzeroberfläche für den Anwender. |
| **Benötigte Schnittstelle(n)** | Das Inertia-Seitenprotokoll, der Audio-Upload und die beiden JSON-/Streaming-Endpunkte der Web-Schicht — sonst nichts; jeder Serverkontakt läuft über die Web-Schicht. |
| **Qualitäts-/Leistungsmerkmale** | Eine Codebasis für Desktop und Mobilgeräte ([NFR-10a-01](../spec/N1-nichtfunktional.md#10a-anforderungen-an-das-erscheinungsbild)); kein Client-Store — jede Änderung geht über den Server ([§ 8.10](A08-querschnittliche-konzepte.md#810-ui-architektur)). |
| **Abhängigkeiten** | Browser mit `MediaRecorder`/`getUserMedia` auf einem HTTPS-Origin ([NFR-13a-01](../spec/N1-nichtfunktional.md#13a-erwartete-physische-umgebung)); Vite/Node nur zur Build-Zeit ([ADR-006](A09-architekturentscheidungen.md#adr-006-frontend-build-mit-vite-außerhalb-des-hosts)). |
| **Code-Artefakte** | `resources/js/` (beim Release nach `public/build/` gebaut). |
| **Erfüllte Anforderungen** | [NFR-10a-01](../spec/N1-nichtfunktional.md#10a-anforderungen-an-das-erscheinungsbild), [NFR-11a-01](../spec/N1-nichtfunktional.md#11a-anforderungen-an-die-bedienbarkeit), [NFR-13a-01](../spec/N1-nichtfunktional.md#13a-erwartete-physische-umgebung). |
| **Variabilität** | Ein neuer Dialog ist eine Seite plus ihre Route; neue Nachrichtentypen erfordern keine UI-Änderung, weil Label, Icon und Zusatzfelder aus dem Typkatalog kommen; zwei umschaltbare Vuetify-Themes. |
| **Tests** | Vitest-Komponententests, lokal ausgeführt (kein CI-Job führt sie aus); der Frontend-Build ist die CI-Hürde ([§ 8.11](A08-querschnittliche-konzepte.md#811-entwicklungs--und-testkonzept)). |
| **Offene Punkte** | Die Präferenzkette der Codecs ist browserabhängig und nur manuell geprüft. |
| **Verfeinert in** | [§ 5.2.1](#521-whitebox-browser-oberfläche). |

### 5.1.2 Blackbox Web-Schicht

| Blackbox | Inhalt |
|----------|---------|
| **Zweck/Verantwortlichkeit** | Nimmt jeden HTTP-Request entgegen: Routentabelle, Session-basierte Authentifizierungsschranke, Ratenbegrenzungen, Validierung per Form Request, Sicherheits-Header — und die **Orchestrierung der Pipeline**: Die Controller-Aktionen `process`/`send` steuern die synchrone Pipeline aus [ADR-002](A09-architekturentscheidungen.md#adr-002-parität-von-entwicklung-und-produktion----apache--synchrone-verarbeitung). |
| **Bereitgestellte Schnittstelle(n)** | Alle HTTP-Routen: öffentliche Routen für Anmeldung und Wiederherstellung; durch die Session geschützte Anwendungsrouten. |
| **Benötigte Schnittstelle(n)** | Methodenaufrufe in Fachdienste, Integrationsadapter und Persistenz; der Typkatalog. |
| **Qualitäts-/Leistungsmerkmale** | Verantwortet das Latenzbudget aus [NFR-12a-01](../spec/N1-nichtfunktional.md#12a-anforderungen-an-geschwindigkeit-und-latenz): `process`/`send` blockieren für die Anbieteraufrufe, begrenzt durch das Ausführungslimit des Hosts ([R-02](A11-risiken-und-technische-schulden.md#111-risiken)). |
| **Abhängigkeiten** | Session, `auth`-Guard und `throttle`-Infrastruktur von Laravel; Middleware-Verdrahtung in `bootstrap/app.php`. |
| **Code-Artefakte** | `routes/web.php`, `app/Http/`, Verdrahtung in `bootstrap/app.php`. |
| **Erfüllte Anforderungen** | [NFR-15a-01](../spec/N1-nichtfunktional.md#15a-zugriffsanforderungen)–[NFR-15a-04](../spec/N1-nichtfunktional.md#15a-zugriffsanforderungen), [NFR-12a-01](../spec/N1-nichtfunktional.md#12a-anforderungen-an-geschwindigkeit-und-latenz), [NFR-12d-01](../spec/N1-nichtfunktional.md#12d-anforderungen-an-zuverlässigkeit-und-verfügbarkeit). |
| **Variabilität** | Ein neuer Anwendungsfall ist eine Controller-Aktion plus eine Route; Ratenbegrenzungen sind Parameter pro Route; Sicherheits-Header werden einmal für die gesamte `web`-Gruppe gesetzt. |
| **Tests** | Der Großteil der Akzeptanztest-Suite läuft durch diesen Baustein — Anmeldung, Wiederherstellung, Upload-Validierung, Header, Pipeline ([§ 8.11](A08-querschnittliche-konzepte.md#811-entwicklungs--und-testkonzept)). |
| **Offene Punkte** | Blockierende lange Requests als akzeptierte Konsequenz aus ADR-002 ([R-01](A11-risiken-und-technische-schulden.md#111-risiken)); nicht verdrahtetes `VerifyApiKey` ([D-06](A11-risiken-und-technische-schulden.md#112-technische-schulden)); Upload-Drosselung weicht von der Spezifikation ab ([D-07](A11-risiken-und-technische-schulden.md#112-technische-schulden)(c)). |
| **Verfeinert in** | [§ 5.2.2](#522-whitebox-web-schicht). |

### 5.1.3 Blackbox Fachdienste

| Blackbox | Inhalt |
|----------|---------|
| **Zweck/Verantwortlichkeit** | Herold-eigene Logik, die weder HTTP-Verarbeitung noch externe Integration ist: Zusammenstellen der Prompts und Nachbearbeitung der Inhalte, Markdown-Bereinigung, Auflösung der Nachrichtentypen, TOTP-Berechnung und -Prüfung. |
| **Bereitgestellte Schnittstelle(n)** | `process(VoiceNote)`, `sanitizeAndWrap(VoiceNote)`, `all()/get()/keys()`, `generateSecret()/provisioningUri()/verify()`. |
| **Benötigte Schnittstelle(n)** | Die Nahtstelle Generierung der Integrationsadapter (`chat()`), Persistenz (Schreibzugriffe über Eloquent) und der Typkatalog in `config/herold.php`. |
| **Qualitäts-/Leistungsmerkmale** | Reine prozessinterne Arbeit; die Sekunden innerhalb von `process()` entfallen auf den delegierten `chat()`-Aufruf. |
| **Abhängigkeiten** | Der Typ der Notiz muss im Katalog auflösbar sein (unbekannter Typ → Exception); `TotpService` hängt von nichts außer PHPs HMAC ab; keine Abhängigkeiten zwischen den vier Diensten. |
| **Code-Artefakte** | `app/Services/` (`PreprocessingService`, `IssueContentSanitizer`, `MessageTypeRegistry`, `TotpService`). |
| **Erfüllte Anforderungen** | [NFR-14a-01](../spec/N1-nichtfunktional.md#14a-wartungsanforderungen), [NFR-15a-01](../spec/N1-nichtfunktional.md#15a-zugriffsanforderungen), [NFR-15b-02](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen), [NFR-15b-04](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen). |
| **Variabilität** | Prompts, Schemas der Zusatzfelder und Labels sind Konfiguration, kein Code ([§ 8.2](A08-querschnittliche-konzepte.md#82-typgesteuerte-konfiguration)); die Bereinigungsregeln liegen in einer Klasse ([§ 8.5](A08-querschnittliche-konzepte.md#85-inhaltsbereinigung)). |
| **Tests** | Akzeptanztests für die Pipeline, die Bereinigung (inkl. Injection-Fällen) und die katalogbasierte Erweiterbarkeit; ein Unit-Test bindet `TotpService` an die Testvektoren aus RFC 6238, Anhang B ([§ 8.11](A08-querschnittliche-konzepte.md#811-entwicklungs--und-testkonzept)). |
| **Offene Punkte** | Die Bereinigung läuft nur an der Versandgrenze, nicht wie spezifiziert auch an den Grenzen von Verarbeitung und Bearbeitung — [D-07](A11-risiken-und-technische-schulden.md#112-technische-schulden)(b). |
| **Verfeinert in** | [§ 5.2.3](#523-whitebox-fachdienste). |

### 5.1.4 Blackbox Integrationsadapter

| Blackbox | Inhalt |
|----------|---------|
| **Zweck/Verantwortlichkeit** | Der einzige Code, der externe Endpunkte, Nutzdatenformate und Zugangsdaten kennt — eine logische Nahtstelle pro Nachbar: Transkription (NB-02), Generierung (NB-03), Ticket-Versand (NB-04). Beide Adapterklassen verwenden die `Http`-Facade von Laravel; [ADR-007](A09-architekturentscheidungen.md#adr-007-anwendungseigener-ki-adapter-über-laravel-http) hält fest, warum derzeit kein KI- oder Hersteller-SDK verwendet wird. |
| **Bereitgestellte Schnittstelle(n)** | Die KI-Nahtstelle und die Ticket-Nahtstelle (siehe Schnittstellentabelle oben). |
| **Benötigte Schnittstelle(n)** | Zugangsdaten und Repository-Koordinaten aus `config/herold.php`; ausgehendes HTTPS zu `api.openai.com` und `api.github.com`. |
| **Qualitäts-/Leistungsmerkmale** | Timeouts sind die einzige Schutzvorkehrung (120 s Transkription, 30 s GitHub); die Verfügbarkeit liegt bei den Anbietern ([R-01](A11-risiken-und-technische-schulden.md#111-risiken)); fehlende Zugangsdaten führen bereits bei der Konstruktion zum Fehler. |
| **Abhängigkeiten** | Erreichbarkeit beider Nachbarn; ausgehendes HTTPS; Geheimnisse in der Umgebung vorhanden ([Kapitel 7](A07-verteilungssicht.md)). |
| **Code-Artefakte** | `app/Services/` (`AIService`, `GitHubService`). |
| **Erfüllte Anforderungen** | [NFR-14c-01](../spec/N1-nichtfunktional.md#14c-anforderungen-an-die-anpassbarkeit), [NFR-15b-01](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen); setzt [S1.3](../spec/S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api)–[S1.5](../spec/S1-nachbarsysteme.md#s15-nb-04--github-issues-api) um. |
| **Variabilität** | Ein Anbieterwechsel ersetzt den Rumpf eines Adapters hinter unveränderten Signaturen ([QG-04](A01-einfuehrung-und-ziele.md#12-qualitätsziele)); Zugangsdaten, Basis-URL und Ziel-Repository sind Konfiguration — Modellkennungen nicht. |
| **Tests** | Beide Nahtstellen werden in der Akzeptanztest-Suite durch per Container injizierte Test-Doubles ersetzt, was zugleich die Austauschbarkeit belegt ([§ 8.11](A08-querschnittliche-konzepte.md#811-entwicklungs--und-testkonzept)). |
| **Offene Punkte** | Modellkennungen fest codiert — [R-07](A11-risiken-und-technische-schulden.md#111-risiken), [D-07](A11-risiken-und-technische-schulden.md#112-technische-schulden)(e); kein automatisierter Test gegen die echten Anbieter — [D-03](A11-risiken-und-technische-schulden.md#112-technische-schulden). |
| **Verfeinert in** | [§ 5.2.4](#524-whitebox-integrationsadapter), danach [§ 5.3.1](#531-whitebox-aiservice). |

### 5.1.5 Blackbox Persistenz

| Blackbox | Inhalt |
|----------|---------|
| **Zweck/Verantwortlichkeit** | Verantwortet den gesamten dauerhaften Zustand: die Eloquent-Modelle `VoiceNote` und `User`, das Enum `NoteStatus`, das durch [ADR-005](A09-architekturentscheidungen.md#adr-005-sqlite-als-eingebettete-persistenz) gewählte SQLite-Schema (inkl. des users-Singleton-Triggers) und die private Audio-Dateiablage. |
| **Bereitgestellte Schnittstelle(n)** | Eloquent-Modell-API und die `Storage`-Disk `local`. |
| **Benötigte Schnittstelle(n)** | Keine (Blattbaustein). |
| **Qualitäts-/Leistungsmerkmale** | Eine SQLite-Datei mit Single-Writer-Semantik, ausgelegt auf die Last eines einzelnen Benutzers ([CON-3a-04](../spec/P1-randbedingungen.md#con-3a-04-einzelbenutzersystem)); Audio liegt außerhalb des Document Root und wird gestreamt, nie statisch ausgeliefert. |
| **Abhängigkeiten** | Beschreibbare Datenbankdatei und `storage/app/private/` auf dem Host; Migrationen werden manuell ausgeführt, nie im Request-Pfad ([Kapitel 7](A07-verteilungssicht.md)). |
| **Code-Artefakte** | `app/Models/`, `app/Enums/`, `database/migrations/`, `storage/app/private/`. |
| **Erfüllte Anforderungen** | [CON-3a-03](../spec/P1-randbedingungen.md#con-3a-03-ressourcenschonende-datenbank), [CON-3a-04](../spec/P1-randbedingungen.md#con-3a-04-einzelbenutzersystem). |
| **Variabilität** | Das Schema entwickelt sich ausschließlich über Migrationen; die Audio-Ablage ist eine Dateisystem-Disk, ihre Verlagerung ist also Konfiguration; die Singleton-Bedingung liegt im Schema und gilt damit auch für jeden neuen Aufrufpfad. |
| **Tests** | Die Singleton-Garantie auf Datenbankebene hat einen eigenen Akzeptanztest; alle übrigen Tests prüfen die Modelle gegen In-Memory-SQLite ([§ 8.11](A08-querschnittliche-konzepte.md#811-entwicklungs--und-testkonzept)). |
| **Offene Punkte** | Nur vom Framework genutzte Spalten in `users` — [D-02](A11-risiken-und-technische-schulden.md#112-technische-schulden); persistiertes Transkript gegenüber der Nachbedingung der Spezifikation — [D-07](A11-risiken-und-technische-schulden.md#112-technische-schulden)(d); SQLite-Risiko auf Seiten des Hostings und fehlendes Backup — [R-03](A11-risiken-und-technische-schulden.md#111-risiken), [D-04](A11-risiken-und-technische-schulden.md#112-technische-schulden). |
| **Verfeinert in** | Nicht weiter verfeinert: Die innere Struktur ist ein Datenmodell, keine Komponentenstruktur — dokumentiert in [§ 8.1](A08-querschnittliche-konzepte.md#81-domänenmodell-und-persistenz) mit dem [relationalen Datenmodell](diagrams-png/relational-datamodel.png). |

### 5.1.6 Blackbox Log-Schwärzung

| Blackbox | Inhalt |
|----------|---------|
| **Zweck/Verantwortlichkeit** | Passiver Baustein: ein Monolog-Tap, der Geheimnisse in jedem Log-Eintrag der übrigen Bausteine maskiert, auf den Kanälen `single`, `daily` und `stderr`. |
| **Bereitgestellte Schnittstelle(n)** | Keine aufrufbare — der Baustein fängt ab. |
| **Benötigte Schnittstelle(n)** | Die Konfigurationsschlüssel, deren Werte er maskiert. |
| **Qualitäts-/Leistungsmerkmale** | Ein Durchlauf pro Datensatz, keine eigene I/O; als Tap auf Kanalebene kann er von einem nachlässigen Aufrufer nicht umgangen werden — genau die Eigenschaft, die ihn zu einem Baustein statt zu einer Konvention macht. |
| **Abhängigkeiten** | Kanalkonfiguration in `config/logging.php`. |
| **Code-Artefakte** | `app/Logging/` (`RedactSecrets`, `SecretRedactionProcessor`), verdrahtet in `config/logging.php`. |
| **Erfüllte Anforderungen** | [NFR-15b-03](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen). |
| **Variabilität** | Den Schutz zu erweitern bedeutet einen Eintrag im Regelsatz; ein neuer Kanal muss nur den Tap deklarieren. |
| **Tests** | Eigener Akzeptanztest, der sicherstellt, dass Geheimnisse nie in die Log-Ausgabe gelangen ([§ 8.11](A08-querschnittliche-konzepte.md#811-entwicklungs--und-testkonzept)). |
| **Offene Punkte** | Keine. |
| **Verfeinert in** | Nicht weiter verfeinert: zwei Klassen mit einem Regelsatz — dokumentiert in [§ 8.7](A08-querschnittliche-konzepte.md#87-logging). |

---

## 5.2 Ebene 2

Ebene 2 öffnet die Blackboxes 5.1.1–5.1.4 der Ebene 1 als Whiteboxes — je ein Unterabschnitt und ein Diagramm. In den Diagrammen stehen graue Kästen für *andere* Bausteine der Ebene 1 (Kontext der Whitebox, nicht deren Inhalt). Persistenz und Log-Schwärzung werden nicht verfeinert (Begründung in §§ 5.1.5–5.1.6). Lokale Blackboxes verwenden die tabellarische Kurzform.

### 5.2.1 Whitebox Browser-Oberfläche

![Ebene 2 — Whitebox Browser-Oberfläche](diagrams-png/a05-l2-ui-shell.png)

| Whitebox | Inhalt |
|----------|---------|
| **Whitebox zu** | [§ 5.1.1 Blackbox Browser-Oberfläche](#511-blackbox-browser-oberfläche). |
| **Übersichtsdiagramm** | Abbildung oben; Quelle [`diagrams/a05-l2-ui-shell.plantuml`](diagrams/a05-l2-ui-shell.plantuml). |
| **Lokale Bausteine** | Sechs lokale Bausteine — Tabelle unten. |
| **Lokale Beziehungen und Abhängigkeiten** | Tabelle unten; die einzigen ausgehenden Beziehungen führen zur Web-Schicht. |
| **Entwurfsentscheidungen** | Die Zerlegung folgt dem Vue/Inertia-Idiom: eine Seite pro Dialog aus [B1](../spec/B1-dialogspezifikation.md), darunter wiederverwendbare Komponenten, Zugriffe auf Browser-APIs isoliert in Composables — so sitzt das einzige plattformabhängige Teil (`MediaRecorder`) in einem einzigen Composable. |
| **Verworfene Entwurfsalternativen** | Ein clientseitiger Store (Pinia/Vuex) — der Zustand ist Serverzustand ([§ 8.10](A08-querschnittliche-konzepte.md#810-ui-architektur)); Aufnahmecode pro Seite statt eines Composables. |
| **Verweise** | [B1](../spec/B1-dialogspezifikation.md), [`DESIGN.md`](../../DESIGN.md), [§ 8.10](A08-querschnittliche-konzepte.md#810-ui-architektur). |
| **Offene Punkte** | Siehe § 5.1.1 (Codec-Kette). |

Lokale Blackboxes (Pfade relativ zu `resources/js/`):

| Baustein | Verantwortlichkeit |
|-------|----------------|
| `app.ts` | Einstiegspunkt: erzeugt die Inertia-App mit einem Eager-Page-Resolver über `Pages/` sowie das Vuetify-Setup mit den beiden eigenen Themes (dunkel als Standard). |
| `Layouts/` (×1) | Der einzige responsive Anwendungsrahmen gemäß [NFR-10a-01](../spec/N1-nichtfunktional.md#10a-anforderungen-an-das-erscheinungsbild): Navigation Drawer auf dem Desktop, Bottom Navigation auf Mobilgeräten, die vier Hauptziele und die Abmeldung. |
| `Pages/` (×10) | Eine Seite pro Dialog aus [B1](../spec/B1-dialogspezifikation.md): Dashboard, Notizliste und Notizdetail (Status-Stepper plus die Aktionen Process/Send), Aufnahme, Einstellungen und die Gruppe der Authentifizierungsseiten (Anmeldung, TOTP-Einrichtung und -Prüfung, Wiederherstellung). |
| `Components/` (×5) | Die wiederverwendbaren Widgets, aus denen die Seiten zusammengesetzt werden — Recorder-UI, Typauswahl, Notizkarte, Status-Badge, Transkript-Editor. Keine seitenspezifische Logik. |
| `Composables/` (×2) | Die beiden zustandsbehafteten Teile der Browser-Logik, die aus den Komponenten herausgehalten werden: die Audioaufnahme (`MediaRecorder`, Präferenzkette der Containerformate, Zusammensetzen des Blobs) und das Auslösen der beiden Pipeline-Aktionen. |
| `Types/` | Gemeinsame TypeScript-Verträge, die die Inertia-Props abbilden; nur zur Compile-Zeit, kein Laufzeitcode. |

Lokale Beziehungen und Abhängigkeiten:

| Beziehung | Vertrag |
|--------------|----------|
| `app.ts` → `Layouts/` → `Pages/` | Auflösung der Seiten und Einbettung ins Layout. |
| `Pages/` → `Components/` | Die Seiten setzen die Widgets zusammen; die Verschachtelung der Komponenten untereinander bleibt innerhalb von `Components/`. |
| `Components/`, `Pages/` → `Composables/` | Die Audioaufnahme wird von der Recorder-Komponente und ihrer Seite genutzt, die Pipeline-Aktionen von der Notizdetailseite. |
| `Pages/`, `Layouts/` → `Types/` | Nur Prop-Verträge zur Compile-Zeit. |
| `app.ts`, `Pages/` → Web-Schicht (ausgehend) | Inertia-Visits und Formular-Posts; der Multipart-Audio-Upload; die beiden Pipeline-Posts; Audio-Streaming auf der Notizdetailseite. |

### 5.2.2 Whitebox Web-Schicht

![Ebene 2 — Whitebox Web-Schicht](diagrams-png/a05-l2-web-edge.png)

| Whitebox | Inhalt |
|----------|---------|
| **Whitebox zu** | [§ 5.1.2 Blackbox Web-Schicht](#512-blackbox-web-schicht). |
| **Übersichtsdiagramm** | Abbildung oben; Quelle [`diagrams/a05-l2-web-edge.plantuml`](diagrams/a05-l2-web-edge.plantuml). |
| **Lokale Bausteine** | Vier lokale Bausteine — Tabelle unten. |
| **Lokale Beziehungen und Abhängigkeiten** | Tabelle unten; ausgehend zu Fachdiensten, Integrationsadaptern, Persistenz und Typkatalog. |
| **Entwurfsentscheidungen** | Ein Controller pro Dialogbereich; die Validierung ist dort ausgelagert, wo sie schemagesteuert ist (Aufnahme); der Anmeldeablauf ist in einer einzigen Klasse gebündelt, damit die Schranke genau einen Verantwortlichen hat, wobei der TOTP-Algorithmus an `TotpService` delegiert wird ([§ 5.2.3](#523-whitebox-fachdienste)). Sicherheits-Header sind Middleware, kein Code pro Response. |
| **Verworfene Entwurfsalternativen** | Separate Controller pro Pipeline-Schritt — beide Aktionen arbeiten auf demselben Aggregat und teilen dessen Schutzprüfungen; Middleware-basierte API-Schlüssel-Authentifizierung für die Browser-Oberfläche — die Klasse existiert, bleibt aber unverdrahtet. |
| **Verweise** | [§ 8.4](A08-querschnittliche-konzepte.md#84-authentifizierung-und-session), [§ 8.3](A08-querschnittliche-konzepte.md#83-validierung), [F2](../spec/F2-anwendungsfaelle.md), [Kapitel 6](A06-laufzeitsicht.md). |
| **Offene Punkte** | `Middleware/VerifyApiKey` existiert im Quellbaum, ist aber nirgends verdrahtet — [D-06](A11-risiken-und-technische-schulden.md#112-technische-schulden). |

Lokale Blackboxes (alle unter `app/Http/`, sofern nicht anders angegeben):

| Baustein | Verantwortlichkeit |
|-------|----------------|
| `routes/web.php` | Die einzige Routentabelle: die öffentlichen Routen für Anmeldung, TOTP und Wiederherstellung, alles Übrige hinter dem Session-`auth`-Guard, sowie die Ratenbegrenzungen pro Route aus [NFR-15a-02](../spec/N1-nichtfunktional.md#15a-zugriffsanforderungen) ([§ 8.3](A08-querschnittliche-konzepte.md#83-validierung)). |
| `Controllers/` (×4) | Ein Controller pro Dialogbereich: Authentifizierung (beide Faktoren, Einrichtung, Wiederherstellung — die selbst implementierte RFC-6238-Berechnung aus [ADR-010](A09-architekturentscheidungen.md#adr-010-selbst-implementiertes-totp-statt-einer-bibliothek) ist an `TotpService` delegiert, [§ 8.4](A08-querschnittliche-konzepte.md#84-authentifizierung-und-session)); Sprachnotizen — der Pipeline-Orchestrator für [UC-05](../spec/F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen)–[UC-11](../spec/F2-anwendungsfaelle.md#uc-11--sprachnotiz-löschen) mit den beiden lang laufenden synchronen Aktionen aus [ADR-002](A09-architekturentscheidungen.md#adr-002-parität-von-entwicklung-und-produktion----apache--synchrone-verarbeitung) ([Kapitel 6](A06-laufzeitsicht.md)); Dashboard ([UC-13](../spec/F2-anwendungsfaelle.md#uc-13--dashboard-ansehen)); Einstellungen ([UC-12](../spec/F2-anwendungsfaelle.md#uc-12--einstellungen-ansehen)). |
| `Requests/` (×1) | Validierung der Aufnahme, aus dem Typkatalog abgeleitet statt fest codiert, plus das Entfernen nicht deklarierter Metadaten-Schlüssel ([§ 8.3](A08-querschnittliche-konzepte.md#83-validierung)). |
| `Middleware/` (×2) | Die härtenden Response-Header für die gesamte `web`-Gruppe ([§ 8.4](A08-querschnittliche-konzepte.md#84-authentifizierung-und-session)); die zweite Klasse ist unverdrahteter toter Code (siehe *Offene Punkte*). |

Lokale Beziehungen und Abhängigkeiten:

| Beziehung | Vertrag |
|--------------|----------|
| Browser-Oberfläche → `routes/web.php` (eingehend) | HTTPS: Inertia-Visits, Formular-Posts, Multipart-Upload, Audio-Streaming. |
| `routes/web.php` → `Controllers/` | Eine Routengruppe pro Controller: die Authentifizierungsrouten (gedrosselt, öffentlich), die Notizrouten (Auth-Guard, Aufnahme gedrosselt), das Dashboard und die Einstellungsansicht. |
| `Middleware/` ∙ `routes/web.php` | Nicht aufgerufen, sondern vorgeschaltet: Die Header-Middleware wird an die `web`-Gruppe angehängt, nicht pro Response aufgerufen. |
| `Controllers/` → `Requests/` → Typkatalog | Die Validierung der Aufnahme ist an den Form Request delegiert, dessen Regeln aus dem Katalog abgeleitet werden. |
| `Controllers/` → Fachdienste (ausgehend) | Vorverarbeitung bei *Process*, Bereinigung bei *Send*, die Projektion des Typkatalogs für Inertia-Props und `GET /types` sowie TOTP-Geheimniserzeugung, Provisioning-URI und Codeprüfung bei der Anmeldung. |
| `Controllers/` → Integrationsadapter (ausgehend) | Die Nahtstelle Transkription bei *Process*, die Ticket-Nahtstelle bei *Send*. |
| `Controllers/` → Persistenz (ausgehend) | CRUD für Notizen, Status und Audiopfad; der einzige Benutzerdatensatz mit seinem Zugangsdatenmaterial; Dashboard-Aggregate. |
| `Controllers/` → Typkatalog (ausgehend) | Das GitHub-Ziel für die schreibgeschützte Einstellungsansicht. |

### 5.2.3 Whitebox Fachdienste

![Ebene 2 — Whitebox Fachdienste](diagrams-png/a05-l2-domain-services.png)

| Whitebox | Inhalt |
|----------|---------|
| **Whitebox zu** | [§ 5.1.3 Blackbox Fachdienste](#513-blackbox-fachdienste). |
| **Übersichtsdiagramm** | Abbildung oben; Quelle [`diagrams/a05-l2-domain-services.plantuml`](diagrams/a05-l2-domain-services.plantuml). |
| **Lokale Bausteine** | Vier Dienste — Tabelle unten. |
| **Lokale Beziehungen und Abhängigkeiten** | Tabelle unten — bemerkenswert ist das Fehlen von Beziehungen *zwischen* den vier Diensten. |
| **Entwurfsentscheidungen** | Vier Dienste, vier Belange, keine gegenseitigen Abhängigkeiten — die drei Inhaltsdienste lesen den Typkatalog jeweils unabhängig, wodurch die zentrale Auflösungsstelle aus [N2.2](../spec/N2-querschnittskonzepte.md#n22-typgesteuerte-konfiguration) tatsächlich die einzige bleibt. Das Entfernen der Prompts liegt in der Registry, sodass die Angriffsfläche für ein Leck im Sinne von [NFR-15b-02](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen) genau eine Methode breit ist. `TotpService` ist reine Berechnung ohne I/O, sodass der Algorithmus aus RFC 6238 mit festem Zeitstempel per Unit-Test prüfbar ist. |
| **Verworfene Entwurfsalternativen** | Ein kombinierter `NoteProcessingService` — die Bereinigung wird an der Versandgrenze unabhängig von der Vorverarbeitung benötigt; TOTP als private Methoden von `AuthController` (die ursprüngliche Form) — nicht isoliert gegen die RFC-Testvektoren testbar. |
| **Verweise** | [§ 8.2](A08-querschnittliche-konzepte.md#82-typgesteuerte-konfiguration), [§ 8.4](A08-querschnittliche-konzepte.md#84-authentifizierung-und-session), [§ 8.5](A08-querschnittliche-konzepte.md#85-inhaltsbereinigung), [Kapitel 6](A06-laufzeitsicht.md). |
| **Offene Punkte** | Die Bereinigung wird nur bei `send` aufgerufen — [D-07](A11-risiken-und-technische-schulden.md#112-technische-schulden)(b). |

Lokale Blackboxes (alle unter `app/Services/`):

| Baustein | Schnittstelle | Verantwortlichkeit |
|-------|-----------|----------------|
| `PreprocessingService` | `process(VoiceNote): void` | Stellt den typspezifischen Prompt aus dem Katalog zusammen (unbekannter Typ → Exception), ruft die Nahtstelle Generierung auf und persistiert den generierten Titel, den Body und die extrahierten Zusatzfelder zusammen mit dem neuen Status ([§ 8.2](A08-querschnittliche-konzepte.md#82-typgesteuerte-konfiguration), [Kapitel 6](A06-laufzeitsicht.md)). |
| `IssueContentSanitizer` | `sanitizeAndWrap(VoiceNote): string` | Setzt den zu versendenden Issue-Body aus dem bereinigten Notizinhalt und einem generierten Metadatenabschnitt zusammen — die Neutralisierung und sichtbare Abgrenzung, die [NFR-15b-04](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen) verlangt; Regeln in [§ 8.5](A08-querschnittliche-konzepte.md#85-inhaltsbereinigung). |
| `MessageTypeRegistry` | `all(): array`, `get(string): ?array`, `keys(): array` | Die browsersichere Projektion des Typkatalogs: Die Prompt-haltigen Einträge werden entfernt, bevor irgendetwas die Browser-Oberfläche erreicht — der Durchsetzungspunkt von [NFR-15b-02](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen). |
| `TotpService` | `generateSecret(): string`, `provisioningUri(string, string): string`, `verify(string, string, ?int): ?int` | Der selbst implementierte zweite Faktor nach RFC 6238/4226 aus [ADR-010](A09-architekturentscheidungen.md#adr-010-selbst-implementiertes-totp-statt-einer-bibliothek): 160-Bit-Base32-Geheimnis, `otpauth://`-Provisioning-URI, sechsstellige HMAC-SHA1-Codes in 30-s-Schritten, Driftfenster von ±1 Schritt, Vergleich in konstanter Zeit, Einmalverwendung der Codes über den zuletzt akzeptierten Zähler ([§ 8.4](A08-querschnittliche-konzepte.md#84-authentifizierung-und-session)). |

Lokale Beziehungen und Abhängigkeiten:

| Beziehung | Vertrag |
|--------------|----------|
| Web-Schicht → die vier Dienste (eingehend) | `process(note)` bei *Process* ([UC-06](../spec/F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten)); `sanitizeAndWrap(note)` bei *Send* ([UC-08](../spec/F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden)); `all()`/`get()`/`keys()` für Inertia-Props und `GET /types`; `generateSecret()`/`provisioningUri()`/`verify()` bei Anmeldung und Einrichtung ([UC-01](../spec/F2-anwendungsfaelle.md#uc-01--anmelden), [UC-02](../spec/F2-anwendungsfaelle.md#uc-02--zweiten-faktor-einrichten)). |
| `PreprocessingService` → Integrationsadapter (ausgehend) | `chat()` — die Nahtstelle Generierung. |
| `PreprocessingService` → Persistenz (ausgehend) | Generierter Titel und Body, zusammengeführte Metadaten, neuer Status. |
| die drei Inhaltsdienste → Typkatalog (ausgehend) | Prompt und Extraktionsschema (Vorverarbeitung); Labels der Zusatzfelder für den Metadatenabschnitt (Sanitizer); der bereinigte Katalog ohne Prompts (Registry). |

### 5.2.4 Whitebox Integrationsadapter

![Ebene 2 — Whitebox Integrationsadapter](diagrams-png/a05-l2-integration-adapters.png)

| Whitebox | Inhalt |
|----------|---------|
| **Whitebox zu** | [§ 5.1.4 Blackbox Integrationsadapter](#514-blackbox-integrationsadapter). |
| **Übersichtsdiagramm** | Abbildung oben; Quelle [`diagrams/a05-l2-integration-adapters.plantuml`](diagrams/a05-l2-integration-adapters.plantuml). |
| **Lokale Bausteine** | Zwei Klassen, die drei Nahtstellen tragen — Tabelle unten. |
| **Lokale Beziehungen und Abhängigkeiten** | Tabelle unten; die einzigen HTTPS-Aufrufe, die Herold an Nachbarn richtet. Zwischen den beiden Klassen besteht keine Beziehung. |
| **Entwurfsentscheidungen** | Drei logische Nahtstellen — eine pro Nachbar NB-02/NB-03/NB-04 ([S1.3](../spec/S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api)–[S1.5](../spec/S1-nachbarsysteme.md#s15-nb-04--github-issues-api)) —, umgesetzt in zwei Klassen: Die beiden OpenAI-Nahtstellen teilen Zugangsdaten und Basis-URL und liegen deshalb in einer Klasse, `AIService`; die GitHub-Nahtstelle ist eine eigene Klasse. Die KI-Klasse verantwortet die direkte Integration über Laravel HTTP gemäß [ADR-007](A09-architekturentscheidungen.md#adr-007-anwendungseigener-ki-adapter-über-laravel-http). |
| **Verworfene Entwurfsalternativen** | Eine Klasse pro Nahtstelle — aufgeschoben, nicht ausgeschlossen (siehe [§ 5.3.1](#531-whitebox-aiservice)); generische oder anbieterspezifische KI-SDKs — werden nur erneut erwogen, wenn sie beide anwendungseigenen Nahtstellen erhalten ([Issue #41](https://github.com/carstenlucke/herold/issues/41)). |
| **Verweise** | [S1.3](../spec/S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api)–[S1.5](../spec/S1-nachbarsysteme.md#s15-nb-04--github-issues-api), [N2.5](../spec/N2-querschnittskonzepte.md#n25-fehlerbehandlung), [§ 8.11](A08-querschnittliche-konzepte.md#811-entwicklungs--und-testkonzept). |
| **Offene Punkte** | Fest codierte Modellkennungen — [R-07](A11-risiken-und-technische-schulden.md#111-risiken), [D-07](A11-risiken-und-technische-schulden.md#112-technische-schulden)(e); mögliche Migration auf `laravel/ai` — [Issue #41](https://github.com/carstenlucke/herold/issues/41). |

Lokale Blackboxes (alle unter `app/Services/`):

| Baustein | Schnittstelle | Verantwortlichkeit |
|-------|-----------|----------------|
| `AIService` | `transcribe(string): string`, `chat(string, string, float): array` | Die Grenze zum KI-Anbieter ([QG-04](A01-einfuehrung-und-ziele.md#12-qualitätsziele)); Zugangsdaten aus der Konfiguration, die Konstruktion scheitert früh, wenn sie fehlen. Bündelt die Nahtstelle Transkription (NB-02) und die Nahtstelle Generierung (NB-03) — als Whitebox geöffnet in [§ 5.3.1](#531-whitebox-aiservice). |
| `GitHubService` | `createIssue(string, string, array): array` | Die Ticket-Nahtstelle (NB-04): der Einweg-Push von Issues aus [S1.5](../spec/S1-nachbarsysteme.md#s15-nb-04--github-issues-api), mit Token und Repository-Koordinaten aus der Konfiguration. Liefert die Issue-Referenz, die an der Notiz gespeichert wird; jede nicht erfolgreiche Antwort löst eine Exception aus. |

Lokale Beziehungen und Abhängigkeiten:

| Beziehung | Vertrag |
|--------------|----------|
| Web-Schicht → `AIService`, `GitHubService` (eingehend) | `transcribe()` bei *Process*, `createIssue()` bei *Send*. |
| Fachdienste → `AIService` (eingehend) | `chat()` aus `PreprocessingService`. |
| beide Klassen → Typkatalog (ausgehend) | Die beiden Zugangsdaten plus das Ziel-Repository — beide scheitern früh, wenn sie fehlen. |
| `AIService` → OpenAI (ausgehend, extern) | Die beiden HTTPS-Endpunkte von NB-02 und NB-03 mit eigenen Timeouts — ausgeführt in [§ 5.3.1](#531-whitebox-aiservice). |
| `GitHubService` → GitHub Issues (ausgehend, extern) | Token-authentifiziertes Anlegen von Issues über HTTPS ([S1.5](../spec/S1-nachbarsysteme.md#s15-nb-04--github-issues-api)). |

---

## 5.3 Ebene 3

Ebene 3 öffnet die einzige Blackbox der Ebene 2, deren innere Struktur eine Architekturentscheidung trägt: `AIService`, in der sich zwei *logisch unabhängige* Nahtstellen eine Klasse teilen. `GitHubService` (eine einzige Operation), die Controller (flache Aktionsmethoden) und die UI-Komponenten (Blattdateien) beenden ihre Zweige auf Ebene 2 — eine Verfeinerung würde nur den Code wiederholen.

### 5.3.1 Whitebox AIService

![Ebene 3 — Whitebox AIService](diagrams-png/a05-l3-aiservice.png)

| Whitebox | Inhalt |
|----------|---------|
| **Whitebox zu** | `AIService`, eine Blackbox aus [§ 5.2.4](#524-whitebox-integrationsadapter). |
| **Übersichtsdiagramm** | Abbildung oben; Quelle [`diagrams/a05-l3-aiservice.plantuml`](diagrams/a05-l3-aiservice.plantuml). |
| **Lokale Bausteine** | Zwei Nahtstellen plus Gemeinsame Infrastruktur — Tabelle unten. |
| **Lokale Beziehungen und Abhängigkeiten** | Beide Nahtstellen nutzen die Gemeinsame Infrastruktur, keine kennt die andere; jede ruft ihren eigenen OpenAI-Endpunkt auf (siehe Verträge unten). |
| **Entwurfsentscheidungen** | Die Spezifikation behandelt Transkription (NB-02, [S1.3](../spec/S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api)) und Generierung (NB-03, [S1.4](../spec/S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api)) als getrennte Nachbarn, und [NFR-14c-01](../spec/N1-nichtfunktional.md#14c-anforderungen-an-die-anpassbarkeit) verlangt, dass jede unabhängig austauschbar ist. Innerhalb der Klasse teilen sich die beiden Nahtstellen nur die Bearer-Zugangsdaten, die Basis-URL und den durch [ADR-007](A09-architekturentscheidungen.md#adr-007-anwendungseigener-ki-adapter-über-laravel-http) gewählten Laravel-HTTP-Transport. Ein Anbieterwechsel schneidet entlang dieser Methodengrenzen, auch wenn beide heute Methoden von `app/Services/AIService.php` sind. |
| **Verworfene Entwurfsalternativen** | Eine Klasse pro Nahtstelle — sie würde den Umgang mit den Zugangsdaten ohne gegenwärtigen Nutzen duplizieren, wird aber in dem Moment zwingend, in dem die beiden Nahtstellen nicht mehr denselben Anbieter nutzen (z. B. wenn die Transkription auf ein lokales Modell umzieht); bis dahin ist die Umsetzung in einer gemeinsamen Klasse die einfachere und ebenso nahtstellentreue Wahl. |
| **Verweise** | [S1.3](../spec/S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api), [S1.4](../spec/S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api), [Kapitel 6](A06-laufzeitsicht.md). |
| **Offene Punkte** | Beide Modellkennungen sind in den Nahtstellen fest codiert, statt über den Host konfiguriert zu werden — [R-07](A11-risiken-und-technische-schulden.md#111-risiken), [D-07](A11-risiken-und-technische-schulden.md#112-technische-schulden)(e). |

Lokale Blackboxes:

| Baustein | Umsetzung | Vertrag |
|-------|-------------|----------|
| **Nahtstelle Transkription** | `transcribe(string $audioPath): string` | `POST /v1/audio/transcriptions`, Modell `gpt-4o-transcribe`, Datei als Multipart-Anhang, `response_format: text`, Timeout 120 s. Liefert das Transkript als Klartext; jede nicht erfolgreiche Antwort löst eine Exception aus (`Whisper transcription failed: …`). Bedient Schritt 3 von [UC-06](../spec/F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten). |
| **Nahtstelle Generierung** | `chat(string $systemPrompt, string $userMessage, float $temperature = 0.3): array` | `POST /v1/chat/completions`, Modell `gpt-5.4-mini`, `response_format: json_object`, Temperatur 0.3. Parst `choices.0.message.content` und verlangt die Schlüssel `title` + `body`, andernfalls Exception. Bedient Schritt 4 von [UC-06](../spec/F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten) (aufgerufen von `PreprocessingService`). |
| **Gemeinsame Infrastruktur** | Konstruktor + privater Zustand | Bearer-Schlüssel aus `config('herold.openai.api_key')` (Fail-fast-`RuntimeException`, wenn nicht gesetzt), Basis-URL `https://api.openai.com/v1`, Laravel-`Http`-Facade. |
