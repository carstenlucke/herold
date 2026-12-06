# 7 Verteilungssicht

Die Verteilungssicht bildet die Bausteine aus [Kapitel 5](A05-bausteinsicht.md) auf die beiden vorhandenen Ausführungsumgebungen ab: **Produktion** auf einem Shared Host und **Entwicklung** unter Docker Compose. Eine Staging-Umgebung gibt es nicht — die Einheit des Rollouts ist die einzelne Installation ([S3](../spec/S3-inbetriebnahme.md)). Der Inbetriebnahmevertrag auf Spezifikationsebene (Host-Voraussetzungen, persistente Bereiche, Erstinbetriebnahme, Rollback) ist in [S3](../spec/S3-inbetriebnahme.md) festgelegt; dieses Kapitel bindet ihn an konkrete Hosts, Pfade und Werkzeuge.

---

## 7.1 Infrastruktur Ebene 1

### 7.1.1 Produktion — Shared Hosting

![Verteilung — Produktion](diagrams-png/a07-deployment-prod.png)

*Quelle: [`diagrams/a07-deployment-prod.plantuml`](diagrams/a07-deployment-prod.plantuml).*

**Motivation.** [TECH-01](A02-randbedingungen.md#21-technische-randbedingungen)/[ORG-03](A02-randbedingungen.md#22-organisatorische-randbedingungen): vorhandenes Shared Hosting, kein Infrastrukturbudget. Die in [ADR-004](A09-architekturentscheidungen.md#adr-004-laravel-monolith-als-anwendungsplattform-mit-einer-einzigen-deployment-einheit) gewählte einzelne Deployment-Einheit benötigt nur Apache, PHP 8.5 mit den von `composer.lock` geforderten Extensions (insbesondere `pdo_sqlite`, `openssl` für verschlüsselte Attribute, `mbstring`, `fileinfo` für die MIME-Validierung von Uploads, `xml`, `ctype`, `tokenizer`), HTTPS am Rand des Anbieters, ausgehenden HTTPS-Verkehr und einen beschreibbaren Dateibereich — genau die Menge der Voraussetzungen aus [S3.2](../spec/S3-inbetriebnahme.md#s32-voraussetzungen-auf-dem-host).

**Knoten und Kanäle.**

| Element | Umsetzung |
|---------|-------------|
| Öffentlicher Web-Zugang | Vom Anbieter terminiertes HTTPS unter einer stabilen URL; erforderlich für die Verfügbarkeit von `MediaRecorder` und für die Übertragung von Zugangsdaten. Die DocumentRoot von Apache zeigt auf `public/`; `public/.htaccess` ist der Standard-Front-Controller von Laravel (Rewrite auf `index.php`, Durchreichen des `Authorization`-Headers). |
| Anwendungslaufzeit | Apache + PHP 8.5, pro Request aufgerufen. Kein Cron, kein Queue-Worker, keine Container-Laufzeit ([CON-3b-01](../spec/P1-randbedingungen.md#con-3b-01-shared-hosting-produktion), [ADR-002](A09-architekturentscheidungen.md#adr-002-parität-von-entwicklung-und-produktion----apache--synchrone-verarbeitung)). |
| Persistente Bereiche | Gemäß [S3.3](../spec/S3-inbetriebnahme.md#s33-persistente-zustandsbereiche): die SQLite-Datei `database/data/database.sqlite` aus [ADR-005](A09-architekturentscheidungen.md#adr-005-sqlite-als-eingebettete-persistenz), die Audioablage `storage/app/private/audio/`, das geschwärzte Log unter `storage/logs/`, die manuell abgelegte `.env` und — vorübergehend — die Ablagestelle für die Wiederherstellung `storage/app/private/.herold-recovery`. Keiner dieser Bereiche ist jemals Teil eines Uploads. |
| Deployment-Kanal | FTPS, genutzt vom Release-Workflow ([§ 7.2](#72-infrastruktur-ebene-2--release-pipeline)); das Ziel muss die Markierungsdatei `.herold-deploy-root` enthalten, andernfalls bricht der Mirror ab, bevor er irgendetwas anfasst. |
| Wartungskanal | Eingeschränktes SSH ausschließlich für einmalige Aktionen: `php artisan migrate --force` nach Releases mit Schemaänderungen ([ORG-06](A02-randbedingungen.md#22-organisatorische-randbedingungen)), Bootstrap bei der Erstinbetriebnahme ([S3.4](../spec/S3-inbetriebnahme.md#s34-erstinbetriebnahme)). |
| Ausgehend | HTTPS zu `api.openai.com` und `api.github.com` — der einzige ausgehende Verkehr, den die Pipeline braucht ([Kapitel 3](A03-kontextabgrenzung.md#32-technischer-kontext)). |

**Zuordnung der Bausteine.** Alle sechs serverseitigen Bausteine aus [§ 5.1](A05-bausteinsicht.md#51-whitebox-gesamtsystem) laufen im einzigen Apache/PHP-Knoten. Die Browser-Oberfläche ist dort als gebaute Vite-Assets (`public/build/`) *abgelegt*, wird aber im Browser des Anwenders *ausgeführt*. SQLite und die Audioablage sind Dateien auf demselben Host — in der Produktion gibt es nirgends eine zweite Maschine.

**Qualitätsmerkmale.** Die Verfügbarkeit entspricht der Apache-Verfügbarkeit des Hosting-Anbieters; es gibt keine Redundanz, und keine ist erforderlich ([ORG-02](A02-randbedingungen.md#22-organisatorische-randbedingungen)). Die Performance wird von der Latenz der ausgehenden Anbieteraufrufe bestimmt, nicht vom Host ([NFR-12a-01](../spec/N1-nichtfunktional.md#12a-anforderungen-an-geschwindigkeit-und-latenz)); die PHP-Ausführungslimits des Hosts begrenzen den ungünstigsten Fall (Risiko [R-02](A11-risiken-und-technische-schulden.md#111-risiken)).

### 7.1.2 Entwicklung — Docker Compose

![Verteilung — Entwicklung](diagrams-png/a07-deployment-dev.png)

*Quelle: [`diagrams/a07-deployment-dev.plantuml`](diagrams/a07-deployment-dev.plantuml).*

**Motivation.** [ADR-002](A09-architekturentscheidungen.md#adr-002-parität-von-entwicklung-und-produktion----apache--synchrone-verarbeitung): die Produktionslaufzeit so genau nachbilden, wie Docker es erlaubt, ohne jede lokale PHP- oder Node-Installation.

| Service | Image / Build | Rolle |
|---------|---------------|------|
| `app` | Gebaut aus dem lokalen `Dockerfile` auf Basis von `php:8.5-apache`: `mod_rewrite`, `pdo_sqlite`, Composer 2.8, DocumentRoot → `public/`, eigener Entrypoint. Port `8080 → 80`; Quellbaum per Bind-Mount unter `/var/www/html`; `./database/data` per Bind-Mount für die SQLite-Datei. | Dieselbe Oberfläche aus Apache + `.htaccess` + PHP wie in der Produktion. `docker-entrypoint.sh` korrigiert die Besitzrechte (`gosu www-data`), führt `php artisan migrate --force` aus und startet dann Apache — Migrationen laufen in der Entwicklung automatisch, in der Produktion bewusst manuell. |
| `node` | `node:24-alpine`, benanntes Volume für `node_modules`, Port `5173`. | Vite-Dev-Server mit HMR (`npm run dev`). Nur zur Build-Zeit; die Produktion erhält statische Assets gemäß [ADR-006](A09-architekturentscheidungen.md#adr-006-frontend-build-mit-vite-außerhalb-des-hosts). |

Die verbleibenden Unterschiede zwischen Entwicklung und Produktion sind bekannt und akzeptiert: per Bind-Mount eingebundener Quellcode statt eines Release-Artefakts, Vite-Dev-Server statt gebauter Assets, automatische statt manueller Migrationen und das Linux-Userland von Docker statt dem des Anbieters. Webserver, PHP-Version, Rewrite-Regeln und Datenbank-Engine sind identisch.

---

## 7.2 Infrastruktur Ebene 2 — Release-Pipeline

![Verteilung — Release-Pipeline](diagrams-png/a07-release-pipeline.png)

*Quelle: [`diagrams/a07-release-pipeline.plantuml`](diagrams/a07-release-pipeline.plantuml).*

**Auslöser und Freigabe.** Das Pushen eines `v*`-Tags löst `.github/workflows/deploy.yml` aus; der Job läuft nur, wenn die Repository-Variable `ENABLE_FTP_DEPLOY` den Wert `'true'` hat. Die Zugangsdaten (`FTP_HOST`, `FTP_USER`, `FTP_PASSWORD`) sind GitHub-Actions-Secrets; `FTP_BASE_PATH` ist eine Repository-Variable, die vor der Verwendung auf Nicht-Leere geprüft wird.

**Deployment-Artefakt.** Der in [ADR-006](A09-architekturentscheidungen.md#adr-006-frontend-build-mit-vite-außerhalb-des-hosts) gewählte und in [S3.5](../spec/S3-inbetriebnahme.md#s35-laufende-releases) betrieblich spezifizierte Build außerhalb des Hosts stellt alles zusammen, was der Host nicht selbst erzeugen kann:

| Inhalt des Artefakts | Herkunft | Baustein ([§ 5.1](A05-bausteinsicht.md#51-whitebox-gesamtsystem)) |
|--------------------------|--------|------------------------------------------------------------------------------|
| `app/`, `routes/`, `config/`, `bootstrap/`, `database/migrations/` | Repository | Web-Schicht, Fachdienste, Integrationsadapter, Persistenz (Schema), Log-Schwärzung |
| `vendor/` | `composer install --no-dev --optimize-autoloader` in der CI | Framework + Abhängigkeiten (der Host hat kein Composer) |
| `public/` inkl. `public/build/` und `.htaccess` | `npm ci && npm run build` in der CI | Browser-Oberfläche als statische Assets (der Host hat kein Node) |

Bewusst vom Mirror ausgenommen: die persistenten Bereiche (`.env`, `database/data/`, `storage/app/private/`, `storage/logs/`, die Session- und Cache-Verzeichnisse des Frameworks) sowie sämtliches Entwicklungs-, Dokumentations- und Testmaterial (`tests/`, `docs/`, `scripts/`, Docker-Dateien, `node_modules/`, …). Das Flag `--delete` macht den Mirror für den Code maßgeblich, während die Ausschlussliste den Zustand schützt — die Trennung von Artefakt und Zustand, die [S3.3](../spec/S3-inbetriebnahme.md#s33-persistente-zustandsbereiche) verlangt.

**Sicherheitsverriegelungen.**

- Der Mirror bricht ab, wenn die entfernte Markierungsdatei `.herold-deploy-root` nicht existiert — ein Schutz dagegen, mit scharf geschaltetem `--delete` in das falsche Verzeichnis hochzuladen.
- FTPS wird erzwungen (`ssl:ssl-force true`), die Zertifikatsprüfung ist aktiv.
- Schema-Migrationen laufen nie aus der CI. Enthält ein Release eine Migration, führt der Anwender anschließend `php artisan migrate --force` per SSH aus — der Point of no Return aus [S3.6](../spec/S3-inbetriebnahme.md#s36-rollback-und-point-of-no-return); `scripts/backup.sh` (WAL-sicheres SQLite-`.backup` + Audio + `.env` in ein ZIP mit Zeitstempel) ist das Snapshot-Werkzeug für den Moment davor.

**Begleitende Automatisierung.**

| Workflow / Skript | Zweck |
|-------------------|---------|
| `.github/workflows/ci.yml` | Bei Push/PR: die Test-Suiten `Unit`, `Feature` und `Acceptance` gegen In-Memory-SQLite, Lint per `pint --test` und eine Prüfung des Frontend-Builds. |
| `scripts/deploy.sh` | Manuelles Ersatz-Deployment vom Entwicklungsrechner: dieselben Build-Schritte innerhalb der Compose-Container, dieselbe Markierungsprüfung, derselbe lftp-Mirror und dieselbe Ausschlussliste. |
| `scripts/backup.sh` | Vom Anwender ausgeführtes Backup der persistenten Bereiche (siehe D-04 in [Kapitel 11](A11-risiken-und-technische-schulden.md#112-technische-schulden)). |
| `scripts/generate-diagrams.sh` | Rendert alle PlantUML-Quellen in `docs/*/diagrams/` in das benachbarte `diagrams-png/` ([CONV-06](A02-randbedingungen.md#23-konventionen)). |

Die Erstinbetriebnahme (Ablage von Markierungsdatei und `.env`, Bootstrap des leeren Schemas, Anlegen des Anwenders) folgt [S3.4](../spec/S3-inbetriebnahme.md#s34-erstinbetriebnahme) und ist betrieblich in [`FTP_DEPLOYMENT.md`](../../FTP_DEPLOYMENT.md) dokumentiert.
