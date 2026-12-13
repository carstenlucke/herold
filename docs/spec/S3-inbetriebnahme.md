# S3 — Inbetriebnahme / Rollout

S3 beschreibt, wie Herold in den produktiven Betrieb überführt wird und wie nachfolgende Releases dieselbe Umgebung erreichen, im Sinne von Siedersleben (Kapitel 4.6): Der Baustein *Inbetriebnahme* benennt die Voraussetzungen auf dem Host, die persistenten Bereiche, die jedes Release überstehen müssen, die Abfolge der Aktivitäten bei der Erstinbetriebnahme und die (schlankere) Abfolge für laufende Releases. Sein Zweck auf Spezifikationsebene ist, einer betreibenden IT-Funktion — der Partei, die den Host kontrolliert — ein klares Bild davon zu geben, was Herold von der Umgebung erwartet und was der Person bleibt, die das Deployment durchführt.

S3 bleibt bewusst auf der Ebene dessen, *was* geschehen muss und *welche Randbedingungen* dafür gelten. *Wie* das Deployment konkret abläuft — Dateipfade, Build-Pipeline, FTP-Werkzeuge, Konfiguration der Serversoftware —, gehört in die Verteilungssicht auf Architekturebene (arc42 *Verteilungssicht* in [`docs/arch/`](../arch/)) und in die Deployment-Skripte selbst. S3 ist **kein** Betriebshandbuch (Runbook).

S3 ist von Herolds besonderer Situation geprägt: Neuentwicklung (Greenfield), ein einzelner Anwender, Shared Hosting, kein Scheduler, keine Queue. Mehrere Aspekte, die der *Inbetriebnahme*-Baustein nach Siedersleben für klassische Ablöseprojekte behandelt, sind hier daher nicht anwendbar und in [S3.7](#s37-außerhalb-des-umfangs-von-s3) ausdrücklich aufgeführt.

---

## S3.1 Konventionen

Die folgenden Konventionen gelten für jede in diesem Baustein beschriebene Aktivität.

- **Kein Vorgängersystem.** Herold ist eine Neuentwicklung ([P2.2](P2-architekturueberblick.md#p22-nachbarsysteme)). Es gibt kein abzulösendes Altsystem, keine Phase des Parallelbetriebs und keinen Umstellungsstichtag. Die Erstinbetriebnahme beginnt mit einer leeren Datenbank; Datenmigration ([S2](README.md#s2--datenmigration)) ist nicht anwendbar.
- **Ein Mandant, ein Anwender.** Eine Herold-Installation bedient genau einen Anwender ([CON-3a-04](P1-randbedingungen.md#con-3a-04-einzelbenutzersystem)). Der Rollout erfolgt je Installation, nicht je Mandant; Rollouts über mehrere Installationen und das Onboarding von Mandanten liegen außerhalb des Umfangs ([N2.9](N2-querschnittskonzepte.md#n29-außerhalb-des-umfangs-von-n2)).
- **Kein Scheduler im Laufzeitpfad.** Jede Verarbeitung wird abgeschlossen, während der Anwender wartet ([NFR-12a-01](N1-nichtfunktional.md#12a-anforderungen-an-geschwindigkeit-und-latenz)). Kein Inbetriebnahmeschritt hängt von zeitgesteuerten Jobs, Queue-Workern oder Hintergrunddiensten ab — weder im Laufzeitpfad noch beim Rollout selbst ([CON-3b-01](P1-randbedingungen.md#con-3b-01-shared-hosting-produktion)).
- **Out-of-Band-Kanäle.** Über den öffentlichen Web-Zugang hinaus benötigt die Anwendung zwei hostseitige Kanäle: einen Schreibkanal in die Dateiablage des Hosts (genutzt sowohl für das Deployment von Release-Artefakten als auch für den Wiederherstellungsablauf [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen)) und einen optionalen Shell-Kanal für einmalige administrative Aktionen. Ihre konkrete Umsetzung ist Sache des Hosts; S3 verlangt nur, dass sie existieren.

---

## S3.2 Voraussetzungen auf dem Host

Der Host muss Folgendes erfüllen, bevor Herold in Betrieb genommen werden kann. Jeder Eintrag ist eine Voraussetzung, die die IT-Funktion kontrolliert; konkrete Versionen und Schalter stehen in [`P1-randbedingungen.md`](P1-randbedingungen.md) und in der Verteilungssicht auf Architekturebene.

| Aspekt | Anforderung | Quelle |
|--------|-------------|--------|
| **Laufzeitumgebung der Anwendung** | Der Apache-Webserver und die PHP-Laufzeitumgebung aus [CON-3b-01](P1-randbedingungen.md#con-3b-01-shared-hosting-produktion) stehen auf dem Host zur Verfügung und werden je Anfrage des Anwenders aufgerufen; ein dauerhaft laufender Anwendungsprozess wird nicht erwartet. Das Anwendungsframework ist Teil des Release-Artefakts, keine Voraussetzung auf dem Host; die erforderliche PHP-Version und die Erweiterungen sind in der Verteilungssicht auf Architekturebene festgelegt. | [CON-3b-01](P1-randbedingungen.md#con-3b-01-shared-hosting-produktion) |
| **Persistenter Speicher** | Ein beschreibbarer Bereich in der Dateiablage des Hosts, der von Deployments *nicht* überschrieben wird. Er enthält die Anwendungsdatenbank ([CON-3a-03](P1-randbedingungen.md#con-3a-03-ressourcenschonende-datenbank)), die über `VoiceNote.audioPath` referenzierten aufgenommenen Audiodokumente ([D1.1](D1-datenmodell.md#voicenote)), das Anwendungslog ([N2.6](N2-querschnittskonzepte.md#n26-logging)) und die Ablagestelle für das Wiederherstellungs-Token, die [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) nutzt. | [CON-3a-03](P1-randbedingungen.md#con-3a-03-ressourcenschonende-datenbank), [NFR-14a-02](N1-nichtfunktional.md) |
| **Öffentlicher Web-Zugang über HTTPS** | Die Anwendung ist über HTTPS unter einer stabilen URL erreichbar. HTTPS ist erforderlich, damit die Audioaufnahme im Browser verfügbar ist, und für die Übertragung von Zugangsdaten ([NFR-13a-01](N1-nichtfunktional.md#13a-erwartete-physische-umgebung), [NFR-15a-01](N1-nichtfunktional.md)); die TLS-Terminierung liegt in der Verantwortung des Hosts. | [NFR-13b-01](N1-nichtfunktional.md) |
| **Out-of-Band-Schreibzugriff auf die Dateiablage des Hosts** | Ein Schreibkanal in die Dateiablage des Hosts, unabhängig vom öffentlichen Web-Zugang — zum Ablegen von Release-Artefakten und für den Wiederherstellungskanal ([UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen)). Sein konkretes Protokoll entscheidet der Host. | [NFR-13b-01](N1-nichtfunktional.md), [NFR-14a-02](N1-nichtfunktional.md) |
| **Optionaler Shell-Zugang** | Ein Shell-Kanal, beschränkt auf einmalige administrative Aktionen (erstmaliger Aufbau des Schemas, Schema-Migrationen nach einem Release). Wird nicht im Anfragepfad genutzt und von keinem Anwendungsfall benötigt. Ohne ihn werden dieselben Aktionen außerhalb des Hosts an einer Kopie der Datenbank ausgeführt, die über den Schreibkanal in die Dateiablage übertragen wird. | [CON-3b-01](P1-randbedingungen.md#con-3b-01-shared-hosting-produktion) |
| **Ausgehende Netzwerkerreichbarkeit** | Der Host erreicht die in [P2.2](P2-architekturueberblick.md#p22-nachbarsysteme) katalogisierten Drittanbieter-APIs (NB-02 — NB-04) über HTTPS. Synchrone Verarbeitung ([NFR-12a-01](N1-nichtfunktional.md#12a-anforderungen-an-geschwindigkeit-und-latenz)) bedeutet, dass diese Aufrufe blockieren; ausgehender Verkehr darf nicht so gefiltert werden, dass sie scheitern. | [P2.2](P2-architekturueberblick.md#p22-nachbarsysteme), [S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api)–[S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api) |
| **Kein Scheduler, keine Queue, keine Container-Laufzeitumgebung** | Der Host muss *weder* zeitgesteuerte Jobs noch einen Queue-Worker noch eine Container-Laufzeitumgebung bereitstellen, und die Anwendung darf von keinem davon abhängen ([CON-3b-01](P1-randbedingungen.md#con-3b-01-shared-hosting-produktion)). | [CON-3b-01](P1-randbedingungen.md#con-3b-01-shared-hosting-produktion), [NG-04](P1-ziele-rahmenbedingungen.md) |

Ist eine Voraussetzung nicht erfüllt, kann die Inbetriebnahme nicht abgeschlossen werden; die Lücke ist durch eine Änderung auf Seiten des Hosts zu schließen, nicht durch einen Workaround in der Anwendung.

---

## S3.3 Persistente Zustandsbereiche

Der unten beschriebene Zustand wird einmalig bei der Erstinbetriebnahme angelegt und muss jedes nachfolgende Release überstehen. Ein Deployment, das einen dieser Bereiche überschreibt, zerstört Daten des Anwenders oder von ihm kontrollierte Konfiguration und ist daher ein Fehler im Deployment-Verfahren, kein erwartetes Ergebnis.

| Bereich | Eigentümer | Lebensdauer | Anmerkungen |
|---------|-------|----------|-------|
| **Anwendungsdatenbank** | Anwender | Ab der Erstinbetriebnahme. | Der ressourcensparende Datenbankbereich, den [CON-3a-03](P1-randbedingungen.md#con-3a-03-ressourcenschonende-datenbank) vorschreibt. Enthält die Entitäten aus [D1](D1-datenmodell.md). Wird bei der Erstinbetriebnahme leer angelegt; von keinem Deployment zurückgesetzt. |
| **Audiodokumente** | Anwender | Bis [UC-11](F2-anwendungsfaelle.md#uc-11--sprachnotiz-löschen) die zugehörige `VoiceNote` löscht. | Dateien, die über `VoiceNote.audioPath` referenziert werden ([D1.1](D1-datenmodell.md#voicenote)). |
| **Anwendungslog** | Anwender | Zwischen Deployments nur fortgeschrieben (Append-only). | Betriebs- und Sicherheitsereignisse gemäß [N2.6](N2-querschnittskonzepte.md#n26-logging). Die Schwärzungsregeln aus [NFR-15b-03](N1-nichtfunktional.md) gelten ausnahmslos. |
| **Host-Konfiguration** | IT / Host-Betreiber | Wird bei der Erstinbetriebnahme bereitgestellt; danach Out-of-Band aktualisiert. | Enthält die in [N2.8](N2-querschnittskonzepte.md#n28-umgang-mit-geheimnissen) katalogisierten Zugangsdaten für Drittanbieter (den OpenAI-API-Schlüssel und das GitHub Personal Access Token), die Host-Konfigurationsbindungen je `MessageTypeDT` ([NFR-14a-01](N1-nichtfunktional.md)) und die Wahl des KI-Anbieters ([NFR-14c-01](N1-nichtfunktional.md)), dazu die Einrichtung auf Framework-Ebene, die die gewählte Laufzeitumgebung erfordert (ein Architekturthema, hier nicht spezifiziert). Nie vom Browser aus beobachtbar ([NFR-15b-01](N1-nichtfunktional.md), [NFR-15b-02](N1-nichtfunktional.md)). |
| **Ablagestelle für die Wiederherstellung** | Anwender (Out-of-Band) | Flüchtig; nur während eines Wiederherstellungsversuchs befüllt. | Der Ort in der Dateiablage des Hosts, an dem der Anwender `RecoveryToken.token` für [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) ablegt. Die Lebensdauer regelt [NFR-15a-04](N1-nichtfunktional.md). |

Das Deployment-Verfahren muss daher *Anwendungsartefakte* (bei jedem Release vollständig ersetzt) von *persistenten Zustandsbereichen* (von keinem Release berührt) unterscheiden.

---

## S3.4 Erstinbetriebnahme

Die folgenden Aktivitäten werden einmalig und in dieser Reihenfolge ausgeführt, wenn Herold auf einem Host in Betrieb genommen wird. Jede Aktivität ist auf Spezifikationsebene beschrieben; konkrete Befehle und Werkzeuge liegen außerhalb des Umfangs.

1. **Voraussetzungen auf dem Host prüfen.** Alle Einträge aus [S3.2](#s32-voraussetzungen-auf-dem-host) werden bestätigt, bevor irgendein Anwendungsartefakt hochgeladen wird. Eine fehlende Voraussetzung bricht die Inbetriebnahme ab.
2. **Host-Konfiguration bereitstellen.** Die IT bzw. der Host-Betreiber legt die in [S3.3](#s33-persistente-zustandsbereiche) beschriebene hostseitige Konfiguration ab — Zugangsdaten für Drittanbieter, Bindungen je `MessageTypeDT` ([NFR-14a-01](N1-nichtfunktional.md)), Wahl des KI-Anbieters ([NFR-14c-01](N1-nichtfunktional.md)) sowie die Einrichtung auf Framework-Ebene, die die gewählte Laufzeitumgebung erfordert. Die Konfiguration ist für die Anwendung opak, bis sie zur Anfragezeit gelesen wird; eine Fehlkonfiguration zeigt sich als Laufzeitfehler im betroffenen Anwendungsfall.
3. **Erstes Release-Artefakt ablegen.** Das Build-Ergebnis des gewählten Release wird über den Out-of-Band-Kanal aus [S3.2](#s32-voraussetzungen-auf-dem-host) auf den Host übertragen. Das Artefakt enthält ausschließlich Anwendungscode, keinen persistenten Zustand.
4. **Leere Datenbank initialisieren.** Der Datenbankbereich der Anwendung ([CON-3a-03](P1-randbedingungen.md#con-3a-03-ressourcenschonende-datenbank)) wird angelegt und das Schema über den optionalen Shell-Kanal aus [S3.2](#s32-voraussetzungen-auf-dem-host) aufgebaut oder, falls dieser fehlt, außerhalb des Hosts an einem Datenbankbereich, der anschließend über den Schreibkanal in die Dateiablage übertragen wird. Nach diesem Schritt existieren die persistenten Bereiche der Anwendung aus [S3.3](#s33-persistente-zustandsbereiche) und sind leer (keine `VoiceNote`, kein `Operator`, kein `RecoveryToken`).
5. **Den einzigen Anwender einrichten.** Der initiale `Operator`-Datensatz ([D1.1](D1-datenmodell.md#operator)) — mit dem Hash des API-Schlüssels des Anwenders — wird Out-of-Band über den optionalen Shell-Kanal aus [S3.2](#s32-voraussetzungen-auf-dem-host) angelegt; der API-Schlüssel selbst wird dem Anwender über denselben Out-of-Band-Kanal übermittelt und läuft nie über den öffentlichen Web-Zugang. Danach führt der Anwender erstmals [UC-01](F2-anwendungsfaelle.md#uc-01--anmelden) aus, das [UC-02](F2-anwendungsfaelle.md#uc-02--zweiten-faktor-einrichten) integriert enthält, um den zweiten Faktor zu binden. Ab diesem Zeitpunkt ist die Authentifizierungsschranke aus [N2.4](N2-querschnittskonzepte.md#n24-authentifizierung-und-session) für jeden anderen Anwendungsfall aktiv.
6. **Smoke-Test des Anfragepfads.** Ein vollständiger Durchlauf der Pipeline ([F1](F1-geschaeftsprozesse.md): Aufnehmen → Verarbeiten → Durchsehen → Versenden) bestätigt die ausgehende Erreichbarkeit von NB-02 — NB-04 ([P2.2](P2-architekturueberblick.md#p22-nachbarsysteme)), die Audioaufnahme im Browser ([NFR-13a-01](N1-nichtfunktional.md#13a-erwartete-physische-umgebung)) und die persistenten Bereiche aus [S3.3](#s33-persistente-zustandsbereiche). Schlägt der Smoke-Test fehl, wird die Ursache als Lücke bei den Voraussetzungen (S3.2) oder in der Konfiguration (Schritt 2) behandelt, bevor weitere Releases versucht werden.

Die Reihenfolge ist wesentlich. Die Schritte 4 und 5 lassen sich nicht vertauschen: Bevor das Schema existiert, gibt es keinen Anwender, und die Schranke aus [N2.4](N2-querschnittskonzepte.md#n24-authentifizierung-und-session) lässt sich nicht passieren, bevor ein Anwender existiert. Die Schritte 1–3 sind untereinander vertauschbar, müssen aber alle vor Schritt 4 abgeschlossen sein.

---

## S3.5 Laufende Releases

Ein Release nach der Erstinbetriebnahme ist der leichtgewichtige Fall: Die persistenten Bereiche aus [S3.3](#s33-persistente-zustandsbereiche) existieren bereits, der Anwender existiert bereits, die Host-Konfiguration ist bereits vorhanden. Ein Release ersetzt Anwendungsartefakte; es initialisiert keinen Zustand neu.

Die Aktivitäten sind:

1. **Build außerhalb des Hosts.** Das Release-Artefakt wird außerhalb des Hosts erzeugt, sodass der Host keine Build-Werkzeuge benötigt (ein Architekturthema; die in [S3.2](#s32-voraussetzungen-auf-dem-host) festgelegte Laufzeitumgebung des Hosts ist die einzige erforderliche Ausführungsumgebung). Das Artefakt ist eine deterministische Funktion des freigegebenen Quellstands.
2. **Upload des Artefakts.** Das Artefakt ersetzt die Anwendungsdateien auf dem Host über den Out-of-Band-Kanal aus [S3.2](#s32-voraussetzungen-auf-dem-host). Persistente Zustandsbereiche ([S3.3](#s33-persistente-zustandsbereiche)) sind *nicht* Teil des Artefakts und vom Upload *nicht* betroffen.
3. **Schema-Migration (nur wenn das Release eine enthält).** Führt das Release eine Schemaänderung ein, wird die Migration einmalig über den optionalen Shell-Kanal aus [S3.2](#s32-voraussetzungen-auf-dem-host) ausgeführt oder, falls dieser fehlt, außerhalb des Hosts an einer Kopie des Datenbankbereichs, die gezogen wird, während die Anwendung nicht genutzt wird, und über den Schreibkanal in die Dateiablage zurückgeschrieben wird. Schema-Migrationen laufen nur vorwärts.
4. **Prüfung nach dem Release.** Ein kurzer Durchlauf durch [F1](F1-geschaeftsprozesse.md) bestätigt, dass die Pipeline weiterhin durchgängig abschließt. Weitere Aktionen des Anwenders sind nicht erforderlich: Eine aktive Session erfüllt die Schranke aus [N2.4](N2-querschnittskonzepte.md#n24-authentifizierung-und-session) auch über den Upload hinweg, sofern die Host-Konfiguration über Releases hinweg stabil bleibt.

Ein Release ohne Schemaänderung erfordert keine Nutzung des Shell-Kanals; der Upload des Artefakts ist dann die gesamte Release-Aktivität.

---

## S3.6 Rollback und Point of No Return

S3 folgt der Konvention des *Inbetriebnahme*-Bausteins nach Siedersleben, einen Point of No Return ausdrücklich zu benennen:

- **Releases ohne Schemaänderung sind umkehrbar.** Ein erneuter Upload des vorherigen Release-Artefakts stellt den vorherigen Codestand der Anwendung wieder her; persistente Zustandsbereiche ([S3.3](#s33-persistente-zustandsbereiche)) sind von keiner Richtung des Austauschs betroffen.
- **Schema-Migrationen sind der Point of No Return.** Sobald Schritt 3 aus [S3.5](#s35-laufende-releases) ausgeführt wurde, ist das Datenbankschema vorangeschritten. Den vorherigen Codestand gegen die migrierte Datenbank wiederherzustellen, wird *nicht* unterstützt; die Datenbank auf ihren Zustand vor der Migration zurückzusetzen, erfordert ein vor der Migration angelegtes Backup. Das Deployment-Verfahren muss den Moment unmittelbar vor einer Schema-Migration daher als Sicherungspunkt behandeln.
- **Wiederherstellung ist kein Deployment.** Der Wiederherstellungsablauf ([UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen)) ist der Weg des Anwenders zurück in eine gesperrte Installation; er ist kein Mittel, um ein Release rückgängig zu machen. Die Wiederherstellung ersetzt ausschließlich die Zugangsdaten des Anwenders und verändert nie Anwendungscode oder persistente Daten des Anwenders ([N2.4](N2-querschnittskonzepte.md#n24-authentifizierung-und-session)).

Backup-Verfahren, Mechanik der Sicherungspunkte und konkrete Wiederherstellungsschritte sind Deployment-Themen und gehören in die Verteilungssicht auf Architekturebene, nicht in S3.

---

## S3.7 Außerhalb des Umfangs von S3

- **Konkrete Deployment-Werkzeuge.** Die Wahl des Dateiübertragungsprogramms, der Aufbau des Release-Artefakts und der Workflow, der das Artefakt erzeugt, sind Themen des Deployment-Verfahrens und gehören nach [`docs/arch/`](../arch/) und in die Deployment-Skripte.
- **Konfiguration der Serversoftware.** Webserver-Konfiguration (Rewriting, Document Root, TLS), Listen der Laufzeiterweiterungen und Dateisystemaufbau auf Host-Ebene sind hostseitige Entscheidungen; S3 legt nur die Voraussetzungen ([S3.2](#s32-voraussetzungen-auf-dem-host)) fest, die sie gemeinsam erfüllen müssen.
- **Mechanik von Backup und Wiederherstellung.** Dass Schema-Migrationen einen Point of No Return schaffen ([S3.6](#s36-rollback-und-point-of-no-return)), ist eine Aussage auf Spezifikationsebene; Backup-Format, Zeitplan und Wiederherstellungsverfahren sind Deployment-Themen.
- **Rollout über mehrere Umgebungen.** Staging- oder Canary-Umgebungen werden auf Spezifikationsebene nicht modelliert; eine einzelne Installation je Anwender ([CON-3a-04](P1-randbedingungen.md#con-3a-04-einzelbenutzersystem)) ist die Einheit des Rollouts.
- **Datenmigration aus einem Vorgängersystem.** Nicht anwendbar ([S2](README.md#s2--datenmigration), Neuentwicklung).
- **Onboarding des Anwenders über die Ersteinrichtung hinaus.** [UC-01](F2-anwendungsfaelle.md#uc-01--anmelden) und [UC-02](F2-anwendungsfaelle.md#uc-02--zweiten-faktor-einrichten) sind Anwendungsfälle in [F2](F2-anwendungsfaelle.md), keine Inbetriebnahmeaktivitäten; S3 verweist auf sie wegen der Reihenfolge, definiert sie aber nicht neu.

---

## S3.8 Querverweise

| Baustein | Bedeutung für S3 |
|-------|-----------------|
| [P1](P1-ziele-rahmenbedingungen.md) | [CON-3a-03](P1-randbedingungen.md#con-3a-03-ressourcenschonende-datenbank), [CON-3a-04](P1-randbedingungen.md#con-3a-04-einzelbenutzersystem), [CON-3b-01](P1-randbedingungen.md#con-3b-01-shared-hosting-produktion) begrenzen die Voraussetzungen auf dem Host aus [S3.2](#s32-voraussetzungen-auf-dem-host); [NG-04](P1-ziele-rahmenbedingungen.md) schließt Scheduler-gesteuerte Inbetriebnahmeschritte aus. |
| [P2](P2-architekturueberblick.md) | [P2.2](P2-architekturueberblick.md#p22-nachbarsysteme) legt die ausgehenden Nachbarn fest, deren Erreichbarkeit [S3.2](#s32-voraussetzungen-auf-dem-host) verlangt und [S3.4](#s34-erstinbetriebnahme) Schritt 6 prüft. |
| [F1](F1-geschaeftsprozesse.md) | Der Smoke-Test in [S3.4](#s34-erstinbetriebnahme) und die Prüfung nach dem Release in [S3.5](#s35-laufende-releases) durchlaufen die Pipeline aus F1 vollständig. |
| [F2](F2-anwendungsfaelle.md) | Der erste Durchlauf von [UC-01](F2-anwendungsfaelle.md#uc-01--anmelden) (mit integriertem [UC-02](F2-anwendungsfaelle.md#uc-02--zweiten-faktor-einrichten)) schließt den Schritt zur Einrichtung des Anwenders bei der Erstinbetriebnahme ab; [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) nutzt die in [S3.3](#s33-persistente-zustandsbereiche) aufgeführte Ablagestelle für die Wiederherstellung. |
| [D1](D1-datenmodell.md) | Die persistenten Bereiche aus [S3.3](#s33-persistente-zustandsbereiche) enthalten Instanzen von D1-Entitäten; der leere Ausgangszustand in [S3.4](#s34-erstinbetriebnahme) Schritt 4 ist das Fehlen jeglicher D1-Instanz. |
| [N1](N1-nichtfunktional.md) | [NFR-12a-01](N1-nichtfunktional.md#12a-anforderungen-an-geschwindigkeit-und-latenz), [NFR-13a-01](N1-nichtfunktional.md#13a-erwartete-physische-umgebung), [NFR-13b-01](N1-nichtfunktional.md), [NFR-14a-01](N1-nichtfunktional.md), [NFR-14a-02](N1-nichtfunktional.md), [NFR-14c-01](N1-nichtfunktional.md), [NFR-15a-01](N1-nichtfunktional.md), [NFR-15a-04](N1-nichtfunktional.md), [NFR-15b-01](N1-nichtfunktional.md), [NFR-15b-02](N1-nichtfunktional.md), [NFR-15b-03](N1-nichtfunktional.md) sind die verbindlichen Anforderungen, die die obigen Voraussetzungen und Aktivitäten umsetzen. |
| [N2](N2-querschnittskonzepte.md) | [N2.4](N2-querschnittskonzepte.md#n24-authentifizierung-und-session) regelt die Authentifizierungsschranke, die in [S3.4](#s34-erstinbetriebnahme) Schritt 5 aktiv wird; [N2.6](N2-querschnittskonzepte.md#n26-logging) regelt den in [S3.3](#s33-persistente-zustandsbereiche) aufgeführten Bereich des Anwendungslogs; [N2.8](N2-querschnittskonzepte.md#n28-umgang-mit-geheimnissen) regelt die Zugangsdaten aus der Host-Konfiguration, die jeder ausgehende Aufruf trägt. |
| [`docs/arch/`](../arch/) | Die arc42-*Verteilungssicht* ist der maßgebliche Ort für das konkrete Deployment-Verfahren, den Dateiaufbau, die Webserver-Konfiguration, die Build-Pipeline und die Mechanik von Backup und Wiederherstellung, die bewusst aus S3 ausgeklammert sind. |
