# 1 Einführung und Ziele

Herold ist ein Dispatcher für einen einzelnen Benutzer, der Sprache in Issues überführt: Der Anwender nimmt im Browser eine Sprachnotiz auf; das System transkribiert sie, leitet daraus ein strukturiertes Ticket ab und überträgt das Ergebnis als GitHub Issue in ein privates Repository, wo lokale KI-Coding-Agenten es aufgreifen.

Dieses Kapitel fasst die Anforderungen und Qualitätsziele zusammen, die den Rahmen der Architektur bilden. Die maßgebliche Anforderungsspezifikation liegt unter [`../spec/`](../spec/); sie wird hier referenziert, nicht dupliziert.

---

## 1.1 Aufgabenstellung

Der funktionale Kern in einem Absatz: Der Anwender authentifiziert sich mit API-Schlüssel und TOTP, wählt einen Nachrichtentyp, nimmt im Browser Audio auf und reicht die Notiz ein. Herold transkribiert das Audio mit OpenAI Whisper, generiert mit einem OpenAI-Chatmodell und dem typspezifischen Vorverarbeitungs-Prompt einen strukturierten Titel und einen Markdown-Body, lässt den Anwender das Ergebnis prüfen und bearbeiten und legt schließlich ein GitHub Issue mit dem Label des Typs an. Die Pipeline läuft synchron innerhalb des HTTP-Requests — es gibt keine Queue, keinen Cron, keinen Worker.

Maßgebliche Quellen:

- Mission, Geschäftsziele, Umfang (im Umfang / außerhalb des Umfangs), Erfolgskriterien, Annahmen und Risiken: [`../spec/P1-ziele-rahmenbedingungen.md`](../spec/P1-ziele-rahmenbedingungen.md).
- Durchgängiger Geschäftsprozess: [`../spec/F1-geschaeftsprozesse.md`](../spec/F1-geschaeftsprozesse.md).
- Anwendungsfälle (UC-01 … UC-12): [`../spec/F2-anwendungsfaelle.md`](../spec/F2-anwendungsfaelle.md).
- Anwendungsfunktionen: [`../spec/F3-anwendungsfunktionen.md`](../spec/F3-anwendungsfunktionen.md).
- Nichtfunktionale Anforderungen (Volere 10–17, mit Abnahmekriterien): [`../spec/N1-nichtfunktional.md`](../spec/N1-nichtfunktional.md).

---

## 1.2 Qualitätsziele

Die wichtigsten Qualitätsziele, die die Architekturentscheidungen treiben. Jedes Ziel verbindet das auslösende Geschäftsziel bzw. die auslösende Randbedingung in der Spezifikation mit der architektonischen Umsetzung in den folgenden Kapiteln. Detaillierte nichtfunktionale Anforderungen mit Abnahmekriterien stehen in [`../spec/N1-nichtfunktional.md`](../spec/N1-nichtfunktional.md), Architekturentscheidungen in [`A09-architekturentscheidungen.md`](A09-architekturentscheidungen.md).

| ID | Qualitätsziel | ISO-25010-Kategorie | Szenario / Maß | Getrieben durch |
|----|--------------|---------------------|---------------------|-----------|
| QG-01 | **Geringer Betriebsaufwand** — eine einzige Deployment-Einheit auf Standard-Shared-Hosting; in Produktion keine Queue, kein Cron, keine Container-Laufzeit. | Wartbarkeit / Übertragbarkeit | Die Anwendung lässt sich durch Upload der Build-Artefakte per FTP deployen und arbeitet ohne geplante Jobs oder Hintergrund-Worker korrekt. | [G-03](../spec/P1-ziele-rahmenbedingungen.md#p12-geschäftsziele), [CON-3b-01](../spec/P1-randbedingungen.md#con-3b-01-shared-hosting-produktion), [NFR-13b-01](../spec/N1-nichtfunktional.md#13b-erwartete-technologische-umgebung), [ADR-002](A09-architekturentscheidungen.md) |
| QG-02 | **Synchrone Reaktionsfähigkeit** — die Ende-zu-Ende-Latenz wird von externen API-Aufrufen bestimmt, ohne zusätzliche Verzögerung durch Polling oder Queue. | Leistungseffizienz | Nach „Process“ kommt die Antwort (oder ein Fehler) bei einer Notiz mit bis zu ca. 2 Minuten Audio innerhalb von 30 s zurück; währenddessen ist durchgehend eine Ladeanzeige sichtbar. | [SC-02](../spec/P1-ziele-rahmenbedingungen.md#p16-erfolgskriterien), [NFR-12a-01](../spec/N1-nichtfunktional.md#12a-anforderungen-an-geschwindigkeit-und-latenz), [NFR-12d-01](../spec/N1-nichtfunktional.md#12d-anforderungen-an-zuverlässigkeit-und-verfügbarkeit) |
| QG-03 | **Konfigurationsgetriebene Erweiterbarkeit der Nachrichtentypen** — ein neuer Nachrichtentyp ist eine Konfigurationsänderung, keine Codeänderung. | Wartbarkeit | Für einen bereits auf Spezifikationsebene deklarierten `MessageTypeDT`-Wert lassen sich Label, Icon, GitHub-Label und Vorverarbeitungs-Prompt jeweils allein in der Host-Konfiguration anpassen, ohne Anwendungscode zu ändern. | [G-04](../spec/P1-ziele-rahmenbedingungen.md#p12-geschäftsziele), [SC-03](../spec/P1-ziele-rahmenbedingungen.md#p16-erfolgskriterien), [NFR-14a-01](../spec/N1-nichtfunktional.md#14a-wartungsanforderungen), [N2](../spec/N2-querschnittskonzepte.md) |
| QG-04 | **Austauschbarkeit des KI-Anbieters** — der Wechsel des KI-Anbieters ist eine lokale Änderung, beschränkt auf die Integrationsstelle je Nachbarsystem. | Übertragbarkeit | Der Ersatz von OpenAI durch einen anderen Anbieter erfordert nur Änderungen an der Integrationsstelle für die Transkription und für die Inhaltsgenerierung sowie an der Host-Konfiguration. | [NFR-14c-01](../spec/N1-nichtfunktional.md#14c-anforderungen-an-die-anpassbarkeit) |
| QG-05 | **Sicherheit für den Einzelbenutzer** — Zwei-Faktor-Authentifizierung im Browser, Geheimnisse nur auf dem Server, Bereinigung nicht vertrauenswürdiger Inhalte an jeder Versandgrenze. | Sicherheit | Ohne beide Faktoren wird der Zugang verweigert; keine Zugangsdaten externer APIs sind im Browser einsehbar; in Transkripte eingeschleustes Markup erscheint im versendeten Issue wirkungslos. | [NFR-15a-01](../spec/N1-nichtfunktional.md#15a-zugriffsanforderungen), [NFR-15b-01](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen), [NFR-15b-04](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen), [N2.4](../spec/N2-querschnittskonzepte.md), [N2.7](../spec/N2-querschnittskonzepte.md), [N2.8](../spec/N2-querschnittskonzepte.md) |

QG-01 und QG-02 sind gekoppelt: Geringer Betriebsaufwand schließt eine Queue oder einen Scheduler aus, was wiederum synchrone Verarbeitung erzwingt. Die Abwägung — ein lang laufender HTTP-Request — wird akzeptiert, weil der Anwender der einzige Benutzer ist und die Pipeline durch die Latenz der externen APIs begrenzt wird (siehe [ADR-002](A09-architekturentscheidungen.md)).

---

## 1.3 Stakeholder

| Rolle | Einbindung | Erwartungen an die Architektur |
|------|-------|-----------------------------|
| **Anwender** | Einziger menschlicher Benutzer (der Projektinhaber). | Ein funktionierender Weg von der Sprache zum Issue von jedem Gerät aus; ≤ 3 Taps bis zum Aufnahmestart; zuverlässige, sichtbar gemachte Fehlerfälle; eine Sperre lässt sich ohne privilegierten Shell-Zugang aufheben. |
| **Lokale KI-Agenten** (Claude Code, OpenCode, …) | Indirekt, über das Nachbarsystem GitHub Issues. | Wohlgeformte, mit dem Typ-Label versehene GitHub Issues mit bereinigtem Inhalt und einer klaren Grenze zwischen vom Anwender stammendem Inhalt und von der Anwendung erzeugter Struktur. Keine an Agenten gerichtete API in Herold. |
| **Hosting-Anbieter** | Extern; Shared-Hosting-Konto. | Der von der Architektur benötigte Runtime-Stack (Apache, PHP), HTTPS am öffentlichen Rand, Out-of-Band-Schreibzugriff auf die Dateiablage (z. B. FTP) für Deployment und Wiederherstellung, keine Abhängigkeit von Cron oder Hintergrund-Workern. |
| **Externe Nachbarsysteme** (OpenAI, GitHub) | Externe REST-APIs, die die Pipeline synchron aufruft. | Ausschließlich authentifizierte ausgehende Aufrufe; Beachtung von Ratenbegrenzungen; idempotente Wiederholungen durch den Anwender bei vorübergehenden Fehlern. |

Ausführliche Beschreibungen der Stakeholder und Randbedingungen: [`../spec/P1-ziele-rahmenbedingungen.md#p13-stakeholder-und-benutzer`](../spec/P1-ziele-rahmenbedingungen.md#p13-stakeholder-und-benutzer) sowie der Randbedingungs-Anhang [`../spec/P1-randbedingungen.md`](../spec/P1-randbedingungen.md).
