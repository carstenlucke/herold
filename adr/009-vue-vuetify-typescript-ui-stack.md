# Vue 3 + Vuetify + TypeScript als UI-Stack der Browser-Oberfläche -- Variantenvergleich

**Status:** Akzeptiert — in Kraft seit 2026-04-09 (erste Implementierung), rückwirkend dokumentiert am 2026-10-30.

## Kontext

ADR-001 schließt serverseitig gerendertes Blade/Alpine für die Audio-Oberfläche aus und wählt Inertia.js als Brücke zwischen Laravel und einem reaktiven Client-Framework. Inertia hat offizielle Adapter für Vue, React und Svelte, die Brücke setzt also kein bestimmtes Framework voraus. Dieser ADR hält zwei voneinander unabhängige Entscheidungen fest: das Client-Framework mit seiner Komponentenbibliothek und die Quellsprache.

Kriterien:

- **Produktanforderungen.** Responsiv ab 320 px mit Touch-Zielen ≥ 48 dp (NFR-10a-01); Smartphone und Desktop werden gleichermaßen unterstützt (TECH-07). Audioaufnahme im Browser mit Pause/Fortsetzen und eine bearbeitbare Vorschau der generierten Inhalte. Ein offizieller Inertia-Adapter, damit Routing und Authentifizierung auf dem Server bleiben (ADR-001).
- **Umsetzungsaufwand.** Ein einzelner Entwickler baut und pflegt Herold (ORG-01); die Komponentenbibliothek soll Formulare, Dialoge, Listen und Layout abdecken, ohne dass jede Komponente eigens gestaltet werden muss.
- **Vertrautheit.** Der Entwickler arbeitet bereits aus früheren Projekten mit Vue 3 und Vuetify. Für ein Projekt mit einem einzigen Entwickler ist das ein legitimes, ausdrücklich gewichtetes Kriterium: Es senkt das Umsetzungsrisiko, stellt aber keinen Produktnutzen dar.

---

## Teil 1: Client-Framework und Komponentenbibliothek

### Option 1: React + MUI

**Vorteile:**
- Größtes Ökosystem
- Offizieller Inertia-Adapter
- Ausgereifte Material-Komponentenbibliothek, die die Produktanforderungen ebenso gut erfüllt wie Vuetify

**Nachteile:**
- Scheitert nur am Kriterium der Vertrautheit: JSX, Hook-Regeln und MUI müssten erlernt werden

### Option 2: Svelte

**Vorteile:**
- Compilerbasiert, kleine Bundles, wenig Laufzeit
- Offizieller Inertia-Adapter

**Nachteile:**
- Kleineres Komponenten-Ökosystem; die meisten UI-Komponenten müssten selbst gebaut werden (Umsetzungsaufwand)
- Ungewohnt

### Option 3: Vue 3 + Tailwind CSS / Headless-Komponenten

**Vorteile:**
- Volle visuelle Kontrolle
- Kleine CSS-Ausgabe

**Nachteile:**
- Barrierefreiheit, Touch-Größen, Fokusführung und responsives Verhalten müssen pro Komponente entworfen werden (Umsetzungsaufwand)

### Option 4: Vue 3 + Vuetify

**Konzept:** Vue 3 Composition API in Single-File Components mit den Material-Design-3-Komponenten von Vuetify.

**Vorteile:**
- Offizieller Inertia-Adapter
- Responsives Grid, touchgerecht dimensionierte Bedienelemente und barrierefreie Komponenten ab Werk
- Vertraut

**Nachteile:**
- Die Material-Bildsprache von Vuetify muss angepasst statt frei gestaltet werden
- Major-Upgrades von Vuetify können Migrationen von Komponenten erfordern
- Größere CSS-/JS-Nutzlast als ein Utility-CSS-Ansatz

---

## Teil 2: Quellsprache

### Option A: JavaScript

**Vorteile:**
- Keine Typannotationen zu schreiben oder zu pflegen
- Über den Build hinaus nichts zu prüfen

**Nachteile:**
- Die Struktur der Inertia-Seiten-Props und der browsersicheren Typprojektionen existiert nur implizit im Controller-Code
- Keine Editorunterstützung für Prop- und Payload-Typen

### Option B: TypeScript

**Konzept:** `<script setup lang="ts">` in SFCs und gemeinsame `.ts`-Module für die Typen, die die Inertia-Grenze überqueren.

**Vorteile:**
- Props, Seiten-Payloads und Typprojektionen sind im Quelltext explizit
- Autovervollständigung und Refactoring-Unterstützung im Editor für diese Typen

**Nachteile:**
- Vite entfernt Annotationen nur; erst eine separate Typprüfung (`vue-tsc`) setzt die Typen durch
- Die Typen müssen von Hand mit der PHP-Seite synchron gehalten werden

---

## Entscheidung

Option 4 -- Vue 3 + Vuetify, geschrieben in TypeScript (Option B).

## Begründung

1. Gemessen an den Produktanforderungen sind React + MUI (Option 1) und Vue + Vuetify (Option 4) gleichwertig. Zwischen ihnen entscheidet die Vertrautheit, die für einen einzelnen Entwickler ohne Deadline (ORG-01, ORG-05) der günstigste Weg ist, das Umsetzungsrisiko zu senken.
2. Svelte und der Tailwind-/Headless-Ansatz scheitern unabhängig von der Vertrautheit am Kriterium des Umsetzungsaufwands: Beide überlassen die Komponentenarbeit dem Projekt.
3. Inertia unterstützt Vue offiziell; das Vite-Plugin von Laravel und `@vitejs/plugin-vue` integrieren den Stack in einen einzigen Build (ADR-006); Vuetify wird beim Anwendungsstart registriert.
4. TypeScript macht die Datenstrukturen, die die Inertia-Grenze überqueren, explizit. Sein Hauptnutzen, durchgesetzte Typen, erfordert die separate Typprüfung, die noch fehlt.

## Konsequenzen

- Alle Seiten und Komponenten sind Vue-SFCs mit Vuetify; die Gestaltungsrichtlinien stehen in `DESIGN.md`.
- Typfehler lassen keinen Build fehlschlagen, solange keine Typprüfung ergänzt ist. Das fehlende Gate ist als technische Schuld D-09 erfasst (§ 11.2).
- Bibliotheksversionen dienen der Nachvollziehbarkeit; `package-lock.json` ist maßgeblich.
