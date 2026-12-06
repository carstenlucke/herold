# 9 Architekturentscheidungen

Dieses Dokument hält die zentralen Architekturentscheidungen des Projekts fest. Jede Entscheidung dokumentiert den Kontext, die betrachteten Optionen und die Begründung.

Ausführliche Variantenvergleiche stehen in [`adr/*.md`](../../adr/).

Diese Entscheidungen werden innerhalb des Randbedingungsraums aus [Kapitel 2](A02-randbedingungen.md) getroffen; Technologieentscheidungen sind hier festgehalten, nicht als Randbedingungen. In einer Entscheidung genannte Versionen dienen nur der Nachvollziehbarkeit — für die installierten Versionen der Abhängigkeiten sind `composer.lock` und `package-lock.json` maßgeblich. Routinemäßige Upgrades ändern einen ADR nicht, sofern sie nicht die dokumentierte Grenze oder Abwägung verschieben.

---

## ADR-001: Inertia.js als Frontend-Brücke (keine separate API-Schicht für die Browser-Oberfläche)

**Status:** Akzeptiert

**Kontext:** Herold ist ein Laravel-Monolith mit einer reaktiven clientseitigen Oberfläche (Framework: ADR-009). Zu klären war, wie Server und Client für die Browser-Oberfläche des Anwenders kommunizieren sollen. ADR-003 legte später fest, dass Agenten mit GitHub statt mit Herold interagieren.

**Optionen:**

| Option | Beschreibung | Vorteile | Nachteile |
|--------|------------|------|------|
| **A -- SPA + JSON-API** | Vue als eigenständige SPA, Laravel liefert nur JSON. Eigener Router, eigene Authentifizierung im Frontend. | Klare Trennung, eine API für alles | Doppelte Routing-Logik, Authentifizierungsaufwand im Frontend, CORS, mehr Boilerplate |
| **B -- Blade + Alpine.js** | Serverseitiges Rendering mit Blade, Alpine für Interaktivität. | Einfachstes Setup, kein JS-Build | Audio-Oberfläche zu komplex für Alpine, kein SPA-Gefühl |
| **C -- Inertia.js** | Routing, Authentifizierung und Validierung durch Laravel, Vue nur für das Rendering. SPA-Gefühl ohne separate API-Schicht. | Ein einziges Routing-System, kein Authentifizierungsaufwand im Frontend, offizielle Adapter für Vue, React und Svelte | Keine allgemein nutzbare JSON-API, zusätzliches Konzept |

**Entscheidung:** Option C -- Inertia.js.

**Begründung:** Ein Monolith braucht für die Browser-Oberfläche keine separate API-Schicht. Inertia beseitigt doppeltes Routing, Authentifizierung im Frontend und manuelle Fehlerbehandlung. Die komplexe Audio-Oberfläche (MediaRecorder, Wellenform) erfordert ein reaktives Client-Framework -- Blade würde nicht genügen. Die Browser-Oberfläche läuft über Inertia (`web.php` + Session). Agenten interagieren direkt mit GitHub, nicht mit Herold (siehe ADR-003). Ausführlicher Variantenvergleich: [`adr/001-inertia-frontend-bridge.md`](../../adr/001-inertia-frontend-bridge.md).

---

## ADR-002: Parität von Entwicklung und Produktion -- Apache + synchrone Verarbeitung

**Status:** Akzeptiert

**Kontext:** Die Produktion läuft auf Shared Hosting (Apache, FTP, eingeschränktes SSH). Das Docker-Setup für die Entwicklung muss die Abweichung zwischen Entwicklung und Produktion minimieren. Zusätzlich braucht die Verarbeitungs-Pipeline (Whisper + LLM + GitHub-Push, ca. 10–30 s) eine Verarbeitungsstrategie -- asynchrone Queue oder synchron. Diese Entscheidungen sind gekoppelt: Asynchrone Verarbeitung würde in beiden Umgebungen eine Cron-Infrastruktur erfordern.

**Optionen:**

| Option | Beschreibung | Vorteile | Nachteile |
|--------|------------|------|------|
| **A -- nginx + PHP-FPM + Worker** | Übliches Docker-Muster. Dauerhaft laufender Queue-Worker. | Verbreitetes Muster, sofortige Job-Verarbeitung | Zwei Unterschiede zwischen Entwicklung und Produktion (Webserver + Queue). `.htaccess` ungetestet. 4 Container. |
| **B -- Apache + Cron-Queue** | Image `php:8.5-apache`. Cron-basierte Queue. HTTP-Cron-Endpunkt für die Produktion. | Volle Parität von Entwicklung und Produktion | Cron-Service, HTTP-Cron-Endpunkt, Job-Klassen, Polling, Enum mit 8 Zuständen. 3 Container. |
| **C -- Apache + synchron** | Image `php:8.5-apache`. Die gesamte Verarbeitung im HTTP-Request. Keine Queue. | Apache-Parität, keine Queue-Infrastruktur, 2 Container, minimaler Code | Blockierender Request (ca. 10–30 s), keine automatische Wiederholung |
| **D -- Nativ (ohne Docker)** | Lokales PHP + Composer + Node. | Am nächsten an der Produktion | Erfordert lokale Installation, nicht reproduzierbar |

**Entscheidung:** Option C -- Docker Compose mit Apache + synchroner Verarbeitung.

**Begründung:** Docker Compose bietet eine reproduzierbare lokale Umgebung, ohne dass PHP oder Node auf dem Rechner installiert sein müssen. Die Apache-Parität stellt sicher, dass `.htaccess` in der Entwicklung getestet wird. Synchrone Verarbeitung erspart eine für ein Einzelbenutzerprojekt unverhältnismäßige Queue-Infrastruktur (Cron-Service, HTTP-Cron-Endpunkt, Job-Klassen, Polling). Die Wartezeit von ca. 10–30 s ist mit einer Ladeanzeige akzeptabel. Zwei Entwicklungsservices (`app` + `node`), keine Cron-Konfiguration auf dem Shared Hosting. Ausführlicher Variantenvergleich: [`adr/002-dev-prod-parity.md`](../../adr/002-dev-prod-parity.md).

---

## ADR-003: GitHub Issues als einzige Ticket-Ablage

**Status:** Akzeptiert

**Kontext:** Der ursprüngliche Entwurf speicherte Tickets lokal (SQLite) und unterhielt parallel ein Gedächtnissystem für Agenten; GitHub Issues war nur ein Auslieferungskanal unter mehreren. Damit hatte Herold drei Verantwortlichkeiten: Sprachverarbeitung, Ticketverwaltung und Agentengedächtnis.

**Optionen:**

| Option | Beschreibung | Vorteile | Nachteile |
|--------|------------|------|------|
| **A -- Alles lokal** | Tickets + Gedächtnis in SQLite. Agenten nutzen eine Herold-API. | Eine einzige Datenquelle, keine externen Abhängigkeiten | Vollständiges Ticket-CRUD + Gedächtnissystem zu bauen, Herold wird zur Plattform |
| **B -- Hybrid** | GitHub für Tickets, SQLite für das Gedächtnis | Native Agentenunterstützung für Tickets | Zwei Systeme für Agenten, Gedächtnis ist spekulativ |
| **C -- Nur GitHub, Gedächtnis zurückgestellt** | Herold ist ein Dispatcher von Sprache zu GitHub. Keine lokalen Tickets, kein Gedächtnis. | Klare, einzige Verantwortlichkeit, minimaler Code | Externe Abhängigkeit, keine Tickets offline, kein Agentengedächtnis |

**Entscheidung:** Option C -- GitHub Issues als einzige Ticket-Ablage, Agentengedächtnis zurückgestellt.

**Begründung:** Herold macht eine Sache gut: Spracheingaben aufnehmen und als GitHub Issue versenden. Agenten nutzen GitHub nativ (`gh` CLI). GitHub liefert Audit-Trail und Agentenkommunikation (Kommentare) ohne Zusatzaufwand. Das Agentengedächtnis war spekulativ -- es lässt sich später ergänzen, falls ein echter Bedarf entsteht. Ausführlicher Variantenvergleich: [`adr/003-github-issues-as-ticket-store.md`](../../adr/003-github-issues-as-ticket-store.md).

---

## ADR-004: Laravel-Monolith als Anwendungsplattform mit einer einzigen Deployment-Einheit

**Status:** Akzeptiert

**Kontext:** Herold braucht eine reaktive Browser-Oberfläche, muss aber als Anwendung mit geringem Betriebsaufwand auf Shared Hosting mit Apache/PHP laufen. Zu klären ist, ob Server, Browser-Oberfläche und Fach-/Integrationslogik unabhängig voneinander deployt werden oder eine gemeinsame Anwendungsplattform bilden.

**Optionen:**

| Option | Beschreibung | Vorteile | Nachteile |
|--------|-------------|------|------|
| **A -- Getrenntes Backend und SPA** | JSON-API und eine unabhängig deployte Browser-Anwendung. | Unabhängige Releases, explizite Netzwerkgrenze | Zwei Deployment-Einheiten, doppelte Routing-/Authentifizierungsbelange, CORS-/API-Aufwand |
| **B -- Mehrere Backend-Services** | Aufnahme, Verarbeitung, Persistenz und Versand laufen getrennt. | Isolation zur Laufzeit, unabhängige Skalierung | Vom Host nicht unterstützt, verteilte Fehlerfälle, unverhältnismäßiger Betriebsaufwand |
| **C -- Laravel-Monolith** | Eine Laravel-Anwendung, deren Vue/Inertia-Oberfläche in dasselbe Release-Artefakt kompiliert wird. | Eine Codebasis und ein Deployment, volle reaktive Oberfläche, minimaler Betriebsaufwand | Gekoppelte Releases, Bindung an die Laravel-Plattform (PHP selbst gibt der Host vor, TECH-01) |

**Entscheidung:** Option C -- eine Laravel-Anwendung und eine Deployment-Einheit.

**Begründung:** Der Host unterstützt naturgemäß eine PHP-Anwendung, und die Last eines Einzelanwenders liefert keinen Grund, sie zu verteilen. Logische Grenzen bleiben im Code explizit; ADR-001 regelt die Inertia-Brücke zum Browser, ADR-006 die Grenze des Frontend-Builds. Versionen der Abhängigkeiten sind Bestandsangaben in den Lockfiles, keine dauerhaften Architektur-Randbedingungen. Ausführlicher Variantenvergleich: [`adr/004-single-deployable-application-platform.md`](../../adr/004-single-deployable-application-platform.md).

---

## ADR-005: SQLite als eingebettete Persistenz

**Status:** Akzeptiert

**Kontext:** Herold braucht relationale Persistenz, doch die Produktionsumgebung und die Qualitätsziele schließen einen separat betriebenen Datenbankdienst aus.

**Optionen:**

| Option | Beschreibung | Vorteile | Nachteile |
|--------|-------------|------|------|
| **A -- Server-RDBMS** | PostgreSQL oder MySQL als separater Dienst. | Besserer Betrieb bei hoher Nebenläufigkeit, ausgereifte Fernadministration | Zusätzlicher Dienst, Zugangsdaten, Backups und Abhängigkeit vom Host |
| **B -- Von der Anwendung verwaltete Dateien** | Datensätze als JSON oder eigene Flat Files speichern. | Keine Datenbank-Engine | Die Anwendung muss Transaktionen, Sperren, Indizes und Migrationen selbst nachbauen |
| **C -- SQLite** | Eingebettete relationale Datenbank in einer einzigen persistenten Datei. | Kein Server, Laravel-Unterstützung, Constraints und Transaktionen, portable Datei | Serialisierte Schreibzugriffe, Verantwortung für Dateisystem und Backup |

**Entscheidung:** Option C -- SQLite als einzige Anwendungsdatenbank.

**Begründung:** SQLite erfüllt die Randbedingung des geringen Betriebsaufwands und behält dabei relationale Garantien und Laravel-Migrationen bei. Die Last eines Einzelanwenders rechtfertigt keine Server-Datenbank. Die Datei ist ein geschützter persistenter Bereich des Deployments; der Singleton-Trigger auf Datenbankebene setzt die Invariante „genau ein Anwender“ durch. Ausführlicher Variantenvergleich: [`adr/005-sqlite-as-embedded-persistence.md`](../../adr/005-sqlite-as-embedded-persistence.md).

---

## ADR-006: Frontend-Build mit Vite außerhalb des Hosts

**Status:** Akzeptiert

**Kontext:** Die Vue-Oberfläche erfordert einen Build-Schritt, doch der gemeinsam genutzte Produktionshost hat keine Node.js-Toolchain. Das Release muss mit lauffähigen statischen Assets ankommen.

**Optionen:**

| Option | Beschreibung | Vorteile | Nachteile |
|--------|-------------|------|------|
| **A -- Build in der Produktion** | Abhängigkeiten installieren und den Frontend-Build auf dem Host ausführen. | Build findet in der Zielumgebung statt | Toolchain nicht verfügbar, verändert die Produktion, Risiko unvollständiger Builds |
| **B -- Generierte Assets committen** | `public/build/` in der Versionsverwaltung halten. | Kein Release-Build nötig | Unübersichtliche Diffs und Auseinanderlaufen von Quellcode und Build |
| **C -- Build außerhalb des Hosts** | Vite baut aus den Lockfiles in Entwicklung/CI; das Release lädt die statische Ausgabe hoch. | Wiederholbare CI-Prüfung, keine Node-Laufzeit in der Produktion | Die Release-Automatisierung muss das vollständige Artefakt zusammenstellen |

**Entscheidung:** Option C -- Vite baut außerhalb des Hosts; die Produktion erhält nur `public/build/`.

**Begründung:** Die CI kann den Build aus den Lockfiles reproduzieren und validieren, während die Produktionslaufzeit ausschließlich aus Apache/PHP besteht. Node und Vite sind Build-Werkzeuge, keine deployten Komponenten. Ausführlicher Variantenvergleich: [`adr/006-off-host-frontend-build.md`](../../adr/006-off-host-frontend-build.md).

---

## ADR-007: Anwendungseigener KI-Adapter über Laravel HTTP

**Status:** Akzeptiert

**Kontext:** OpenAI-Transkription und Chat-Generierung müssen austauschbare Integrations-Nahtstellen bleiben. Zu klären ist, ob die Anbieteraufrufe ein generisches KI-SDK, ein Anbieter-SDK oder direktes HTTP hinter Herolds eigener Grenze nutzen sollen.

**Optionen:**

| Option | Beschreibung | Vorteile | Nachteile |
|--------|-------------|------|------|
| **A -- `laravel/ai`** | Offizielle KI-Abstraktion von Laravel. | Potenziell gemeinsame Anbieter-API | Zusätzliche Abhängigkeit; Unterstützung beider Nahtstellen muss erst nachgewiesen werden |
| **B -- Anbieter-SDK** | OpenAI-spezifisches Client-Paket. | Vom Anbieter gepflegte Request-Typen | Die Kopplung an den Anbieter bleibt; SDK-Typen können in die Aufrufer durchsickern |
| **C -- Anwendungsadapter + Laravel HTTP** | `AIService` verantwortet Endpunkte, Payloads, Validierung und Timeouts und nutzt dafür `Http`. | Keine zusätzliche Abhängigkeit, exakte Kontrolle, stabile Nahtstelle zur Anwendung | Herold verantwortet die Pflege des Anbietervertrags |

**Entscheidung:** Option C -- direkte Laravel-HTTP-Aufrufe, beschränkt auf `AIService`.

**Begründung:** Zwei kleine Integrationsflächen rechtfertigen keine weitere Abstraktionsschicht. Die Austauschbarkeit des Anbieters ergibt sich aus dem Vertrag des anwendungseigenen Adapters: Controller und Pipeline-Services enthalten kein Wissen über OpenAI-Requests. Eine mögliche Migration auf `laravel/ai` wird in [Issue #41](https://github.com/carstenlucke/herold/issues/41) verfolgt und muss diese Grenze wahren. Ausführlicher Variantenvergleich: [`adr/007-application-owned-ai-adapter.md`](../../adr/007-application-owned-ai-adapter.md).

---

## ADR-008: Laravel als serverseitiges Framework

**Status:** Akzeptiert — in Kraft seit 2026-04-09 (erste Implementierung), rückwirkend dokumentiert am 2026-10-30

**Kontext:** Der Host legt PHP als einzige serverseitige Laufzeit fest (TECH-01). ADR-004 entscheidet die Topologie (eine Deployment-Einheit), nicht aber das Framework. Herold braucht Routing, Session-Authentifizierung, CSRF-Schutz, Validierung, relationale Persistenz mit Migrationen auf SQLite (ADR-005), einen HTTP-Client für zwei externe APIs (ADR-007), verschlüsselte Modellattribute und einen serverseitigen Adapter für die Inertia-Brücke (ADR-001).

**Optionen:**

| Option | Beschreibung | Vorteile | Nachteile |
|--------|-------------|------|------|
| **A -- Reines PHP / Micro-Framework** | Slim oder ein handgeschriebener Front-Controller plus ausgewählte Komponenten. | Kleinster Umfang, volle Kontrolle | Session, CSRF, Validierung, Migrationen, Verschlüsselung und Testunterstützung müssen von Hand zusammengestellt und gepflegt werden |
| **B -- Symfony** | Full-Stack-Komponenten-Framework. | Ausgereift, explizite Konfiguration, Releases mit Langzeitunterstützung | Verschlüsselte Entity-Attribute brauchen eine Doctrine-Erweiterung eines Drittanbieters; Rate Limiter, HTTP-Client und Test-Doubles sind separat zu verdrahtende Komponenten; der Inertia-Adapter wird von der Community gepflegt |
| **C -- Laravel** | Full-Stack-Framework mit Eloquent, Migrationen, HTTP-Client und offizieller Inertia- und Vite-Integration. | Jeder benötigte Belang ist eingebaut; offizieller Inertia-Adapter und Vite-Plugin; läuft auf einfachem Apache + PHP über `.htaccess` | Großer `vendor/`-Baum in jedem Release-Upload; jährliche Major-Releases; der Betrieb nutzt `artisan`, das eine PHP CLI auf dem Host benötigt ([R-08](A11-risiken-und-technische-schulden.md#111-risiken)) |

**Entscheidung:** Option C -- Laravel.

**Begründung:** Laravel deckt jeden serverseitigen Belang ab, den Herold braucht, ohne dass zusätzliche Plattformkomponenten zusammengestellt werden müssen, und es läuft auf dem Host so, wie er bereitgestellt wird — Apache schreibt auf `public/index.php` um, kein Daemon, nur Standard-PHP-Extensions (aufgeführt in [§ 7.1.1](A07-verteilungssicht.md#711-produktion--shared-hosting)). Der offizielle Inertia-Adapter und das Vite-Plugin machen den UI-Stack aus ADR-001/ADR-009 zu einer unterstützten Konfiguration statt zu einem Integrationsprojekt. Das Framework wird im Release-Artefakt mitgeliefert; der Host stellt nur PHP bereit. Ausführlicher Variantenvergleich: [`adr/008-laravel-server-side-framework.md`](../../adr/008-laravel-server-side-framework.md).

---

## ADR-009: Vue 3 + Vuetify + TypeScript als UI-Stack der Browser-Oberfläche

**Status:** Akzeptiert — in Kraft seit 2026-04-09 (erste Implementierung), rückwirkend dokumentiert am 2026-10-30

**Kontext:** ADR-001 schließt serverseitig gerendertes Blade für die Audio-Oberfläche aus und wählt Inertia als Brücke; Inertia hat offizielle Adapter für Vue, React und Svelte, die Brücke setzt also kein bestimmtes Framework voraus. Zwei Entscheidungen bleiben offen: das Client-Framework mit seiner Komponentenbibliothek und die Quellsprache. Kriterien: die Produktanforderungen — responsiv ab 320 px mit Touch-Zielen ≥ 48 dp ([NFR-10a-01](../spec/N1-nichtfunktional.md#10a-anforderungen-an-das-erscheinungsbild)), Smartphone und Desktop gleichermaßen (TECH-07); der Umsetzungsaufwand für einen einzelnen Entwickler ([ORG-01](A02-randbedingungen.md#22-organisatorische-randbedingungen)); und Vertrautheit — der Entwickler arbeitet bereits mit Vue 3 und Vuetify, ein ausdrücklich gewichtetes Kriterium, das das Umsetzungsrisiko senkt, aber keinen Produktnutzen darstellt.

**Optionen — Framework und Komponentenbibliothek:**

| Option | Beschreibung | Vorteile | Nachteile |
|--------|-------------|------|------|
| **A -- React + MUI** | React mit einer Material-Komponentenbibliothek. | Größtes Ökosystem, offizieller Inertia-Adapter; erfüllt die Produktanforderungen ebenso gut wie D | Ungewohnt (JSX, Hook-Regeln, MUI) |
| **B -- Svelte** | Compilerbasiertes Framework, eigene oder kleine Komponentenbibliothek. | Kleine Bundles, wenig Laufzeit | Kleineres Komponenten-Ökosystem; die meisten UI-Komponenten müssten selbst gebaut werden; ungewohnt |
| **C -- Vue 3 + Tailwind / Headless-Komponenten** | Vue mit Utility-CSS und ungestylten Grundbausteinen. | Volle visuelle Kontrolle | Barrierefreiheit, Touch-Größen und responsives Verhalten müssen pro Komponente entworfen werden |
| **D -- Vue 3 + Vuetify** | Vue 3 Composition API mit den Material-Design-3-Komponenten von Vuetify. | Offizieller Inertia-Adapter; responsives Grid und touchgerecht dimensionierte Komponenten ab Werk; vertraut | Bildsprache von Vuetify und Upgrades zwischen Major-Versionen; der Material-Look muss angepasst statt frei gestaltet werden |

**Optionen — Quellsprache:**

| Option | Vorteile | Nachteile |
|--------|------|------|
| **JavaScript** | Keine Annotationen zu pflegen | Die Struktur von Props und Payloads an der Inertia-Grenze bleibt implizit |
| **TypeScript** | Props, Seiten-Payloads und Typprojektionen im Quelltext explizit; Editorunterstützung | Vite entfernt Annotationen, ohne sie zu prüfen; die Durchsetzung erfordert eine separate `vue-tsc`-Prüfung; Typen müssen von Hand mit PHP synchron gehalten werden |

**Entscheidung:** Option D -- Vue 3 mit Vuetify; Komponenten und Skripte werden in TypeScript geschrieben.

**Begründung:** Gemessen an den Produktanforderungen sind A und D gleichwertig; zwischen ihnen entscheidet die Vertrautheit, die für einen einzelnen Entwickler ohne Deadline ([ORG-05](A02-randbedingungen.md#22-organisatorische-randbedingungen)) der günstigste Weg ist, das Umsetzungsrisiko zu senken. B und C scheitern unabhängig von der Vertrautheit am Kriterium des Umsetzungsaufwands. TypeScript macht die Datenstrukturen an der Inertia-Grenze explizit; durchgesetzte Typen erfordern die noch fehlende Typprüfung als Gate, erfasst als technische Schuld [D-09](A11-risiken-und-technische-schulden.md#112-technische-schulden). Ausführlicher Variantenvergleich: [`adr/009-vue-vuetify-typescript-ui-stack.md`](../../adr/009-vue-vuetify-typescript-ui-stack.md).

---

## ADR-010: Selbst implementiertes TOTP statt einer Bibliothek

**Status:** Akzeptiert — in Kraft seit 2026-04-09 (erste Implementierung), rückwirkend dokumentiert am 2026-10-30

**Kontext:** Der zweite Authentifizierungsfaktor ([NFR-15a-01](../spec/N1-nichtfunktional.md#15a-zugriffsanforderungen)) ist ein zeitbasiertes Einmalpasswort. Er läuft innerhalb von Herolds eigenem zweistufigem Anmeldeablauf (API-Schlüssel, dann TOTP, mit integrierter Einrichtung) und dessen dateibasierter Wiederherstellung ([UC-03](../spec/F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen)). Zu klären ist, ob TOTP-Erzeugung und -Prüfung aus einem Paket oder aus Anwendungscode stammen. Entscheidendes Kriterium ist der Umfang der Lieferkette: Jedes Paket ist samt seinen transitiven Abhängigkeiten ein Einfallstor für ein kompromittiertes Release und muss auf Sicherheitshinweise beobachtet werden.

**Optionen:**

| Option | Beschreibung | Vorteile | Nachteile |
|--------|-------------|------|------|
| **A -- Laravel Fortify** | Offizielles Authentifizierungs-Backend mit Zwei-Faktor-Unterstützung. | Gepflegt, vollständiger 2FA-Ablauf | Bringt eigene Routen, Abläufe und Wiederherstellungscodes mit, die mit Herolds Anmeldung per API-Schlüssel und der dateibasierten Wiederherstellung konkurrieren; überwiegend ungenutzter Code in der Lieferkette |
| **B -- TOTP-Bibliothek** | z. B. `pragmarx/google2fa` für Geheimniserzeugung und Codeprüfung. | Vielfach geprüfte Implementierung; Toleranzfenster pro Aufruf konfigurierbar; Vergleich in konstanter Zeit eingebaut | Fügt der Lieferkette die Bibliothek und ihre transitive Abhängigkeit hinzu — für etwa hundert Zeilen Algorithmus |
| **C -- Selbst implementiert nach RFC 6238/4226** | Geheimniserzeugung, Base32-Codec, HOTP/TOTP-Berechnung und Prüfung in einem eigenen `TotpService` auf Basis der PHP-Bordmittel. | Kein zusätzliches Paket; klein, isoliert, per Unit-Test gegen die RFC-Testvektoren prüfbar | Sicherheitsrelevanter Code liegt in der Verantwortung des Projekts; Randfälle (32-Bit-Zähler, tolerante Base32-Dekodierung) muss das Projekt kennen und testen |

**Entscheidung:** Option C -- selbst implementiertes TOTP nach RFC 6238/4226.

**Begründung:** Der Algorithmus ist kurz, standardisiert und stabil; PHPs `random_bytes`, `hash_hmac` und `hash_equals` liefern jedes benötigte Primitiv, und die veröffentlichten Testvektoren aus RFC 6238 decken das Implementierungsrisiko ab. Eine Bibliothek würde die Lieferkette vergrößern, ohne Herold irgendeine Ablauflogik abzunehmen; Fortify würde Herolds Anmelde- und Wiederherstellungsabläufe ersetzen statt sie zu unterstützen. Ausführlicher Variantenvergleich: [`adr/010-home-rolled-totp.md`](../../adr/010-home-rolled-totp.md).
