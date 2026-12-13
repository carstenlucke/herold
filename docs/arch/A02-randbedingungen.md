# 2 Randbedingungen

Randbedingungen legen den nicht verhandelbaren Entwurfsraum für den Architekten fest. Sie stammen aus zwei Quellen:

- **Extern vorgegebene Randbedingungen** aus der Spezifikation — siehe [`../spec/P1-randbedingungen.md`](../spec/P1-randbedingungen.md) (Volere § 3) sowie die kulturellen und normativen Anforderungen in [`../spec/N1-nichtfunktional.md`](../spec/N1-nichtfunktional.md) (§ 16, § 17).
- **Projektweite Konventionen** für die Trennung von Spezifikation und Architektur, die Struktur der Dokumentation und die Ordnung im Quellbaum — siehe [`../README.md`](../README.md) und [`../spec/README.md`](../spec/README.md). Für die Konventionen in § 2.3 ist dieses Kapitel selbst die normative Quelle; die Werkzeugkonfiguration gibt sie lediglich wieder.

Technologieentscheidungen, die *innerhalb* dieses Raums getroffen werden — Framework, UI-Stack, Datenbankprodukt, Build-Toolchain, Entwicklungsumgebung, selbst entwickelte Komponenten —, sind Architekturentscheidungen, keine Randbedingungen. Sie sind mit ihren Alternativen in [Kapitel 9](A09-architekturentscheidungen.md) festgehalten, auch dort, wo sie für den weiteren Entwurf bindend sind.

Die folgenden Tabellen dienen dem Architekten als Arbeitsindex; die ausführliche Begründung bleibt in den verlinkten Quellen.

---

## 2.1 Technische Randbedingungen

| ID | Randbedingung | Beschreibung / Quelle |
|----|------------|----------------------|
| TECH-01 | Shared Hosting mit Apache + PHP | Der Host stellt Apache (mit verzeichnisweiser Konfiguration per `.htaccess`) und eine PHP-Laufzeit bereit, die pro HTTP-Request aufgerufen wird; das ist die einzige Laufzeitumgebung, die die Anwendung ausliefert. Keine Container-Laufzeit, kein `cron`, keine lang laufenden Worker, kein Node.js und keine andere Build-Toolchain; HTTPS am öffentlichen Rand; Out-of-Band-Schreibzugriff auf die Dateiablage (z. B. FTP) für Deployment und Wiederherstellung; optional eingeschränkter Shell-Zugang (PHP CLI) für einmalige Wartungsarbeiten wie Schema-Migrationen (ORG-06). Die konkrete PHP-Version und die Extensions legt der Host fest; sie sind in [§ 7.1.1](A07-verteilungssicht.md#711-produktion--shared-hosting) festgehalten. Vorgegeben durch [`CON-3b-01`](../spec/P1-randbedingungen.md#con-3b-01-shared-hosting-produktion); prägt [ADR-002](A09-architekturentscheidungen.md#adr-002-parität-von-entwicklung-und-produktion----apache--synchrone-verarbeitung), [ADR-004](A09-architekturentscheidungen.md#adr-004-laravel-monolith-als-anwendungsplattform-mit-einer-einzigen-deployment-einheit) und [ADR-006](A09-architekturentscheidungen.md#adr-006-frontend-build-mit-vite-außerhalb-des-hosts). |
| TECH-03 | Datenbank mit geringem Betriebsaufwand | Kein separater Datenbankserver, kein Dienst für Schemaverwaltung, kein externer Speicher für Zugangsdaten. Vorgegeben durch [`CON-3a-03`](../spec/P1-randbedingungen.md#con-3a-03-ressourcenschonende-datenbank); umgesetzt durch [ADR-005](A09-architekturentscheidungen.md#adr-005-sqlite-als-eingebettete-persistenz). |
| TECH-04 | OpenAI-APIs für KI-Aufgaben | OpenAI-Transkription und Chat Completion für die Inhaltsgenerierung. Vorgegeben durch [`CON-3c-01`](../spec/P1-randbedingungen.md#con-3c-01-openai-apis-sprache-zu-text-und-chat-completion). Die Austauschbarkeit des Anbieters ist eine Qualitätsanforderung ([NFR-14c-01](../spec/N1-nichtfunktional.md#14c-anforderungen-an-die-anpassbarkeit), [QG-04](A01-einfuehrung-und-ziele.md#12-qualitätsziele)), umgesetzt durch [ADR-007](A09-architekturentscheidungen.md#adr-007-anwendungseigener-ki-adapter-über-laravel-http). |
| TECH-05 | GitHub Issues als Ticket-Ziel | Ein privates Repository, angesprochen über einen Fine-grained PAT (`Issues: Read & Write`). Vorgegeben durch [`CON-3c-02`](../spec/P1-randbedingungen.md#con-3c-02-github-issues-api). Dass GitHub die *einzige* Ticket-Ablage ist, ohne lokalen Ticket-Lebenszyklus, ist in [ADR-003](A09-architekturentscheidungen.md#adr-003-github-issues-als-einzige-ticket-ablage) entschieden. |
| TECH-06 | Interoperabilität mit Agenten nur über GitHub | Lokale KI-Agenten (Claude Code, OpenCode, …) lesen Tickets über `gh` bzw. die GitHub-API. Vorgegeben durch [`CON-3c-03`](../spec/P1-randbedingungen.md#con-3c-03-lokale-ki-agenten-claude-code-opencode-); die Konsequenz, dass Herold keine an Agenten gerichtete API anbietet und kein Agentengedächtnis speichert, ist in [ADR-003](A09-architekturentscheidungen.md#adr-003-github-issues-als-einzige-ticket-ablage) festgehalten. |
| TECH-07 | Mobilgeräte und Desktop gleichermaßen unterstützt | Sprachaufnahme auf dem Smartphone; Prüfung und Bearbeitung am Desktop. Keiner der beiden Kontexte ist bevorzugt. Vorgegeben durch [`CON-3e-01`](../spec/P1-randbedingungen.md#con-3e-01-mobil-und-desktop-gleichermaßen-unterstützt). |

IDs sind stabil und werden nie wiederverwendet; Lücken in der Nummerierung sind beabsichtigt. Technologieentscheidungen sind als Entscheidungen in [Kapitel 9](A09-architekturentscheidungen.md) festgehalten, nicht als Randbedingungen.

---

## 2.2 Organisatorische Randbedingungen

| ID | Randbedingung | Beschreibung / Quelle |
|----|------------|----------------------|
| ORG-01 | Projekt mit einem einzigen Entwickler | Ein Anwender, der zugleich Architekt und Entwickler ist. Kein Team, keine externen Review-Gremien, kein formaler Change-Control-Prozess. |
| ORG-02 | Produkt für einen einzelnen Benutzer und Anwender | Herold ist ein persönliches Werkzeug: genau ein Anwenderkonto, keine Mandantenfähigkeit, kein Rollenmodell, keine Agentenkonten. Vorgegeben durch [`CON-3a-04`](../spec/P1-randbedingungen.md#con-3a-04-einzelbenutzersystem); prägt Authentifizierung, Persistenz und den Umfang der Oberfläche. |
| ORG-03 | Vorhandenes Hosting; kein Infrastrukturbudget | Keine Mittel für einen dedizierten Server oder eine verwaltete Cloud-Infrastruktur. Vorgegeben durch [`CON-3g-01`](../spec/P1-randbedingungen.md#con-3g-01-vorhandenes-hosting). |
| ORG-04 | OpenAI-API-Kosten werden nicht aktiv gesteuert | Das Volumen eines Einzelbenutzers ist gering; Kostenoptimierung pro Request liegt außerhalb des Umfangs. Vorgegeben durch [`CON-3g-02`](../spec/P1-randbedingungen.md#con-3g-02-api-kosten). |
| ORG-05 | Keine Deadline; inkrementelle Entwicklung | Persönliches Projekt ohne feste Meilensteine. Siehe [`P1-randbedingungen.md § 3f`](../spec/P1-randbedingungen.md#3f-zeitplan). |
| ORG-06 | Datenbankmigrationen führt der Anwender per SSH aus | `php artisan migrate --force` wird manuell und Out-of-Band ausgeführt, nie im Pfad eines HTTP-Requests. Folgt aus TECH-01 (keine Deployment-Hooks, kein Scheduler auf dem Host); der SSH-Schritt ist Teil des Release-Ablaufs in [`../../FTP_DEPLOYMENT.md`](../../FTP_DEPLOYMENT.md). |
| ORG-07 | Deployment per FTP aus der CI | Release-Tags lösen einen GitHub-Actions-Workflow aus, der die Build-Artefakte per FTP/TLS hochlädt. Konsequenz aus TECH-01 (Out-of-Band-Schreibzugriff auf die Dateiablage ist der einzige Deployment-Kanal); der Ablauf ist in [`../../FTP_DEPLOYMENT.md`](../../FTP_DEPLOYMENT.md) dokumentiert. |

---

## 2.3 Konventionen

| ID | Randbedingung | Beschreibung / Quelle |
|----|------------|----------------------|
| CONV-01 | Sprache: Code und Oberfläche Englisch, Dokumentation Deutsch | UI-Texte, Code, Kommentare, Bezeichner und Git-Commits auf Englisch; die Markdown-Dateien im Projektwurzelverzeichnis (`README.md`, `DESIGN.md`, `AGENTS.md`, `FTP_DEPLOYMENT.md`, Release-Briefe) ebenfalls. Die Dokumentation unter `docs/` (Spezifikation, arc42-Architektur einschließlich ADRs, Diagramme) und die ausführlichen Variantenvergleiche unter `adr/` sind auf Deutsch; Kennungen, Code-Bezeichner und zitierte UI-Texte bleiben darin unverändert. Vorgegeben durch [`NFR-16a-01`](../spec/N1-nichtfunktional.md#16a-kulturelle-anforderungen). |
| CONV-02 | Conventional Commits | Alle Commits folgen dem Muster `type(scope): description`. Vorgegeben durch [`NFR-17b-01`](../spec/N1-nichtfunktional.md#17b-normenkonformität). |
| CONV-03 | Trennung von Spezifikation und Architektur ist verbindlich | Details auf Codeebene (Dateipfade, Klassennamen, Bibliotheks-APIs, Codecs, SQL, Migrationsschritte) gehören **nicht** nach `docs/spec/`. Sie stehen in `docs/arch/` oder im Code selbst. Frameworks, Bibliotheken und andere Technologieentscheidungen sind Architekturentscheidungen und bleiben ebenfalls aus der Spezifikation heraus; Produktnamen von Nachbarsystemen (z. B. OpenAI Whisper, GitHub Issues) und der vom Host vorgegebenen Laufzeitumgebung (Apache, PHP) sind als Randbedingungen auf Spezifikationsebene zulässig. Festgelegt in [`../README.md`](../README.md) und [`../spec/README.md`](../spec/README.md). |
| CONV-04 | Die Spezifikation folgt dem Bausteinmodell nach Siedersleben | Zweistellige Bausteincodes (`P1`, `F2`, `D1`, …), eine Datei pro Baustein. Gesteuert über [`../spec/README.md`](../spec/README.md) und [`../spec/SIEDERSLEBEN.md`](../spec/SIEDERSLEBEN.md). |
| CONV-05 | Die Architekturdokumentation folgt arc42 9.0 | Eine Datei pro Kapitel; nummeriertes Dateipräfix `A<NN>-…`; arc42-Nummerierung innerhalb der Dateien (`# 1`, `## 1.1`, …). Gesteuert über [`README.md`](README.md). |
| CONV-06 | Diagramme als versionierte PlantUML-Quellen | Quellen in `*/diagrams/`, gerenderte PNGs im benachbarten `*/diagrams-png/`. Neu erzeugt über [`../../scripts/generate-diagrams.sh`](../../scripts/generate-diagrams.sh). Schemaänderungen aktualisieren [`diagrams/relational-datamodel.plantuml`](diagrams/) im selben Änderungssatz. |
