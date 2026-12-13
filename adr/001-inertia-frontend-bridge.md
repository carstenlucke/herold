# Inertia.js als Frontend-Brücke -- Variantenvergleich

## Kontext

Herold ist ein Laravel-13-Monolith mit einem Vue-3-Frontend (Wahl des Frameworks: ADR-009). Die zentrale Frage lautet, wie Laravel (Server) und Vue (Client) für die Browser-Oberfläche des Anwenders kommunizieren. ADR-003 legte später fest, dass KI-Agenten mit GitHub statt mit Herold interagieren; eine Anwendungs-API für Agenten ist daher nicht erforderlich.

---

## Option 1: Klassische SPA mit separater JSON-API

**Konzept:** Laravel liefert ausschließlich JSON-Endpunkte. Vue ist eine eigenständige SPA mit eigenem Router (vue-router), eigener Authentifizierungsverwaltung (Tokens/Cookies) und eigenem State-Management für Serverdaten.

**Vorteile:**
- Klare Trennung: Backend = API, Frontend = SPA
- Eine wiederverwendbare API für jeden künftigen Nicht-Browser-Konsumenten
- Das Frontend ließe sich theoretisch gegen ein anderes Backend austauschen

**Nachteile:**
- Doppelte Routing-Logik (Laravel + vue-router)
- Die Authentifizierung muss im Frontend separat verwaltet werden (Token-Handling, Interceptors, Redirect-Logik)
- Validierungsfehler müssen manuell aus den JSON-Antworten in die Oberfläche übertragen werden
- CORS-Konfiguration erforderlich (sogar lokal)
- Mehr Boilerplate: Jede Seite braucht einen API-Aufruf, einen Lade- und einen Fehlerzustand

**Aufwand:** Hoch -- erheblicher Mehraufwand durch die Entkopplung, obwohl Frontend und Backend im selben Repository liegen.

---

## Option 2: Blade-Templates (serverseitiges Rendering)

**Konzept:** Laravel rendert HTML serverseitig mit Blade-Templates. Interaktivität über Alpine.js oder Livewire für reaktive Komponenten.

**Vorteile:**
- Kein JavaScript-Build-Schritt erforderlich (bei reinem Blade + Alpine)
- Einfachstes Setup
- SEO-freundlich (für Herold irrelevant)
- Schnelle initiale Ladezeit

**Nachteile:**
- Die Audioaufnahme (MediaRecorder API, Wellenform-Visualisierung) erfordert umfangreiches JavaScript -- Alpine.js stößt hier an seine Grenzen
- Kein SPA-Gefühl: Jede Navigation ist ein vollständiger Seiten-Reload
- Keine Wiederverwendung der Vue-Erfahrung aus dem StudPlus-Projekt
- Livewire würde Reaktivität liefern, doch komplexe Browser-APIs (MediaRecorder, AnalyserNode) bleiben reines JavaScript

**Aufwand:** Gering für einfache Seiten, hoch für die Oberfläche der Audioaufnahme.

---

## Option 3: Inertia.js (Laravel-Routing + Vue-Rendering)

**Konzept:** Inertia.js verbindet Laravel-Controller direkt mit Vue-Komponenten. Laravel übernimmt Routing, Authentifizierung, Validierung und Redirects. Vue rendert die Seiten -- wie Blade, aber mit Vue-Komponenten. Für die Browser-Oberfläche ist keine separate API-Schicht nötig.

**Vorteile:**
- Ein Routing-System (Laravel `web.php`) statt zwei
- Authentifizierung, Session, CSRF, Validierung -- alles Laravel-Standard, kein Mehraufwand im Frontend
- Validierungsfehler werden automatisch als Props an die Vue-Seite übergeben
- SPA-Gefühl ohne vollständige Seiten-Reloads
- Vue-Erfahrung aus dem StudPlus-Projekt direkt wiederverwendbar
- Kein CORS nötig (gleicher Origin)
- Deutlich weniger Boilerplate als bei einer klassischen SPA

**Nachteile:**
- Inertia-Antworten sind keine allgemein nutzbare öffentliche JSON-API
- Ein künftiger Nicht-Browser-Konsument würde eine bewusst ergänzte zusätzliche Schnittstelle erfordern
- Inertia ist ein zusätzliches Konzept, das verstanden werden muss
- Serverseitiges Rendering (SSR) ist möglich, aber komplexer als bei einer reinen Vue-SPA

**Aufwand:** Mittel -- initiales Setup für Inertia + Vue + Vuetify, danach sehr produktive Entwicklung.

---

## Entscheidung: Option 3 -- Inertia.js

**Begründung:**

1. **Ein Monolith, ein System für Routing und Authentifizierung:** Laravel steuert den gesamten Request-Lebenszyklus. Keine doppelte Routing-Logik, keine Authentifizierungsverwaltung im Frontend, keine manuellen API-Aufrufe für die Oberfläche. Das senkt die Komplexität gegenüber Option 1 erheblich.

2. **Vue für die komplexe Oberfläche:** Die Audioaufnahme (MediaRecorder, Wellenform, Pause/Fortsetzen) und die interaktive Vorschau (bearbeitbares Transkript, Status-Polling) erfordern ein reaktives Frontend-Framework. Blade + Alpine (Option 2) würde an seine Grenzen stoßen.

3. **Keine spekulative API:** Die Browser-Oberfläche läuft über Inertia (`web.php`, Session-Authentifizierung). ADR-003 hält Agenten außerhalb der Systemgrenze von Herold; `api.php`, Sanctum und ein zweites Authentifizierungsmodell wären daher ungenutzte Infrastruktur.

4. **Erfahrungen aus einem früheren Projekt:** Das StudPlus-Projekt nutzte Vue mit einer separaten API-Schicht. Inertia beseitigt genau den Teil, der dort am aufwendigsten war (API-Schicht + Axios-Interceptors + Authentifizierung im Frontend).

5. **Weniger Code:** Ein typischer Controller-Aufruf mit Inertia:
   ```php
   return Inertia::render('Notes/Show', ['note' => $note]);
   ```
   Kein separater API-Endpunkt, kein `axios.get()` im Frontend, keine Verwaltung von Ladezuständen.

**Verworfene Alternativen:**
- **Option 1 (SPA + API):** Zu viel Mehraufwand für ein Einzelbenutzer-Werkzeug. Die Entkopplung bringt keinen Nutzen, da Frontend und Backend im selben Repository und im selben Deployment liegen.
- **Option 2 (Blade):** Ungeeignet für die komplexe Audio-Oberfläche. Würde zwangsläufig zu einer Mischung aus Blade und umfangreichem Vanilla-JS führen.

**Konsequenzen:**
- Routen der Browser-Oberfläche in `web.php` mit `Inertia::render()`
- Keine JSON-API für den Browser und keine Agenten-API; ADR-003 leitet die Interaktion der Agenten über GitHub
- Vue-Seiten unter `resources/js/Pages/` folgen der Controller-Struktur
- Kein vue-router -- Navigation über `<Link>` und `router.visit()` von Inertia
- Formulare über `useForm()` von Inertia (automatische Validierung, CSRF, Redirects)
