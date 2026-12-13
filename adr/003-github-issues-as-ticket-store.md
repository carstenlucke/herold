# GitHub Issues als einzige Ticket-Ablage -- Variantenvergleich

## Kontext

Herold leitet per Sprache aufgenommene Aufgaben an lokale KI-Agenten (Claude Code, OpenCode) weiter.
Der ursprüngliche Entwurf speicherte Tickets lokal (SQLite) und unterhielt parallel ein
Gedächtnissystem für Agenten; GitHub Issues war dabei nur ein Auslieferungskanal. Damit hatte die
Anwendung drei Verantwortlichkeiten: Sprachverarbeitung, Ticketverwaltung und
Agentengedächtnis.

Die Frage: Soll Herold Tickets und Agentengedächtnis selbst verwalten, oder soll es
die Ticket-Ablage vollständig an GitHub delegieren und das Agentengedächtnis auf einen späteren
Zeitpunkt verschieben?

Wesentliche Randbedingungen:
- Herold ist eine Einzelbenutzer-Anwendung, die vor allem mobil für schnelle Spracheingaben genutzt wird
- Lokale KI-Agenten (Claude Code, OpenCode) unterstützen GitHub bereits nativ, entweder über die `gh` CLI, über Plugins oder über MCP
- Die Anwendung soll auf Shared Hosting mit begrenzten Ressourcen laufen (kein Shell-Zugang, FTP-Deployment)
- Das Agentengedächtnis hat grundlegend andere Zugriffsmuster als das Ticketing (hochfrequente Lesezugriffe, strukturierte Abfragen, Volltextsuche)

---

## Option 1: Lokale Ticketverwaltung + Agentengedächtnis in SQLite

**Konzept:** Herold speichert Tickets und Agentengedächtnis in lokalen SQLite-Tabellen. Agenten
interagieren sowohl für Tickets als auch für das Gedächtnis mit der API von Herold (Sanctum-Token-Authentifizierung).
GitHub wird nicht genutzt.

**Vorteile:**
- Eine einzige Datenquelle -- alles in SQLite, konsistente Architektur
- Volle Kontrolle über Datenschema, Abfragen und Workflow-Zustände
- Keine externe Abhängigkeit, keine Rate Limits, offlinefähig
- Einheitliche Agenten-API (ein Endpunkt für Tickets und Gedächtnis)

**Nachteile:**
- Herold muss vollständiges Ticket-CRUD, einen Status-Workflow, einen Audit-Trail und die zugehörige Oberfläche implementieren
- Herold muss Gedächtnis-CRUD, Volltextsuche sowie Filterung nach Geltungsbereich und Kategorie implementieren
- Agenten können ohne Herold keine Tickets anlegen (kein direkter GitHub-Zugriff, keine Weboberfläche als Rückfallebene)
- Erheblicher Entwicklungsaufwand für Funktionen, die vorhandene Werkzeuge (GitHub) bereits bieten
- Herold wird zur Plattform statt zu einem fokussierten Werkzeug

**Aufwand:** Hoch -- Ticketverwaltung, Gedächtnissystem, Agenten-API und zugehörige Oberfläche.

---

## Option 2: GitHub Issues als Ticket-Ablage + lokales Agentengedächtnis

**Konzept:** Herold überträgt verarbeitete Sprachnotizen an GitHub Issues (nur in eine Richtung). Die Ticketverwaltung
findet in GitHub statt. Das Agentengedächtnis verbleibt in der SQLite-Datenbank von Herold
mit einer eigenen API.

**Vorteile:**
- Tickets profitieren von der vorhandenen Infrastruktur von GitHub (Kommentare, Labels, Benachrichtigungen, Weboberfläche)
- Agenten greifen nativ über die `gh` CLI auf Tickets zu -- keine eigene API-Integration nötig
- Herold bietet weiterhin eine strukturierte Gedächtnisablage mit Volltextsuche

**Nachteile:**
- Zwei Systeme für Agenten: Herold-API (Gedächtnis) + GitHub (Tickets)
- Dupliziert Gedächtnismechanismen, die Agenten bereits lokal abdecken (dateibasiertes Gedächtnis, System-Prompts)
- Zusätzlicher Entwicklungsaufwand für einen zentralen Dienst, obwohl dezentrale Lösungen existieren
- Architektonische Inkonsistenz: einige Daten lokal, andere extern

**Aufwand:** Mittel -- GitHub-Integration für Tickets plus Gedächtnissystem.

---

## Option 3: GitHub Issues als Ticket-Ablage, kein Agentengedächtnis (zurückgestellt)

**Konzept:** Herold ist ein fokussierter Dispatcher von Sprache zu GitHub Issue. Es nimmt Audio auf,
transkribiert es, verarbeitet es per LLM und überträgt das Ergebnis als GitHub Issue. Keine lokale
Ticketverwaltung, kein Agentengedächtnis. Agenten interagieren ausschließlich mit GitHub.

Tickets können auch über andere Kanäle entstehen: die GitHub-Weboberfläche, die `gh` CLI,
andere Agenten oder Automatisierungswerkzeuge. Herold ist ein Eingangskanal unter vielen.

**Vorteile:**
- Herold hat eine einzige, klare Verantwortlichkeit: Sprache → GitHub Issue
- Minimale Anwendungskomplexität -- kein Ticket-CRUD, kein Gedächtnissystem, keine Agenten-API
- Agenten nutzen GitHub nativ (`gh issue list/view/comment`) -- keinerlei Einarbeitung
- GitHub liefert Audit-Trail (Issue-Events, Kommentare) und Agentenkommunikation (Kommentare) ohne Zusatzaufwand
- Tickets können aus jeder Quelle entstehen, nicht nur aus Herold
- Deutlich weniger Code zu bauen und zu pflegen
- Ein Agentengedächtnis lässt sich später ergänzen, falls ein echter Bedarf entsteht (YAGNI)

**Nachteile:**
- Externe Abhängigkeit von der GitHub-API (Rate Limits: 5.000/h für authentifizierte Requests)
- Keine Ticket-Erstellung offline (Sprachnotizen werden lokal gespeichert, der GitHub-Push erfordert aber eine Verbindung)
- Labels als Statussystem sind begrenzt (keine Validierung über einen Zustandsautomaten)
- Agenten verwalten ihr Gedächtnis selbst lokal (dateibasiert, System-Prompts) -- keine zentrale Sicht

**Aufwand:** Gering -- Pipeline für die Sprachverarbeitung + GitHub-Push in eine Richtung.

---

## Entscheidung: Option 3 -- GitHub Issues als einzige Ticket-Ablage, Agentengedächtnis zurückgestellt

**Begründung:**

1. **Klare Verantwortlichkeit.** Herold macht eine Sache gut: Spracheingaben unterwegs aufnehmen
   und als strukturiertes GitHub Issue versenden. Es ist ein Eingangskanal, keine
   Projektmanagement-Plattform.

2. **Native Agentenunterstützung.** Claude Code und OpenCode verstehen GitHub Issues
   ab Werk. `gh issue list`, `gh issue view`, `gh issue comment` funktionieren
   ohne jede eigene Integration. Keine Sanctum-Tokens, keine API-Dokumentation,
   keine Einarbeitung.

3. **GitHub als Kommunikationsplattform.** Agenten können Informationen über Issue-Kommentare
   austauschen -- ein transparentes, durchsuchbares Protokoll, das keinerlei Anwendungscode
   erfordert. Der Audit-Trail (wer hat was wann getan) entsteht über das Event-System von GitHub ohne Zusatzaufwand.

4. **Mehrere Eingangskanäle.** Mit GitHub als Ticket-Ablage können Tickets aus Herold
   (Sprache), der GitHub-Weboberfläche (manuell), der `gh` CLI (Terminal) oder jedem anderen
   Werkzeug stammen. Herold muss nicht der einzige Zugangspunkt sein.

5. **Das Agentengedächtnis liegt nicht in der Verantwortung von Herold.** Ein Agentengedächtnis ist wertvoll, doch
   lokale Agenten haben bereits eigene Gedächtnismechanismen (z. B. pflegt Claude Code
   `CLAUDE.md` und ein Verzeichnis `memory/`; andere Agenten lassen sich per Prompt anweisen,
   ein ähnliches dateibasiertes Gedächtnis zu führen). Ein zentraler Gedächtnisdienst in Herold würde
   duplizieren, was Agenten bereits lokal über System-Prompts und dateibasierte
   Konventionen abdecken.

6. **Weniger Code, weniger Fehlerquellen.** Der Wegfall von Ticketverwaltung und Gedächtnis
   beseitigt eine ganze Schicht: keine Ticket-Controller, keine Gedächtnis-Controller,
   kein Gedächtnismodell und keine Migration dafür, keine Routen für eine Agenten-API und keine tokenbasierte
   Authentifizierung von Agenten. Deutlich verkleinerte Codebasis und Angriffsfläche.

**Verworfene Alternativen:**
- **Option 1 (alles lokal):** Zu großer Umfang für einen Einzelbenutzer-Sprach-Dispatcher.
  Baut Funktionalität nach, die GitHub bereits bietet, und macht Herold zum
  einzigen Weg, Tickets anzulegen.
- **Option 2 (Hybrid):** Verringert den Umfang gegenüber Option 1, baut aber einen
  zentralen Gedächtnisdienst, der dupliziert, was Agenten lokal abdecken.
  Zwei Systeme für Agenten (Herold-API + GitHub) erhöhen die Integrationskomplexität
  ohne klaren Nutzen.

**Konsequenzen:**
- Herold speichert Sprachnotizen in SQLite (Audiopfad, Transkript, verarbeitetes Ergebnis, GitHub-Referenz)
- Keine Gedächtnistabelle, keine gedächtnisbezogenen API-Routen
- Keine Controller für die Ticketverwaltung -- kein lokales Ticket-CRUD
- Keine Agenten-API -- Agenten interagieren ausschließlich mit GitHub
- Das Anlegen eines GitHub Issues ist ein Push in eine Richtung -- kein Zurücklesen, keine Synchronisation
- Sprachnotizen behalten nach dem Push Issue-Nummer und URL von GitHub als Referenz
- Einstellungsseite vereinfacht: kein Abschnitt zur Token-Verwaltung
- Die Kommunikation der Agenten findet in Kommentaren zu GitHub Issues statt, nicht in Herold
