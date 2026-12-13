# Laravel als serverseitiges Framework -- Variantenvergleich

**Status:** Akzeptiert — in Kraft seit 2026-04-09 (erste Implementierung), rückwirkend dokumentiert am 2026-10-30.

## Kontext

Der Produktionshost stellt Apache und PHP als einzige serverseitige Laufzeit bereit (TECH-01). PHP ist damit vorgegeben, nicht gewählt. ADR-004 legt fest, dass Herold eine einzige Deployment-Einheit ist, lässt aber offen, welches Framework sie strukturiert.

Herolds Serverseite braucht Routing, Session-Authentifizierung mit CSRF-Schutz, Request-Validierung, relationale Persistenz mit Migrationen auf SQLite (ADR-005), einen HTTP-Client für die APIs von OpenAI und GitHub (ADR-007), verschlüsselte Modellattribute für das TOTP-Geheimnis, Rate Limiting und einen serverseitigen Adapter für die Inertia-Brücke (ADR-001). Das Framework wird im Release-Artefakt mitgeliefert; der Host darf nichts über PHP und dessen Standard-Extensions hinaus benötigen.

---

## Option 1: Reines PHP oder ein Micro-Framework (z. B. Slim)

**Konzept:** Ein schlanker Front-Controller mit gezielt ausgewählten Komponenten für Routing, Sessions und Persistenz.

**Vorteile:**
- Geringster Umfang an Code und Abhängigkeiten
- Keine Framework-Konventionen einzuhalten
- Volle Kontrolle über jeden Schritt eines Requests

**Nachteile:**
- Session-Verwaltung, CSRF, Validierung, Migrationen, Verschlüsselung, Rate Limiting und Testunterstützung müssen von Hand zusammengestellt und konsistent gehalten werden
- Kein offizieller Inertia-Adapter; das Protokoll müsste selbst implementiert oder aus einem Community-Paket übernommen werden
- Sicherheitsrelevante Infrastruktur wird zu Projektcode

---

## Option 2: Symfony

**Konzept:** Full-Stack-Framework aus Symfony-Komponenten, Doctrine für die Persistenz.

**Vorteile:**
- Ausgereifte, gut dokumentierte Komponenten mit Releases mit Langzeitunterstützung
- Explizite Konfiguration und Dependency Injection
- Läuft auf Apache + PHP ohne zusätzliche Dienste

**Nachteile:**
- Verschlüsselte Entity-Attribute brauchen eine Doctrine-Erweiterung eines Drittanbieters; Rate Limiting, der HTTP-Client und dessen Test-Doubles sind separate Komponenten, die installiert und per Service-Konfiguration verdrahtet werden müssen
- Die Inertia-Unterstützung wird von der Community gepflegt
- Doctrine-Migrationen und Entity-Mapping sind schwergewichtiger, als Herolds kleines Schema es erfordert

---

## Option 3: Laravel

**Konzept:** Full-Stack-Framework mit Eloquent, Migrationen, HTTP-Client, Verschlüsselung, Rate Limiting sowie offizieller Inertia- und Vite-Integration.

**Vorteile:**
- Jeder oben genannte Belang ist eingebaut und integriert
- Offizieller Adapter `inertia-laravel` und `laravel-vite-plugin`
- Läuft auf einfachem Apache + PHP über den Standard-Front-Controller `public/.htaccess`
- Vollwertige SQLite-Unterstützung für Eloquent, Migrationen, Sessions, Cache und Tests
- Der HTTP-Client mit Fakes macht die externen Integrationen ohne Netzwerkzugriff testbar

**Nachteile:**
- Großer `vendor/`-Baum in jedem Release-Upload (FTP, siehe ORG-07)
- Jährliche Major-Releases erfordern regelmäßigen Upgrade-Aufwand
- Betriebsaufgaben nutzen `artisan` (z. B. manuelle Migrationen, ORG-06) und binden den Betrieb damit an das Framework

---

## Entscheidung: Option 3 -- Laravel

Laravel ist das serverseitige Framework. Es wird mit der Anwendung in `vendor/` ausgeliefert; der Host stellt nur PHP bereit.

## Begründung

1. Laravel deckt jeden serverseitigen Belang ab, den Herold braucht, ohne dass weitere Plattformkomponenten zusammengestellt werden müssen.
2. Es läuft auf dem Host so, wie er bereitgestellt wird: Apache schreibt auf `public/index.php` um, kein Daemon, nur Standard-PHP-Extensions (aufgeführt in § 7.1.1 der Verteilungssicht; `composer.lock` ist maßgeblich).
3. Der offizielle Inertia-Adapter und das Vite-Plugin machen den UI-Stack aus ADR-001 und ADR-009 zu einer unterstützten Konfiguration statt zu einem Integrationsprojekt.
4. Die eingebauten Fakes für den HTTP-Client halten die Integrations-Nahtstellen aus ADR-007 und den Versand an GitHub testbar.

## Konsequenzen

- Laravel ist eine verbindliche Plattformentscheidung für die serverseitige Architektur; ein Austausch würde jeden serverseitigen Baustein berühren.
- Das Release-Artefakt enthält `vendor/` (ADR-006, § 7.2).
- Framework-Versionen dienen der Nachvollziehbarkeit; `composer.lock` ist maßgeblich. Major-Upgrades sind Wartung, sofern sie keine dokumentierte Grenze verändern.
- Betriebsabläufe, die `artisan` nutzen (Migrationen, Bootstrapping bei der Erstinbetriebnahme), benötigen eine PHP CLI. Der Host bietet Shell-Zugang nur optional an (CON-3b-01); ohne ihn laufen diese Abläufe außerhalb des Hosts gegen eine per FTP übertragene Kopie der SQLite-Datei. Risiko und Ausweichweg sind als R-08 erfasst (§ 11.1).
