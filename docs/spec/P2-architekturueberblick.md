# P2 — Architekturüberblick

Überblick auf Anwendungsebene darüber, wie Herold in die umgebende Systemlandschaft eingebettet ist, im Sinne von Siedersleben (Kapitel 4.2): Ziel dieses Bausteins ist die **vollständige Aufzählung der Nachbarsysteme** und der Richtung des Datenflusses zwischen ihnen.

Die interne Architektur (Komponentenzerlegung, Schichtung, Sequenzdiagramme, Verteilungssicht) liegt **außerhalb des Umfangs** dieses Bausteins und ist bewusst einem eigenen Architekturdokument vorbehalten.

---

## P2.1 Systemkontext

![Systemkontext — Herold](diagrams-png/p2-system-context.png)

Herold hat **einen eingehenden Kanal** (den Browser des Anwenders), einen **bidirektionalen Kanal** zu OpenAI (Anfrage und Antwort tragen das inhaltlich maßgebliche Transkript und den generierten Text) und **einen ausgehenden Kanal** zu GitHub (Einweg-Push; die Antwort dient nur dazu, die Issue-Referenz festzuhalten). Lokale Agenten interagieren **bidirektional** mit GitHub — sie lesen versendete Tickets, kommentieren, schließen und eröffnen gegebenenfalls eigene Issues —, aber nie direkt mit Herold.

---

## P2.2 Nachbarsysteme

Vollständige Liste der Systeme, mit denen Herold kommuniziert. Detaillierte Schnittstellenverträge (Endpunkte, Nutzdaten, Fehlersemantik) gehören in **S1 — Nachbarsystem-Schnittstellen**; diese Tabelle ist der Bestand.

| ID | System | Rolle | Richtung | Kopplung | Häufigkeit | Eigentümer |
|----|--------|------|-----------|----------|-----------|-------|
| NB-01 | **Browser des Anwenders** ([S1.2](S1-nachbarsysteme.md#s12-nb-01--browser-des-anwenders)) | Einziger menschlicher Akteur; Aufnahme, Durchsicht, Auslösen des Versands | eingehend | eng (der Anwender wartet auf jeden Schritt) | je Sprachnotiz | Anwender |
| NB-02 | **OpenAI Whisper API** ([S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api)) | Sprache-zu-Text für das hochgeladene Audio | bidirektional (Anfrage: Audio; Antwort: Transkript) | eng (die Verarbeitung wartet auf das Transkript) | je Verarbeitung einer Notiz | OpenAI (Drittanbieter) |
| NB-03 | **OpenAI Chat Completion API** ([S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api)) | Generierung von Titel + Markdown-Body aus dem Transkript | bidirektional (Anfrage: Prompt; Antwort: Titel + Body) | eng (die Verarbeitung wartet auf den generierten Inhalt) | je Verarbeitung einer Notiz | OpenAI (Drittanbieter) |
| NB-04 | **GitHub Issues API** ([S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api)) | Endgültige Ticket-Ablage; Einweg-Push von Titel, Body, Labels | ausgehend (Antwort dient nur dem Festhalten der Issue-Referenz) | eng (der Versand wartet auf die Issue-Referenz) | je Versand einer Notiz | GitHub (Drittanbieter) |
| NB-05 | **Lokale KI-Agenten** (Claude Code, OpenCode, …) ([S1.6](S1-nachbarsysteme.md#s16-nb-05--lokale-ki-agenten)) | Lesen versendete Tickets, kommentieren, schließen, eröffnen optional neue Issues; rufen Herold nicht auf | indirekt über NB-04 (bidirektional mit GitHub) | keine von Herolds Seite | je Ticketübernahme / Agentenaktion | Anwender (lokal) |

**Anmerkungen zum Bestand**

- **Operationen je Nachbar** sind in [S1](S1-nachbarsysteme.md) katalogisiert, ein Abschnitt je NB-XX-Eintrag oben.
- **Keine Altsysteme.** Herold ist eine Neuentwicklung (Greenfield); S2 (Datenmigration) ist nicht anwendbar.
- **Keine gleichrangigen Unternehmenssysteme.** Alle ausgehenden Partner sind öffentliche Dienste von Drittanbietern.
- **Agenten (NB-05) sind bewusst keine direkten Nachbarn.** Sie erscheinen hier der Vollständigkeit halber; das einzige System, an das Herold Daten überträgt, ist GitHub.
