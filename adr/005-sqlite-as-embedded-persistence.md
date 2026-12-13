# SQLite als eingebettete Persistenz -- Variantenvergleich

## Kontext

Herold braucht dauerhafte Speicherung für einen Anwender, den Zustand der Sprachnotizen, Sessions und die Referenzen auf ausgehende Issues. Die Produktion läuft auf Shared Hosting, ohne Budget und ohne betrieblichen Spielraum für einen separaten Datenbankserver. Die Spezifikation verlangt daher eine Datenbank mit geringem Betriebsaufwand, schreibt aber kein Datenbankprodukt vor.

Audiodaten verbleiben im privaten Dateisystem; diese Entscheidung betrifft die relationalen Anwendungsdaten.

---

## Option 1: Server-Datenbank (PostgreSQL oder MySQL)

**Vorteile:**
- Gutes Verhalten bei nebenläufigen Schreibzugriffen
- Ausgereifte Möglichkeiten für Fernadministration und Replikation
- Vertrauter Skalierungspfad

**Nachteile:**
- Erfordert einen separat bereitgestellten Dienst, Zugangsdaten und einen eigenen Backup-Lebenszyklus
- Fügt einer Einzelbenutzeranwendung betriebliche Abhängigkeiten hinzu
- Überschreitet die Randbedingung des geringen Betriebsaufwands und die verfügbaren Hosting-Annahmen

---

## Option 2: Von der Anwendung verwaltete JSON- oder Flat Files

**Vorteile:**
- Keine Datenbank-Engine
- Dateien lassen sich leicht einsehen und kopieren

**Nachteile:**
- Die Anwendung muss Sperren, Transaktionen, Indizes und Schemaentwicklung selbst implementieren
- Konsistenz über Datensätze hinweg und nebenläufige Requests werden zu Belangen der Anwendung
- Laravels Unterstützung für Migrationen und Eloquent bliebe ungenutzt

---

## Option 3: SQLite

**Vorteile:**
- Im PHP-Prozess eingebettet; kein Datenbankserver und keine Datenbank-Zugangsdaten
- Relationale Constraints, Transaktionen, Indizes und Migrationen
- Eine einzige portable, persistente Datei
- Native Unterstützung durch Laravel/Eloquent
- Ausreichend für die Schreiblast eines Einzelanwenders

**Nachteile:**
- Nebenläufige Schreibzugriffe werden auf Dateiebene serialisiert
- Die Dauerhaftigkeit hängt vom Dateisystem des Hosters und den Backups des Anwenders ab
- Die Datenbankdatei muss sorgfältig von der Spiegelung beim Deployment ausgenommen werden

---

## Entscheidung: Option 3 -- SQLite

SQLite ist Herolds einzige Anwendungsdatenbank. Die Produktionsdatenbank ist eine persistente Datei unter `database/data/database.sqlite`; in der Entwicklung wird das entsprechende Verzeichnis per Bind-Mount eingebunden. Schemaänderungen werden als Laravel-Migrationen ausgeliefert.

## Begründung

1. SQLite erfüllt die vorgegebene Randbedingung einer Datenbank mit geringem Betriebsaufwand, ohne Datenbankverhalten im Anwendungscode nachzubauen.
2. Ein einzelner Anwender erzeugt nur minimale nebenläufige Schreiblast; eine Server-Datenbank brächte daher Betriebsaufwand ohne nennenswerten Nutzen.
3. Laravel bietet erstklassige SQLite-Unterstützung für Eloquent, Migrationen, Sessions, Cache und Tests.
4. Die Form einer einzigen Datei passt zu den persistenten Dateibereichen des Hosts und ermöglicht Backups außerhalb der Anwendung (Out-of-Band).

## Konsequenzen

- Es werden weder ein Datenbankserver noch eine Netzwerkverbindung oder Datenbank-Zugangsdaten benötigt.
- Fremdschlüssel und Schema-Constraints bleiben aktiviert. Die Invariante „genau ein Anwender“ wird zusätzlich durch den Datenbank-Trigger `enforce_users_singleton` durchgesetzt und gilt damit auch für neue Aufrufpfade in der Anwendung.
- Journal- und Transaktionseinstellungen verwenden die Standardwerte von Laravel/SQLite, solange betriebliche Erfahrungen keine explizite Abweichung rechtfertigen; die Architektur setzt keinen WAL-Modus voraus.
- Die Release-Spiegelung darf `database/data/` niemals überschreiben oder löschen.
- Migrationen in der Produktion führt der Anwender über `php artisan migrate --force` aus; sie werden weder im Pfad eines HTTP-Requests noch im Deployment-Workflow ausgeführt.
- Backups müssen die SQLite-Datenbank zusammen mit den Audiodateien und der `.env` umfassen; `scripts/backup.sh` ist das aktuelle Werkzeug des Anwenders dafür.
- Höhere Nebenläufigkeit beim Schreiben, Mehrbenutzerbetrieb oder Probleme mit Dateisperren im Dateisystem würden eine Überprüfung dieses ADR auslösen.
