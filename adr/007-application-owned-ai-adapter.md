# Anwendungseigener KI-Adapter über Laravel HTTP -- Variantenvergleich

## Kontext

Herold ruft zwei OpenAI-Operationen auf: Audiotranskription und strukturierte Chat-Generierung. Die Spezifikation schreibt die aktuellen OpenAI-Nachbarsysteme vor und verlangt zugleich, dass jede Integrations-Nahtstelle austauschbar bleibt, ohne Controller, Modelle oder die Oberfläche zu ändern.

Die Entscheidung betrifft die Frage, wo das anbieterspezifische Wissen über Endpunkte, Authentifizierung, Requests und Responses angesiedelt ist. Sie ist getrennt von der Wahl von OpenAI als aktuellem Anbieter.

---

## Option 1: Laravel AI SDK (`laravel/ai`)

**Vorteile:**
- Offizielle Laravel-Integration
- Potenziell gemeinsame Abstraktionen über KI-Anbieter und -Fähigkeiten hinweg
- Weniger direkte Behandlung von Endpunkten und Payloads im Anwendungscode

**Nachteile:**
- Fügt eine Abhängigkeit hinzu, deren Funktionsumfang und API-Lebenszyklus beide benötigten Nahtstellen abdecken müssen
- Eine generische SDK-Abstraktion passt möglicherweise nicht gleich gut zu den Details von Transkription und strukturierter Ausgabe
- Für die Austauschbarkeit des Anbieters bräuchte es weiterhin eine Nahtstelle zur Anwendung, um SDK-Typen aus der Pipeline herauszuhalten

---

## Option 2: Anbieter-SDK

**Vorteile:**
- Vom Anbieter gepflegte Request- und Response-Typen
- Änderungen an Endpunkten fängt womöglich das SDK ab

**Nachteile:**
- Koppelt den Anwendungscode an anbieterspezifische Typen und den Release-Rhythmus des Anbieters
- Erfüllt für sich genommen nicht die Anforderung an die Austauschbarkeit des Anbieters
- Fügt für zwei kleine Integrationsflächen eine Abhängigkeit hinzu

---

## Option 3: Laravel-HTTP-Client hinter einem anwendungseigenen Adapter

**Konzept:** `AIService` stellt der Anwendung Methoden für Transkription und Generierung bereit. Nur dieser Adapter kennt die OpenAI-URLs, die Bearer-Authentifizierung, die Struktur der Payloads, die Validierung der Responses und die Timeouts. Für den Transport nutzt er Laravels vorhandene `Http`-Facade.

**Vorteile:**
- Keine zusätzliche Laufzeitabhängigkeit
- Exakte Kontrolle über beide API-Verträge und die Fehlersemantik
- Das Wissen über den Anbieter ist auf einen einzigen Adapter beschränkt
- Tests können den Adapter an der Container-Grenze ersetzen

**Nachteile:**
- Herold verantwortet die Pflege von Endpunkten und Payloads
- Abweichungen im Anbietervertrag werden durch Tests oder Laufzeitfehler erkannt, statt von einem SDK abgefangen zu werden
- Ein Anbieterwechsel erfordert, die Interna des Adapters zu ersetzen, statt nur einen Konfigurationswert des SDK zu ändern

---

## Entscheidung: Option 3 -- Anwendungseigener Adapter über Laravel HTTP

Die aktuelle OpenAI-Integration nutzt Laravels HTTP-Client innerhalb von `AIService`. Controller und Fach-Services hängen nur von den Methoden ab, die der Adapter der Anwendung anbietet, und bauen niemals selbst Anbieter-Requests auf.

## Begründung

1. Herold hat nur zwei kleine, explizite KI-Integrations-Nahtstellen.
2. Der vorhandene Laravel-HTTP-Client bietet bereits Authentifizierung, Multipart-Uploads, JSON-Requests, Timeouts und Testunterstützung.
3. Die Austauschbarkeit des Anbieters ergibt sich aus der Position und dem Vertrag von `AIService`, nicht daraus, ein generisches SDK in der gesamten Anwendung offenzulegen.
4. Die direkte Integration hält die Validierung der Response-Struktur und das Fehlerverhalten sichtbar und unter der Kontrolle der Anwendung.
5. Die Einführung eines SDK lohnt sich nur, wenn es nachweislich beide Nahtstellen unterstützt und dabei diese Grenze wahrt.

## Konsequenzen

- `AIService` ist die einzige Klasse, die OpenAI-Endpunkte und Payload-Formate kennen darf.
- API-Zugangsdaten bleiben serverseitige Konfiguration und werden im Adapter angehängt.
- Transport- und Response-Fehler werden zu Exceptions, die die vorhandene Fehlerbehandlung der Verarbeitungs-Pipeline für eine manuelle Wiederholung festhält.
- Modellbezeichner sind derzeit im Adapter fest codiert; das ist eine eigene technische Schuld zulasten der Austauschbarkeit, erfasst als R-07/D-07(e).
- `laravel/ai` ist weder installiert noch als Abhängigkeit vorausgesetzt. Die Migration wird in [GitHub-Issue #41](https://github.com/carstenlucke/herold/issues/41) verfolgt; ihre Übernahme würde diesen ADR ergänzen oder ablösen.
- Automatisierte Tests ersetzen weiterhin den Anwendungsadapter, statt SDK- oder Anbietertypen zu den Aufrufern durchsickern zu lassen.
