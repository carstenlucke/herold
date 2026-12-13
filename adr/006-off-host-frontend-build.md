# Frontend-Build mit Vite außerhalb des Hosts -- Variantenvergleich

## Kontext

Herolds Vue-Browser-Oberfläche muss kompiliert und gebündelt werden. Der Shared-Hosting-Produktionshost betreibt PHP und Apache, stellt aber weder Node.js noch eine verlässliche Build-Umgebung bereit. Releases werden als Dateien per FTPS hochgeladen; das Produktionsartefakt muss daher bereits alles enthalten, was zur Laufzeit benötigt wird.

---

## Option 1: Build auf dem Produktionshost

**Vorteile:**
- Quellcode und generierte Assets werden in der Zielumgebung zusammengestellt
- Kleiner Upload vor dem Build

**Nachteile:**
- Node.js und Paketinstallation stehen auf dem Host nicht zur Verfügung
- Builds wären nicht wiederholbar und würden die Produktion an Ort und Stelle verändern
- Fehlgeschlagene Builds könnten ein unvollständiges Deployment hinterlassen

---

## Option 2: Generierte Assets committen

**Vorteile:**
- Die Produktion braucht keine Build-Werkzeuge
- Releases können das Repository direkt hochladen

**Nachteile:**
- Generierte Dateien erzeugen unübersichtliche Diffs und Merge-Konflikte
- Quellcode und generierte Assets können auseinanderlaufen
- Die Reproduzierbarkeit hängt davon ab, dass Entwickler an den Neu-Build denken

---

## Option 3: Build außerhalb des Hosts und Deployment statischer Assets

**Konzept:** Vite läuft in der Entwicklung und in der CI. Die Release-Automatisierung installiert die per Lockfile fixierten npm-Abhängigkeiten, baut `public/build/` und lädt das Ergebnis zusammen mit der PHP-Anwendung und den Composer-Abhängigkeiten für die Produktion hoch.

**Vorteile:**
- Die Produktion enthält weder eine Node-Laufzeit noch einen Paketmanager
- `npm ci` und das Lockfile liefern einen wiederholbaren Satz an Abhängigkeiten
- Die CI kann Quellcode zurückweisen, der sich nicht bauen lässt
- Generierte Assets bleiben außerhalb der Versionsverwaltung

**Nachteile:**
- Die Release-Automatisierung ist dafür verantwortlich, ein vollständiges Artefakt zusammenzustellen
- Die Entwicklung nutzt einen Vite-Server, die Produktion statische Assets
- Upgrades von Node/Vite können die Release-Pipeline beeinträchtigen

---

## Entscheidung: Option 3 -- Build außerhalb des Hosts mit Vite

Vite ist Herolds Build-Werkzeug für das Frontend. Node.js ist ausschließlich eine Abhängigkeit für Entwicklung und CI. Die Produktion erhält die generierten Assets unter `public/build/`; sie führt niemals Node.js oder Vite aus.

## Begründung

1. Der Zielhost kann und soll keine Frontend-Assets bauen.
2. Ein Build aus den Lockfiles in der CI liefert ein deterministisches Gate vor dem Deployment.
3. Generierte Ausgaben außerhalb von Git zu halten verhindert, dass Quellcode und Build in Commits auseinanderlaufen.
4. Vite ist der Standard-Integrationspunkt für den gewählten Laravel/Vue-Stack und stellt den HMR-Server für die Entwicklung bereit.

## Konsequenzen

- In der lokalen Entwicklung läuft der Vite-Server im Compose-Service `node`.
- Die CI führt `npm ci` und `npm run build` aus; ein fehlgeschlagener Build blockiert die Auslieferung.
- Getaggte Releases bauen die Assets, bevor die FTPS-Spiegelung beginnt.
- `public/build/` ist Teil des Deployment-Artefakts; `node_modules/`, Paketmanifeste, die Vite-Konfiguration und die Node-Laufzeit werden in der Produktion nicht benötigt.
- Die Versionen von Node, Vite, Vue und Plugins werden über `package.json` und `package-lock.json` gesteuert; Versions-Upgrades sind Routinewartung, sofern sie diese Build-Grenze nicht verändern.
- Vite lässt sich ersetzen, ohne die Laufzeitarchitektur zu ändern, solange der Ersatz weiterhin statische Assets außerhalb des Hosts erzeugt.
