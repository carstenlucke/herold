# Laravel-Monolith als Anwendungsplattform mit einer einzigen Deployment-Einheit -- Variantenvergleich

## Kontext

Herold ist eine persönliche Anwendung für einen einzelnen Anwender, die auf vorhandenem Shared Hosting laufen muss. Der Host stellt Apache und PHP bereit, aber keine Container-Laufzeit, keine Hintergrund-Worker und keine separaten Anwendungsdienste. Dennoch braucht das Produkt eine reaktive Browser-Oberfläche für Audioaufnahme und Prüfung.

Die Entscheidung betrifft die Topologie der Anwendung und die Deployment-Einheit. Der Kommunikationsmechanismus zwischen Laravel und Vue wird separat in ADR-001 entschieden; Apache-Parität und synchrone Verarbeitung werden in ADR-002 entschieden.

---

## Option 1: Unabhängig deploytes Backend und Frontend

**Konzept:** Laravel stellt eine JSON-API bereit, und eine separat deployte SPA verantwortet Browser-Routing, Authentifizierungszustand und API-Kommunikation.

**Vorteile:**
- Unabhängige Release-Zyklen
- Klare Netzwerkgrenze zwischen Backend und Frontend
- Beide Seiten ließen sich getrennt austauschen

**Nachteile:**
- Zwei Deployment-Einheiten auf einem Host, der für eine einzige PHP-Anwendung ausgelegt ist
- Doppelte Belange bei Routing und browserseitiger Authentifizierung
- Aufwand für CORS und API-Versionierung
- Kein betrieblicher Nutzen bei einem Entwickler und einem Anwender

---

## Option 2: Mehrere Backend-Services

**Konzept:** Aufnahme, KI-Verarbeitung, Persistenz und Versand werden auf separat deployte Services aufgeteilt.

**Vorteile:**
- Starke Isolation zur Laufzeit
- Unabhängige Skalierung und Technologiewahl

**Nachteile:**
- Shared Hosting kann die benötigten Services weder betreiben noch überwachen
- Führt Fehlerfälle im Netzwerk und ein verteiltes Deployment ein
- Unverhältnismäßig für die Last eines Einzelbenutzers

---

## Option 3: Eine Laravel-Anwendung mit integrierter Browser-Oberfläche

**Konzept:** Laravel verantwortet Routing, Authentifizierung, Orchestrierung, Integrationen und Persistenz. Vue/Inertia-Seiten und Vuetify-Komponenten liegen im selben Repository und werden in dasselbe Release-Artefakt kompiliert. Das JavaScript läuft im Browser, ist aber kein separat betriebenes System.

**Vorteile:**
- Eine Codebasis, ein Release-Artefakt und eine Produktionsinstallation
- Laravel liefert Routing, Sessions, Validierung, Eloquent und betriebliche Konventionen
- Die reaktive Vue-Oberfläche bleibt für die Audio-APIs des Browsers verfügbar
- Passt zu den Fähigkeiten und Kostenrandbedingungen des Zielhosts

**Nachteile:**
- Backend und Browser-Oberfläche werden gemeinsam ausgeliefert
- Die Anwendung ist an das Laravel-Ökosystem gebunden (ADR-008)
- Eine horizontale Zerlegung würde später eine Architekturänderung erfordern

---

## Entscheidung: Option 3 -- Eine Laravel-Anwendung

Herold wird als Laravel-Monolith implementiert und als eine einzige deploybare Anwendung ausgeliefert. Die Browser-Oberfläche ist über die in ADR-001 gewählte Inertia-Brücke Teil dieser Anwendung. Logische Schichten bleiben innerhalb der Codebasis explizit, sind aber keine unabhängigen Laufzeitdienste.

## Begründung

1. Die Produktionsumgebung beherbergt naturgemäß eine Apache/PHP-Anwendung.
2. Eine einzige Deployment-Einheit minimiert Betriebsaufwand und Fehlerfälle für ein persönliches Werkzeug.
3. Laravel deckt die serverseitigen Belange ab, die Herold tatsächlich braucht, ohne zusätzliche Plattformkomponenten.
4. Vue und Vuetify liefern die reaktive Browser-Oberfläche, die Aufnahme und Bearbeitung erfordern, und es bleibt bei einer einzigen Release-Einheit.
5. Interne Adaptergrenzen wahren die Austauschbarkeit dort, wo sie zählt, ohne den Preis eines verteilten Deployments zu zahlen.

## Konsequenzen

- Laravel ist eine bindende Plattformentscheidung für die serverseitige Architektur (ADR-008); PHP selbst gibt der Host vor (TECH-01).
- Der UI-Quellcode nutzt Vue, Inertia und Vuetify im selben Repository; ADR-001 regelt die Brücke und den Verzicht auf eine separate Browser-API, ADR-009 den UI-Stack.
- Änderungen an Server und Oberfläche werden gemeinsam versioniert und ausgeliefert.
- Die gebauten Frontend-Assets sind Teil des Produktionsartefakts; ADR-006 entscheidet, wo und wie sie gebaut werden.
- Versionen von Frameworks und Bibliotheken dienen der Nachvollziehbarkeit und sind keine dauerhaften Architektur-Randbedingungen. Für die installierten Versionen sind `composer.lock` und `package-lock.json` maßgeblich.
- Ein zusätzlicher, unabhängig deployter Service erfordert eine neue Entscheidung, die darlegt, warum die Grenze des Monolithen nicht mehr ausreicht.
