# Parität von Entwicklung und Produktion -- Variantenvergleich

## Kontext

Herold läuft in der Produktion auf Shared Hosting (natives PHP, Apache, FTP-Deployment,
eingeschränkter SSH-Zugang). Die lokale Entwicklung nutzt Docker Compose. Zwei
zusammenhängende Fragen müssen gemeinsam beantwortet werden:

1. **Wie genau soll das Docker-Setup die Produktion nachbilden?**
   Unterschiede zwischen Entwicklung und Produktion sind eine häufige Quelle von Fehlern,
   die erst nach dem Deployment zutage treten. Für einen einzelnen Entwickler, der per FTP
   deployt und auf dem Server nicht debuggen kann, ist es entscheidend, diese Unterschiede
   zu minimieren.

2. **Soll die Sprachverarbeitung synchron oder über eine asynchrone Queue laufen?**
   Die Verarbeitungs-Pipeline (Whisper-Transkription, LLM-Vorverarbeitung, GitHub-Push)
   dauert ca. 10–30 Sekunden. Eine asynchrone Queue würde in Entwicklung und Produktion
   einen Worker-Mechanismus erfordern -- und damit die Komplexität der Infrastruktur erhöhen.

Diese Fragen sind gekoppelt: Die Wahl zwischen synchron und asynchron bestimmt unmittelbar,
ob in beiden Umgebungen eine Cron-Infrastruktur nötig ist.

---

## Option 1: Docker mit nginx + PHP-FPM + dauerhaft laufendem Queue-Worker

**Konzept:** Übliches Docker-Setup mit getrennten Containern für nginx und PHP-FPM.
Die Queue läuft als dauerhafter Prozess `php artisan queue:work`.

```yaml
services:
  app:    # PHP-FPM
  nginx:  # Webserver
  queue:  # php artisan queue:work (persistent)
  node:   # Vite dev server
```

**Vorteile:**
- Verbreitetes Docker-Muster, viele Tutorials und Beispiele
- Die Queue verarbeitet Jobs sofort (keine Verzögerung)
- Nicht blockierende Oberfläche während der Verarbeitung

**Nachteile:**
- Die Produktion nutzt Apache, nicht nginx -- andere Rewrite-Regeln, andere Konfiguration
- Die Produktion kann keine dauerhaft laufenden Prozesse betreiben (Shared Hosting)
- `.htaccess` (Apache) wird in der Entwicklung nicht getestet, ist in der Produktion aber erforderlich
- nginx.conf ist reine Entwicklungskonfiguration, die zusätzlichen Wartungsaufwand verursacht
- Zwei wesentliche Unterschiede zwischen Entwicklung und Produktion (Webserver + Queue-Mechanismus)
- 4 Container für eine Einzelbenutzer-Anwendung

**Aufwand:** Mittel. Erfordert nginx.conf, eine separate PHP-FPM-Konfiguration und Job-Klassen.

---

## Option 2: Docker mit Apache + Cron-basierter Queue

**Konzept:** Verwendung des Images `php:8.5-apache`. Die Queue nutzt Cron + `php artisan schedule:run`.
Ein HTTP-Cron-Endpunkt mit Basic Auth übernimmt die Queue-Verarbeitung in der Produktion
(Shared Hosting bietet keinen Zugriff auf `crontab`).

```yaml
services:
  app:    # PHP 8.5 + Apache (like prod)
  cron:   # crond → schedule:run (like prod)
  node:   # Vite dev server (dev only)
```

**Vorteile:**
- Entwicklung und Produktion sind identisch: gleicher Webserver, gleicher Queue-Mechanismus, gleiche `.htaccess`
- `.htaccess` wird in der Entwicklung getestet, weil dort Apache läuft
- Keine nginx.conf zu pflegen

**Nachteile:**
- Die Queue hat bis zu 1 Minute Verzögerung (Cron-Intervall)
- Erfordert einen Cron-Docker-Service + HTTP-Cron-Endpunkt + Basic-Auth-Middleware
- Job-Klassen, Status-Polling und ein NoteStatus-Enum mit 8 Zuständen für die asynchrone Verfolgung
- `CronController` + Middleware `VerifyCronAuth` -- ein Workaround für Einschränkungen des Hostings
- `php:8.5-apache` ist ein größeres Image als Alpine-basierte Alternativen
- 3 Container, zusätzliche Infrastruktur für eine Einzelbenutzer-Demo-Anwendung

**Aufwand:** Mittel. Einfacher als Option 1, doch Cron + HTTP-Endpunkt erhöhen die Komplexität.

---

## Option 3: Docker mit Apache + synchroner Verarbeitung

**Konzept:** Verwendung des Images `php:8.5-apache` für die Apache-Parität. Die gesamte Verarbeitung
(Transkription, LLM, GitHub-Push) läuft synchron im HTTP-Request.
Keine Queue, kein Cron, kein Worker.

```yaml
services:
  app:    # PHP 8.5 + Apache (like prod)
  node:   # Vite dev server (dev only)
```

**Vorteile:**
- Apache-Parität zwischen Entwicklung und Produktion (gleiche `.htaccess`, gleiche Rewrite-Regeln)
- Überhaupt keine Queue-Infrastruktur -- kein Cron-Service, kein HTTP-Cron-Endpunkt,
  kein `CronController`, keine Job-Klassen, kein Status-Polling
- NoteStatus vereinfacht auf 4 Zustände (`recorded`, `processed`, `sent`, `error`)
- 2 Container -- minimales Setup
- Fehler zeigen sich sofort in der Antwort (kein Debugging fehlgeschlagener Jobs)
- Keine Cron-Konfiguration auf dem Shared Hosting nötig
- Drastisch weniger Code zu bauen und zu pflegen

**Nachteile:**
- Blockierender Request: Der Anwender wartet ca. 10–30 Sekunden auf die gesamte Pipeline
- Timeout-Risiko für den HTTP-Request bei langsamen Verbindungen oder großen Audiodateien
- Keine automatische Wiederholung bei Fehlern -- der Anwender muss manuell erneut auslösen
- Nicht skalierbar für Mehrbenutzer- oder Hochlastszenarien

**Aufwand:** Gering. Direkte Service-Aufrufe in den Controllern, einfache Fehlerbehandlung.

---

## Option 4: Native lokale Entwicklung (ohne Docker)

**Konzept:** PHP 8.5, Composer und Node.js lokal installieren. `php artisan serve` verwenden.

**Vorteile:**
- So nah wie möglich an der Produktion (natives PHP)
- Kein Docker-Overhead

**Nachteile:**
- Erfordert eine lokale Installation von PHP 8.5, Composer und Node.js
- Ein anderes Betriebssystem (macOS gegenüber Linux beim Hosting) kann subtile Probleme verursachen
- Nicht über Rechner hinweg reproduzierbar

**Aufwand:** Gering bei der Einrichtung, aber höherer laufender Wartungsaufwand.

---

## Entscheidung: Option 3 -- Docker Compose mit Apache + synchroner Verarbeitung

**Begründung:**

1. **Apache-Parität dort, wo es darauf ankommt.** Der Produktions-Webserver ist Apache mit
   Rewrite-Regeln in `.htaccess`. Dasselbe Image `php:8.5-apache` in der Entwicklung
   stellt sicher, dass diese Regeln vor dem FTP-Deployment getestet werden. Das beseitigt
   die häufigste Klasse von Deployment-Fehlern auf Shared Hosting.

2. **Synchron genügt.** Herold ist ein Einzelbenutzer-Demoprojekt.
   Die Wartezeit von ca. 10–30 Sekunden für die Verarbeitungs-Pipeline ist mit
   einer Ladeanzeige akzeptabel. Es gibt keine gleichzeitige Nutzung, die von
   Hintergrundverarbeitung profitieren würde.

3. **Cron-Infrastruktur ist unverhältnismäßig.** Eine asynchrone Queue würde erfordern:
   einen Cron-Docker-Service, einen HTTP-Cron-Endpunkt mit Basic Auth (weil
   Shared Hosting kein `crontab` bietet), einen `CronController` mit Authentifizierungs-Middleware,
   drei Job-Klassen, Status-Polling im Frontend und ein Enum mit 8 Zuständen zur
   Verfolgung des Job-Fortschritts. Das ist erhebliche Infrastruktur für ein Merkmal
   (nicht blockierende Oberfläche), das im Einzelbenutzerkontext kaum Nutzen bringt.

4. **Minimales Setup.** Zwei Docker-Services (`app` + `node`), keine Cron-Konfiguration
   auf Seiten des Hostings, keine Umgebungsvariablen `CRON_USER`/`CRON_PASSWORD`.
   Das einfachste Setup, das Parität von Entwicklung und Produktion erreicht.

5. **Zukunftsfähig.** Entwickelt sich Herold über das Demo-Stadium hinaus, lässt sich
   das Queue-System nachträglich einführen. Die Service-Schicht (`AIService`, `GitHubService`,
   `PreprocessingService`) bleibt unverändert -- nur der aufrufende Kontext
   ändert sich (Controller → Job).

**Verworfene Alternativen:**
- **Option 1 (nginx + Worker):** Zwei Unterschiede zwischen Entwicklung und Produktion (Webserver + Queue)
  ohne ausgleichenden Nutzen. Dauerhaft laufende Worker sind auf Shared Hosting
  nicht verfügbar.
- **Option 2 (Apache + Cron):** Erreicht volle Parität von Entwicklung und Produktion, doch die
  Cron-Infrastruktur ist für eine Einzelbenutzer-Demo unverhältnismäßig. Der HTTP-Cron-Workaround
  für Shared Hosting fügt Code hinzu, der einzig dazu dient, Einschränkungen der Plattform
  auszugleichen.
- **Option 4 (nativ):** Erfordert die lokale Installation einer bestimmten PHP-Version.
  Nicht über Rechner hinweg reproduzierbar.

**Konsequenzen:**
- Das Dockerfile nutzt das Basis-Image `php:8.5-apache`, ohne installiertes `cron`-Paket
- `docker-compose.yml` hat 2 Services: `app` und `node`
- Kein Anwendungs-Scheduler und kein Befehl zur Queue-Verarbeitung; die mitgelieferte `routes/console.php` hat mit der Verarbeitungs-Pipeline nichts zu tun
- Kein Endpunkt `/cron/work`, kein `CronController`, keine Middleware `VerifyCronAuth`
- Keine Job-Klassen -- Controller rufen Services direkt auf
- `NoteStatus` hat 4 Werte: `recorded`, `processed`, `sent`, `error`
- Das Frontend zeigt während der synchronen Verarbeitung eine Ladeanzeige
- `QUEUE_CONNECTION=sync` in der `.env` der Produktion
- Keine Umgebungsvariablen `CRON_USER`/`CRON_PASSWORD`
