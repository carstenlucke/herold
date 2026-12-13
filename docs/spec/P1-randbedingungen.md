# P1 — Projektrandbedingungen (Anhang)

Ausführliche vorgegebene Randbedingungen, auf die [`P1-ziele-rahmenbedingungen.md`](P1-ziele-rahmenbedingungen.md) § P1.5 verweist. Randbedingungen legen den nicht verhandelbaren Lösungsraum fest — sie sind von den nichtfunktionalen Anforderungen zu unterscheiden (siehe [`N1-nichtfunktional.md`](N1-nichtfunktional.md)).

Grundlage ist das [Volere Requirements Specification Template](https://www.volere.org/templates/volere-requirements-specification-template/), Abschnitt 3 — Vorgegebene Randbedingungen (Robertson & Robertson). Aufgenommen sind nur die für Herold relevanten Abschnitte.

Dieser Anhang erfasst nur Randbedingungen, die von außen vorgegeben oder auf Spezifikationsebene aus anderen Gründen nicht verhandelbar sind. Die serverseitige Sprache ist keine Wahl: Sie ist durch die Laufzeitumgebung festgelegt, die der Host bereitstellt (CON-3b-01). Technologieentscheidungen innerhalb dieser Laufzeitumgebung (Framework, UI-Stack, Datenbankprodukt, Build-Toolchain, Werkzeuge für die lokale Entwicklung, Versionen der Abhängigkeiten) sind *Entwurfsentscheidungen*, die innerhalb des Randbedingungsraums getroffen werden, und gehören nach [`docs/arch/`](../arch/); architektonisch bedeutsame Entscheidungen und ihre Begründung sind in [Kapitel 9 — Architekturentscheidungen](../arch/A09-architekturentscheidungen.md) festgehalten.

---

## 3a. Lösungsrandbedingungen

### CON-3a-03: Ressourcenschonende Datenbank

Das System verwendet eine Datenbanktechnologie, die keinen nennenswerten Deployment-Aufwand und nur minimalen Betriebsaufwand verursacht — kein separater Datenbankserver, der installiert, betrieben, überwacht oder Out-of-Band gesichert werden müsste; kein Dienst zur Schemaverwaltung; kein zusätzlicher Speicher für Zugangsdaten. Das konkrete Produkt ist eine Frage der Architektur.

**Begründung:** Herold läuft auf Shared Hosting (CON-3b-01) für einen einzigen Anwender (CON-3a-04). Ein eigener Datenbankserver würde den Betriebsaufwand dominieren und die eigentliche Arbeitslast weit übertreffen.

### CON-3a-04: Einzelbenutzersystem

Herold unterstützt genau ein Anwenderkonto. Mehrbenutzer-, Mehrmandanten- und Agentenkontenmodelle liegen außerhalb des Umfangs. Wie die Eigenschaft einer einzigen Instanz durchgesetzt wird, ist eine Frage der Architektur.

**Begründung:** Herold ist ein persönliches Werkzeug für einen einzigen Anwender. Mehrbenutzerbetrieb brächte zusätzliche Komplexität bei der Authentifizierung (Rollen, Berechtigungen, Kontenverwaltung) ohne jeden Nutzen. Agenten interagieren mit GitHub, nicht mit Herold (siehe CON-3c-03).

---

## 3b. Implementierungsumgebung

### CON-3b-01: Shared Hosting (Produktion)

Die Produktionsumgebung ist ein Shared Hosting. Der Host stellt bereit:

- einen Apache-Webserver mit verzeichnisbezogener Konfiguration
- PHP als einzige serverseitige Sprachlaufzeit, aufgerufen je HTTP-Anfrage; die Version legt der Hosting-Anbieter fest

Die Anwendung muss innerhalb der folgenden Einschränkungen laufen:

- keine Container-Laufzeitumgebung
- keine langlaufenden Prozesse, kein Queue-Worker, keine zeitgesteuerten Jobs
- keine Build-Toolchain auf dem Host — Release-Artefakte müssen lauffähig ankommen
- HTTPS, bereitgestellt vom Hosting-Anbieter
- Out-of-Band-Schreibzugriff auf die Dateiablage des Hosts für das Deployment und für den Wiederherstellungskanal von [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen)
- optional ein eingeschränkter Shell-Zugang ausschließlich für einmalige Wartungsarbeiten

Die Anwendung darf von keiner der fehlenden Einrichtungen abhängen.

**Begründung:** Vorhandene Hosting-Infrastruktur; kein Budget für einen eigenen Server (CON-3g-01).

---

## 3c. Partner- oder Kooperationsanwendungen

### CON-3c-01: OpenAI-APIs (Sprache-zu-Text und Chat Completion)

Die Audio-Transkription nutzt die OpenAI Whisper API, die Textvorverarbeitung die OpenAI Chat Completion API. Beide sind als externe KI-Anbieter des Systems vorgegeben. Anbieterspezifisches muss auf eine einzige Integrationsgrenze beschränkt bleiben, damit ein späterer Anbieterwechsel keinen anderen Teil des Systems berührt; wie das erreicht wird, ist eine Frage der Architektur.

**Begründung:** Whisper liefert hochwertige Transkriptionen deutscher Sprache; Chat Completion ist die passende Schnittstelle für die Textgenerierung. Die Isolation des Anbieters schützt den Rest des Systems vor späteren Anbieterwechseln.

### CON-3c-02: GitHub Issues API

Tickets werden als GitHub Issues in einem privaten Repository abgelegt. Der Zugriff erfolgt mit einem fine-grained Personal Access Token (PAT), das auf das Lesen und Schreiben von Issues eines einzigen Repositorys beschränkt ist.

**Begründung:** GitHub Issues bietet ein strukturiertes, per API zugängliches Ticketsystem, das lokale Agenten über die eigenen Werkzeuge von GitHub nutzen können.

### CON-3c-03: Lokale KI-Agenten (Claude Code, OpenCode, …)

Lokale Coding-Agenten beziehen Tickets ausschließlich über die eigenen Schnittstellen von GitHub. Agenten interagieren nicht direkt mit Herold — Herold ist ein Einweg-Dispatcher von Sprachnotizen zu Issues. Agenten verwalten ihr Gedächtnis selbst und lokal.

**Begründung:** Agenten bringen bereits native GitHub-Unterstützung mit. Es braucht keine eigene API, keine von Herold ausgestellten Zugangsdaten für Agenten und kein Onboarding von Agenten.

---

## 3e. Erwartete Arbeitsumgebung

### CON-3e-01: Mobil und Desktop gleichermaßen unterstützt

Die Anwendung wird sowohl vom Smartphone (Sprachaufnahme unterwegs) als auch vom Desktop (Durchsicht, Bearbeitung, Konfiguration) aus bedient. Keiner der beiden Kontexte hat Vorrang vor dem anderen.

**Begründung:** Spracheingabe ist auf einem Mobilgerät am natürlichsten, während Durchsicht und Bearbeitung von einem größeren Bildschirm profitieren. Beide Abläufe sind zentral für die Arbeitsweise des Anwenders.

---

## 3f. Zeitplan

Keine Frist. Persönliches Projekt, schrittweise entwickelt.

---

## 3g. Budget

### CON-3g-01: Vorhandenes Hosting

Kein Budget für eigene Server oder verwaltete Cloud-Infrastruktur. Die Produktion läuft auf dem vorhandenen Shared Hosting.

**Begründung:** Siehe CON-3b-01.

### CON-3g-02: API-Kosten

Die Nutzung der OpenAI-API (Whisper + Chat Completion) verursacht Kosten pro Anfrage. Maßnahmen zur Kostenoptimierung sind nicht geplant — das Volumen ist gering (ein einzelner Benutzer).
