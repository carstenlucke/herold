# N1 — Nichtfunktionale Anforderungen

Messbare Qualitätsanforderungen mit Abnahmekriterien. Sie sind von den Projektrandbedingungen zu unterscheiden, die den Lösungsraum festlegen — diese stehen in [`P1-randbedingungen.md`](P1-randbedingungen.md).

Grundlage ist das [Volere Requirements Specification Template](https://www.volere.org/templates/volere-requirements-specification-template/), Abschnitte 10–17 (Robertson & Robertson). Aufgenommen sind nur die für Herold relevanten Abschnitte; leere Volere-Abschnitte entfallen.

---

## 10. Anforderungen an Aussehen und Handhabung (Look and Feel)

### 10a. Anforderungen an das Erscheinungsbild

**NFR-10a-01: Responsives Design**

Die Oberfläche muss auf Smartphone und Desktop gleichermaßen vollständig nutzbar sein. Beide Nutzungskontexte sind gleich wichtig: die Sprachaufnahme unterwegs auf dem Smartphone, das Durchsehen und Bearbeiten am Desktop. Das Layout muss sich an die Breite des Viewports anpassen, ohne dass auf einem unterstützten Viewport horizontal gescrollt werden muss.

- Auf Touch-Geräten touch-optimiert: Tippziele mindestens 48x48dp groß.
- Alle Ansichten müssen ab einer Viewport-Breite von 320px vollständig nutzbar sein.

**Abnahmekriterium:** Jede Ansicht wird auf einem Viewport der Smartphone-Klasse (z. B. iPhone SE, 375x667) und einem Viewport der Desktop-Klasse (z. B. 1920x1080) korrekt dargestellt und ist vollständig bedienbar.

---

## 11. Anforderungen an Benutzbarkeit und Menschlichkeit

### 11a. Anforderungen an die Bedienbarkeit

**NFR-11a-01: Sprachaufnahme in höchstens 3 Taps**

Von jeder Bildschirmmaske der Anwendung aus darf der Start einer Sprachaufnahme höchstens 3 Taps erfordern.

**Abnahmekriterium:** Vom Dashboard aus erreicht der Benutzer die laufende Aufnahme in <= 3 Taps.

### 11b. Anforderungen an Personalisierung und Internationalisierung

*Nicht anwendbar. Einzelbenutzersystem mit einer Sprache (englische Oberfläche).*

### 11c. Anforderungen an die Erlernbarkeit

**NFR-11c-01: Keine Schulung erforderlich**

Die Anwendung muss ohne Dokumentation oder Schulung nutzbar sein. Typauswahl, Aufnahme und Ticket-Erstellung müssen selbsterklärend sein.

**Abnahmekriterium:** Ein technisch versierter Benutzer kann bei der ersten Nutzung ohne Blick in die Dokumentation eine Aufnahme machen, sie verarbeiten und ein Ticket übermitteln.

### 11d. Anforderungen an die Barrierefreiheit

*Zurückgestellt. Für ein persönliches Werkzeug mit einem einzigen Benutzer keine Priorität.*

---

## 12. Leistungsanforderungen

### 12a. Anforderungen an Geschwindigkeit und Latenz

**NFR-12a-01: Synchrone Verarbeitung**

Audio-Transkription, LLM-Vorverarbeitung und das Anlegen des GitHub-Issues werden jeweils abgeschlossen, während der Anwender auf das Ergebnis der auslösenden Aktion wartet. Es gibt keine verzögerte, in eine Warteschlange gestellte oder zeitgesteuerte Verarbeitung ([CON-3b-01](P1-randbedingungen.md#con-3b-01-shared-hosting-produktion)).

- Verarbeitungsdauer: typischerweise bis zu ~5 Sekunden für kurze Notizen und ~10–15 Sekunden für Notizen von etwa ein bis zwei Minuten. Längere Notizen sind nicht das Entwurfsziel — Herold versendet Sprachnotizen, die eine Aufgabenabsicht festhalten, keine Transkripte von Besprechungen oder Vorlesungen (siehe NG-09 in [P1.4](P1-ziele-rahmenbedingungen.md#außerhalb-des-umfangs)).
- Die Oberfläche zeigt während der Verarbeitung eine Ladeanzeige.
- Fehler werden dem Anwender unmittelbar als Ergebnis der auslösenden Aktion gemeldet.

**Abnahmekriterium:** Nach einem Klick auf „Process“ liefert die Antwort für eine Notiz mit bis zu ~2 Minuten Audio das verarbeitete Ergebnis (oder einen Fehler) innerhalb von 30 Sekunden. Die Ladeanzeige ist während der gesamten Zeit sichtbar.

### 12b. Sicherheitskritische Anforderungen (Safety)

*Nicht anwendbar.*

### 12c. Anforderungen an die Genauigkeit

*Nicht anwendbar.*

### 12d. Anforderungen an Zuverlässigkeit und Verfügbarkeit

**NFR-12d-01: Synchrone Fehlerbehandlung**

Schlägt ein Aufruf eines Nachbarsystems (OpenAI, GitHub) während der Verarbeitung oder des Versands fehl, rückt der Status der Sprachnotiz **nicht** weiter (siehe [D2.5](D2-datentypen.md#d25-notestatusdt) *NoteStatusDT*); `VoiceNote.errorMessage` wird mit der Fehlerursache befüllt. Der Benutzer kann den Vorgang im Dialog Notizdetail ([B1 DLG-08](B1-dialogspezifikation.md#dlg-08--notizdetail)) über die Aktion *Process Note* bzw. *Create Ticket* manuell wiederholen; bei erfolgreicher Wiederholung wird `errorMessage` geleert und der dokumentierte Statusübergang ausgelöst.

Es gibt keine automatischen Wiederholungen. Jede Wiederholung ist eine ausdrückliche Benutzeraktion. Die querschnittliche Strategie der Fehlerbehandlung ist in [N2.5](N2-querschnittskonzepte.md#n25-fehlerbehandlung) dokumentiert.

**Abnahmekriterium:** Vorübergehende Ausfälle eines Nachbarsystems (z. B. keine Antwort innerhalb der Frist, vorübergehende Nichtverfügbarkeit) führen nicht zu Datenverlust. Die Sprachnotiz und ihre Audioaufnahme bleiben erhalten. Die Fehlermeldung wird dem Benutzer angezeigt.

### 12e. Anforderungen an die Kapazität

*Nicht kritisch. Einzelbenutzersystem. Das erwartete Datenvolumen liegt über die gesamte Lebensdauer der Anwendung unter 10.000 Sprachnotizen.*

---

## 13. Betriebs- und Umgebungsanforderungen

### 13a. Erwartete physische Umgebung

**NFR-13a-01: Mobile und Desktop-Nutzung**

Die Anwendung wird sowohl mobil (Smartphone, Sprachaufnahme unterwegs) als auch am Schreibtisch (Desktop-Browser, Durchsehen und Bearbeiten) genutzt. Sie muss in beiden Kontexten auf aktuellen gängigen Browsern funktionieren, einschließlich der Audioaufnahme im Browser, die UC-05 nutzt.

**Abnahmekriterium:** Sprachaufnahme, Wiedergabe, Durchsicht und Bearbeitung funktionieren auf aktuellen gängigen mobilen Browsern (Safari iOS, Chrome Android) und aktuellen gängigen Desktop-Browsern (Safari, Chrome, Firefox) auf den Geräten, deren Nutzung durch den Anwender realistischerweise zu erwarten ist.

### 13b. Erwartete technologische Umgebung

**NFR-13b-01: Kompatibilität mit Shared Hosting**

Die Anwendung muss auf einem gewöhnlichen Shared Hosting laufen, das ausschließlich Folgendes bietet:

- Den von der Architektur benötigten Laufzeit-Stack der Anwendung, der die Randbedingung einer ressourcenschonenden Datenbank erfüllt ([CON-3a-03](P1-randbedingungen.md#con-3a-03-ressourcenschonende-datenbank)).
- HTTPS, bereitgestellt vom Hosting-Anbieter (Annahme AS-03).
- Out-of-Band-Schreibzugriff auf die Dateiablage des Hosts für das Deployment und für den Wiederherstellungskanal (UC-03).
- Optional einen eingeschränkten Shell-Zugang ausschließlich für einmalige Wartungsarbeiten — keine zeitgesteuerten Jobs, keine langlaufenden Worker.

Die Anwendung darf in der Produktion weder von Container-Laufzeitumgebungen noch von zeitgesteuerten Aufgaben oder Hintergrund-Workern abhängen ([CON-3b-01](P1-randbedingungen.md#con-3b-01-shared-hosting-produktion)).

**Abnahmekriterium:** Die Anwendung lässt sich deployen, indem die Build-Artefakte über den Out-of-Band-Schreibzugriff auf die Dateiablage in das Hosting-Konto hochgeladen werden, und arbeitet ohne zeitgesteuerte Jobs oder Hintergrund-Worker korrekt.

### 13c. Partner- oder Kooperationsanwendungen

**NFR-13c-01: Interoperabilität mit Agenten**

Lokale KI-Agenten (Claude Code, OpenCode) interagieren ausschließlich mit dem Nachbarsystem GitHub Issues ([S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api)), nicht mit Herold (siehe [CON-3c-03](P1-randbedingungen.md#con-3c-03-lokale-ki-agenten-claude-code-opencode-)).

- Ticket-Verarbeitung: versendete Issues und deren Inhalt lesen.
- Statusaktualisierungen: Issues kommentieren oder neu labeln, um den Arbeitsfortschritt abzubilden.
- Agentengedächtnis: wird von jedem Agenten lokal verwaltet, außerhalb von Herold.

**Abnahmekriterium:** Ein Agent kann Tickets allein über die Schnittstelle des Nachbarsystems GitHub Issues lesen und ihren Status aktualisieren. Herold stellt Agenten keine API bereit, und es wird auch keine benötigt.

### 13d. Anforderungen an die Produktisierung

*Nicht anwendbar. Persönliches Werkzeug, keine Verbreitung geplant.*

---

## 14. Anforderungen an Wartbarkeit und Support

### 14a. Wartungsanforderungen

**NFR-14a-01: Geschichtete Definition der Nachrichtentypen**

Die Definition eines Nachrichtentyps verteilt sich auf Spezifikation/Codebasis und Host-Konfiguration, entsprechend der Strategie in [N2](N2-querschnittskonzepte.md) *Typgesteuerte Konfiguration*:

- **Spezifikations-/Code-Schicht** — der abgeschlossene Katalog der `MessageTypeDT`-Kennungen ([D2.4](D2-datentypen.md#d24-messagetypedt)) und das Slot-Inventar von `TypeSpecificData` je Typ ([D2.7](D2-datentypen.md#d27-typespecificdata)). Einen neuen Typ hinzuzufügen oder sein Slot-Inventar zu ändern ist eine Spezifikationsänderung, die mit der entsprechenden Code-Änderung einhergeht.
- **Host-Konfigurationsschicht** — Anzeigebezeichnung, Icon, GitHub-Label und Vorverarbeitungs-Prompt je Typ. Diese Zuordnungen werden Out-of-Band bereitgestellt und gehören nicht zu den persistierten Daten der Anwendung ([D1](D1-datenmodell.md)).

Sobald die Spezifikations-/Code-Schicht einen Typ deklariert, müssen alle typbezogenen Zuordnungen der Host-Konfigurationsschicht ohne Code-Änderung anpassbar sein.

**Abnahmekriterium:** Für einen auf Spezifikationsebene bereits deklarierten `MessageTypeDT`-Wert lassen sich Anzeigebezeichnung, Icon, GitHub-Label und Vorverarbeitungs-Prompt jeweils allein durch Bearbeiten der Host-Konfiguration ändern, ohne Anwendungscode zu bearbeiten.

**NFR-14a-02: Out-of-Band-Wiederherstellung der Authentifizierung**

Die Authentifizierung (API-Schlüssel + TOTP) muss sich ohne privilegierten Shell-Zugang zurücksetzen lassen. Der Wiederherstellungskanal stützt sich auf Out-of-Band-Schreibzugriff auf die Dateiablage des Hosts und den Browser; den Ablauf der Einlösung beschreibt UC-03.

**Abnahmekriterium:** Ein ausgesperrter Anwender kann den Zugang allein mit Out-of-Band-Zugriff auf die Dateiablage und einem Browser zurückerlangen; auf dem Host sind keine CLI- oder Shell-Befehle erforderlich.

### 14b. Anforderungen an die Unterstützbarkeit

*Nicht anwendbar. Kein externes Support-Team.*

### 14c. Anforderungen an die Anpassbarkeit

**NFR-14c-01: Austauschbarkeit des KI-Anbieters**

Ein Wechsel des KI-Anbieters (z. B. von OpenAI zu Anthropic oder Gemini) muss eine lokale Änderung bleiben. Anbieterspezifischer Code ist je Nachbarsystem auf eine einzige Integrationsstelle beschränkt ([S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api) Transkription, [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api) Generierung von Inhalten); der Rest der Anwendung — Fachlogik, Persistenz, Oberfläche, Orchestrierung der Pipeline — muss unverändert bleiben. Anbieterauswahl und Zugangsdaten werden Out-of-Band über die Host-Konfiguration bereitgestellt.

**Abnahmekriterium:** Um den aktiven KI-Anbieter zu ersetzen, müssen nur die eine Integrationsstelle je Nachbarsystem und die Host-Konfiguration bearbeitet werden. Außerhalb dieser Isolationsstellen ist keine Änderung nötig, damit Transkription und Generierung von Inhalten weiter funktionieren.

---

## 15. Sicherheitsanforderungen (Security)

### 15a. Zugriffsanforderungen

**NFR-15a-01: Zwei-Faktor-Authentifizierung im Browser**

Der Zugriff über den Browser erfordert API-Schlüssel + TOTP (Time-based One-Time Password). Zwei Faktoren: etwas, das man weiß (API-Schlüssel), und etwas, das man besitzt (Authenticator-App). Das querschnittliche Authentifizierungskonzept ist [N2.4](N2-querschnittskonzepte.md#n24-authentifizierung-und-session); für den Umgang mit Zugangsdaten gelten die Regeln aus [N2.8](N2-querschnittskonzepte.md#n28-umgang-mit-geheimnissen).

Ein Code des zweiten Faktors ist nur einmal verwendbar: Wurde ein Code einmal akzeptiert, wird er bei jedem späteren Versuch abgewiesen, auch innerhalb seines Gültigkeitsfensters (RFC 6238 § 5.2).

**Abnahmekriterium:** Der Zugriff wird verweigert, wenn einer der beiden Faktoren fehlt oder falsch ist oder wenn der Code des zweiten Faktors bereits einmal akzeptiert wurde.

**NFR-15a-02: Ratenbegrenzung und Sperre bei der Anmeldung**

Beide Faktoren des Anmeldeablaufs (UC-01) und der Wiederherstellungskanal (UC-03) müssen eine Ratenbegrenzung je Quell-IP durchsetzen.

- Anmeldung: höchstens 5 Versuche pro Minute je IP.
- Sperre bei der Anmeldung: 15 Minuten Sperre nach 10 fehlgeschlagenen Versuchen je IP.
- Wiederherstellung: höchstens 5 Versuche pro Stunde je IP.

**Abnahmekriterium:** Nach 5 fehlgeschlagenen Anmeldeversuchen innerhalb einer Minute wird der nächste Versuch abgewiesen. Nach 10 fehlgeschlagenen Versuchen werden alle Anmeldeversuche von dieser IP für 15 Minuten blockiert. Wiederherstellungsversuche über 5 pro Stunde hinaus von derselben IP werden abgewiesen.

**NFR-15a-03: Validierung des Audio-Uploads**

Audio-Uploads (UC-05) muss Herold beim Empfang validieren, unabhängig von jeder Prüfung im Browser:
- Maximale Dateigröße: 25 MB.
- Akzeptierte Formate: die gängigen Audioformate, die bei der Audioaufnahme im Browser entstehen.
- Ratenbegrenzung: höchstens 20 Uploads pro Stunde.

**Abnahmekriterium:** Ein Upload über 25 MB oder in einem nicht akzeptierten Format wird abgewiesen, bevor die Notiz persistiert wird. Der 21. Upload desselben Anwenders innerhalb einer Stunde wird abgewiesen.

**NFR-15a-04: Ablauf des Wiederherstellungs-Tokens**

Das `RecoveryToken` (D1) muss eine Gültigkeitsdauer von 60 Minuten haben, gerechnet ab `RecoveryToken.placedAt`. Nach Ablauf der Gültigkeitsdauer darf das Token keinen Wiederherstellungszugang mehr gewähren. Ein fehlendes Token, ein Token mit nicht passendem Geheimnis und ein abgelaufenes Token müssen dem Anwender gegenüber als dieselbe allgemeine Abweisung erscheinen — der interne Abweisungsgrund darf nach außen nicht offengelegt werden, muss aber zusammen mit der Quell-IP und dem Zeitpunkt des Versuchs im Anwendungslog festgehalten werden (siehe [N2.6](N2-querschnittskonzepte.md#n26-logging) *Logging*).

**Abnahmekriterium:** Ein `RecoveryToken`, das älter als 60 Minuten ist, gewährt keinen Zugang zu UC-03. Die drei Fehlerfälle (fehlend, nicht passend, abgelaufen) sind von außen nicht unterscheidbar. Jede Abweisung erzeugt einen Log-Eintrag mit Quell-IP und Zeitstempel.

### 15b. Integritätsanforderungen

**NFR-15b-01: Keine Zugangsdaten Dritter im Browser**

Alle Zugangsdaten Dritter (OpenAI, GitHub) verbleiben in Herold. Der Browser empfängt oder überträgt sie zu keinem Zeitpunkt. Die querschnittliche Strategie für den Umgang mit Geheimnissen ist [N2.8](N2-querschnittskonzepte.md#n28-umgang-mit-geheimnissen).

**Abnahmekriterium:** In nichts, was der Browser sendet oder empfängt, sind Zugangsdaten Dritter erkennbar.

**NFR-15b-02: Keine Vorverarbeitungs-Prompts im Browser**

Die dem Browser zugewandte Sicht auf die Konfiguration (UC-12) darf je `MessageTypeDT` nur die Eigenschaften zeigen, die der Anwender braucht, um einen Typ auszuwählen und dessen Zusatzfelder auszufüllen — d. h. die lesbare Bezeichnung, das Icon, das GitHub-Label und das Schema der Zusatzfelder. Der konfigurierte Vorverarbeitungs-Prompt eines `MessageTypeDT`-Werts verbleibt in Herold und darf niemals an den Browser übertragen werden, weder in UC-12 noch an anderer Stelle. Prompts werden gemäß [N2.7](N2-querschnittskonzepte.md#n27-inhaltsbereinigung) getrennt von vom Anwender stammenden Inhalten gehalten und unterliegen den Regeln aus [N2.8](N2-querschnittskonzepte.md#n28-umgang-mit-geheimnissen).

**Abnahmekriterium:** Nichts, was der Browser empfängt, enthält den Inhalt eines konfigurierten Vorverarbeitungs-Prompts.

**NFR-15b-03: Schwärzung von Geheimnissen in Logs**

Sensible Werte dürfen nicht im Anwendungslog erscheinen. Der eigene geheime Schlüssel der Anwendung, der API-Schlüssel des Anwenders, das TOTP-Geheimnis des Anwenders, Zugangsdaten Dritter (OpenAI, GitHub) sowie jedes Session- oder Bearer-Token müssen maskiert werden. Transkriptinhalte (`VoiceNote.transcript`) dürfen nicht geloggt werden — zulässig sind nur Verarbeitungsereignisse, die die Notiz über `VoiceNote.id` referenzieren. Das querschnittliche Logging-Konzept ist [N2.6](N2-querschnittskonzepte.md#n26-logging).

**Abnahmekriterium:** Eine Durchsicht des Anwendungslogs fördert keines der oben genannten Geheimnisse zutage (keinen Schlüssel, kein TOTP-Geheimnis, keine Zugangsdaten, kein Token) und keinen Transkripttext.

**NFR-15b-04: Bereinigung des Issue-Inhalts**

Der Inhalt einer Sprachnotiz (Transkript, generierter Titel, generierter Body) ist nicht vertrauenswürdige Eingabe. Bevor das zu versendende Issue (UC-08) zusammengesetzt wird, muss die Anwendung:

- jedes aktive Markup (z. B. eingebettetes HTML, URIs mit Skriptinhalt) im Issue-Body unschädlich machen;
- vom Anwender stammende Inhalte im Issue-Body sichtbar von der durch die Anwendung erzeugten Struktur abgrenzen, damit ein nachgelagerter Leser erkennen kann, was was ist;
- jegliches Prompt-Engineering-Material (z. B. konfigurierte Vorverarbeitungs-Prompts) aus dem Issue-Body heraushalten.

Die querschnittliche Bereinigungsstrategie — einschließlich der Vorgabe, [F3.AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung) an jeder Persistenz- und Versandgrenze auszuführen — ist in [N2.7](N2-querschnittskonzepte.md#n27-inhaltsbereinigung) dokumentiert.

**Abnahmekriterium:** Ein Injektionsversuch in einem Transkript (z. B. ein eingebetteter Markup-Kommentar, der einen nachgelagerten Agenten anweist, vorherige Anweisungen zu ignorieren) erscheint im versendeten Issue als unschädlicher Text. Die Struktur des Issue-Bodys macht die Grenze zwischen vom Anwender stammenden Inhalten und anwendungsgenerierter Struktur unmittelbar erkennbar.

### 15c. Datenschutzanforderungen

*Sprachaufnahmen und Transkripte speichert Herold auf dem Host. Einzelbenutzersystem, keine Datenverarbeitung durch Dritte außer der OpenAI-API (die das Audio zur Transkription erhält). Da es sich um ein persönliches Werkzeug handelt, ergeben sich keine DSGVO-Implikationen.*

### 15d. Audit-Anforderungen

*Für ein persönliches Werkzeug nicht anwendbar.*

---

## 16. Kulturelle Anforderungen

### 16a. Kulturelle Anforderungen

**NFR-16a-01: Sprachkonvention**

- UI-Texte (Bezeichnungen, Buttons, Meldungen): Englisch
- Code, Kommentare, Variablennamen: Englisch
- Projektdokumentation unter `docs/` (Spezifikation, Architektur einschließlich ADRs, Diagramme) und ausführliche Variantenvergleiche unter `adr/`: Deutsch; Kennungen, Bezeichner und zitierte UI-Texte bleiben unverändert
- Markdown-Dateien im Projektwurzelverzeichnis (README, UI-Designrichtlinien, Agentenhinweise, Deployment-Anleitung, Release-Briefe): Englisch
- Git-Commits: Englisch (Conventional Commits)

**Abnahmekriterium:** Oberfläche, Codebasis und Git-Commits enthalten keinen deutschen Text; die Projektdokumentation unter `docs/` und `adr/` ist durchgängig deutsch, abgesehen von Kennungen, Bezeichnern und zitierten UI-Texten.

---

## 17. Compliance-Anforderungen

### 17a. Rechtliche Anforderungen

*Nicht anwendbar. Persönliches Werkzeug, keine Verbreitung, keine Benutzerdaten Dritter.*

### 17b. Normenkonformität

**NFR-17b-01: Conventional Commits**

Git-Commit-Messages folgen der Spezifikation Conventional Commits.

**Abnahmekriterium:** Alle Commits entsprechen dem Muster `type(scope): description`.
