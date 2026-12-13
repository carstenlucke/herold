# F2 — Anwendungsfälle

Anwendungsfälle im Sinne von Siedersleben (Kapitel 4.4): konkrete Interaktionsszenarien zwischen dem Anwender und dem System, die jeweils ein einziges, für den Anwender bedeutsames Ziel verfolgen und in einem stabilen Zustand enden. F2 ist die **systemgestützte Teilmenge** des in F1 beschriebenen Geschäftsprozesses: Jede Aktivität aus F1.1.2, bei der der Anwender mit Herold interagiert, erscheint hier als Anwendungsfall; systeminterne Schritte (z. B. Transkription, Generierung) sind keine Anwendungsfälle — sie stehen als Anwendungsfunktionen in F3.

Jeder Anwendungsfall wird mit einer tabellarischen Spezifikationsschablone nach Pohl & Rupp (2021), *Basiswissen Requirements Engineering* (5. Aufl., dpunkt.verlag), beschrieben. Attribute sind ausgefüllt, wo sich aussagekräftige Informationen angeben lassen; Abschnitte wie *Autoren*, *Priorität*, *Kritikalität*, *Quelle* und *Verantwortlicher Stakeholder* entfallen, weil sie zwischen den Anwendungsfällen dieses Einzelanwendersystems keine Unterscheidungskraft hätten. Querverweise auf F1, F3, N1 und das Datenmodell stehen unter *Qualitäten* und in den Szenarioschritten. Die Nummerierung ist stabil; sobald eine UC-ID von einem anderen Baustein referenziert wird, wird sie nicht mehr umnummeriert.

---

## F2.1 Übersicht der Anwendungsfälle

| ID | Anwendungsfall | Gruppe | Entspricht F1-Aktivität | Status |
|----|----------|-------|---------------------|--------|
| [UC-01](#uc-01--anmelden) | Anmelden | Zugang | — (Vorbedingung für A2) | ✅ |
| [UC-02](#uc-02--zweiten-faktor-einrichten) | Zweiten Faktor einrichten | Zugang | — (einmalige Einrichtung) | ✅ |
| [UC-03](#uc-03--zugang-wiederherstellen) | Zugang wiederherstellen | Zugang | — (Wiederherstellungszweig) | ✅ |
| [UC-04](#uc-04--abmelden) | Abmelden | Zugang | — (nach dem Prozess) | ✅ |
| [UC-05](#uc-05--sprachnotiz-aufnehmen) | Sprachnotiz aufnehmen | Notizfluss | A2 + A3 | ✅ |
| [UC-06](#uc-06--sprachnotiz-verarbeiten) | Sprachnotiz verarbeiten | Notizfluss | A4 (orchestriert A5–A6) | ✅ |
| [UC-07](#uc-07--generierten-inhalt-bearbeiten) | Generierten Inhalt bearbeiten | Notizfluss | A7 | ✅ |
| [UC-08](#uc-08--sprachnotiz-versenden) | Sprachnotiz versenden | Notizfluss | A8 | ✅ |
| [UC-09](#uc-09--sprachnotizen-durchsehen) | Sprachnotizen durchsehen | Verwaltung | — (übergreifend) | ✅ |
| [UC-10](#uc-10--sprachnotiz-ansehen) | Sprachnotiz ansehen | Verwaltung | — (übergreifend) | ✅ |
| [UC-11](#uc-11--sprachnotiz-löschen) | Sprachnotiz löschen | Verwaltung | — (übergreifend) | ✅ |
| [UC-12](#uc-12--einstellungen-ansehen) | Einstellungen ansehen | Konfiguration | — (unterstützend) | ✅ |
| [UC-13](#uc-13--dashboard-ansehen) | Dashboard ansehen | Verwaltung | — (zentraler Einstieg) | ✅ |

Statuslegende: ✅ fertig · 🚧 in Arbeit · ⬜ offen.

![F2-Anwendungsfalldiagramm — Herold](diagrams-png/f2-use-cases.png)

Das Diagramm zeigt die dem Anwender zugewandte Oberfläche von Herold, gegliedert entlang dreier orthogonaler Achsen: die vier F2-Abschnitte (*Zugang*, *Notizfluss*, *Verwaltung*, *Konfiguration*) als Pakethintergründe; die beiden externen `<<system>>`-Knoten, an die Herold innerhalb einzelner Szenarien delegiert — *OpenAI* (mit den beiden Diensten *Whisper API* und *Chat Completion API*, siehe [S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api) und [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api)) und *GitHub Issues*; sowie der Authentifizierungszustand je Anwendungsfall, codiert als Füllfarbe.

Die eingezeichneten Beziehungen zwischen den Anwendungsfällen ergeben sich unmittelbar aus den textuellen Spezifikationen unten:

- **`<<extend>>` von [UC-06](#uc-06--sprachnotiz-verarbeiten), [UC-07](#uc-07--generierten-inhalt-bearbeiten), [UC-08](#uc-08--sprachnotiz-versenden) und [UC-11](#uc-11--sprachnotiz-löschen) zu [UC-10](#uc-10--sprachnotiz-ansehen):** Am Erweiterungspunkt `Aktion in der Detailansicht` in [UC-10](#uc-10--sprachnotiz-ansehen) kann der Anwender optional einen dieser Notizfluss-Anwendungsfälle auslösen. Jede Erweiterung ist durch den Notizstatus geschützt, den sie voraussetzt — `status = recorded` für [UC-06](#uc-06--sprachnotiz-verarbeiten), `status = processed` für [UC-07](#uc-07--generierten-inhalt-bearbeiten) und [UC-08](#uc-08--sprachnotiz-versenden); [UC-11](#uc-11--sprachnotiz-löschen) ist in jedem Status erreichbar und trägt keine Bedingung. Die Bedingungen stehen an den Diagrammkanten, weil ein UML-*extend* zulässigerweise eine Erweiterungsbedingung trägt; dieselben Bedingungen erscheinen zusätzlich in der Zeile *Vorbedingungen* jedes Anwendungsfalls, damit dieser für sich lesbar bleibt.
- **`<<extend>>` von [UC-01](#uc-01--anmelden):** [UC-03](#uc-03--zugang-wiederherstellen) ist der Wiederherstellungszweig, der greift, wenn [UC-01](#uc-01--anmelden) nicht gelingen kann.
- **`<<include>>` von [UC-01](#uc-01--anmelden) zu [UC-02](#uc-02--zweiten-faktor-einrichten):** bedingt, geschützt durch die Kantenbeschriftung — läuft nur bei der ersten Anmeldung, wenn noch kein TOTP-Geheimnis eingerichtet ist.
- **`<<precedes>>` von [UC-02](#uc-02--zweiten-faktor-einrichten) zu [UC-03](#uc-03--zugang-wiederherstellen):** ein informeller Stereotyp, der hier eine zeitliche Vorbedingung bezeichnet (weder include noch extend); nach einer Wiederherstellung muss [UC-02](#uc-02--zweiten-faktor-einrichten) erneut durchlaufen werden (eingebettet in das nächste [UC-01](#uc-01--anmelden)), bevor die normale Nutzung fortgesetzt wird.

[UC-10](#uc-10--sprachnotiz-ansehen) fungiert damit als zentraler Knoten der Oberfläche, von dem aus der Anwender die Notizfluss-Aktionen erreicht, modelliert als vier Erweiterungen an einem einzigen Erweiterungspunkt `Aktion in der Detailansicht`. Die Wahl von `<<extend>>` statt `<<include>>` hält fest, dass [UC-10](#uc-10--sprachnotiz-ansehen) in sich vollständig ist (Nachbedingung: *keine Zustandsänderung*) und dass das Auslösen eines der vier Notizfluss-Anwendungsfälle eine optionale, bedingungsgeschützte Entscheidung des Anwenders ist — kein verpflichtender Teilablauf von [UC-10](#uc-10--sprachnotiz-ansehen).

Die an der Systemgrenze *Herold* angebrachte Randbedingungsnotiz hält die systemweite Vorbedingung fest, dass alle Anwendungsfälle außer [UC-01](#uc-01--anmelden), [UC-02](#uc-02--zweiten-faktor-einrichten) und [UC-03](#uc-03--zugang-wiederherstellen) eine authentifizierte Session erfordern — einmal erfasst, statt als zehn gleichförmige Kanten gezeichnet. Dieselbe Notiz dient zugleich als Legende für die Füllfarbe je Anwendungsfall: Der warme Farbton kennzeichnet die drei Anwendungsfälle, die ohne bestehende Session erreichbar sind, der kühle Farbton jeden Anwendungsfall, der eine Session erfordert (einschließlich [UC-04](#uc-04--abmelden) *Abmelden*, des einzigen Anwendungsfalls zum Authentifizierungszustand in F2.2, der eine Session voraussetzt).

---

## F2.2 Zugang

### UC-01 — Anmelden

| Abschnitt | Inhalt |
|---------|---------|
| **Bezeichner** | UC-01 |
| **Name** | Anmelden |
| **Beschreibung** | Der Anwender authentifiziert sich und erhält eine Session, die für alle weiteren Anwendungsfälle gilt. Bei der ersten Anmeldung wird der zweite Faktor als Teil dieses Anwendungsfalls eingebettet eingerichtet ([UC-02](#uc-02--zweiten-faktor-einrichten)); bei jeder weiteren Anmeldung wird der zuvor eingerichtete zweite Faktor geprüft. |
| **Auslösendes Ereignis** | Der Anwender öffnet Herold ohne aktive Session. |
| **Akteure** | Anwender (primär). |
| **Vorbedingungen** | An das Anwenderkonto ist ein API-Schlüssel gebunden; der Anwender besitzt den API-Schlüssel. |
| **Nachbedingungen** | Authentifizierte Session ist aktiv. |
| **Hauptszenario** | 1. Das System zeigt die Anmeldemaske.<br>2. Der Anwender gibt den API-Schlüssel als ersten Faktor ein.<br>3. Das System prüft den API-Schlüssel gegen `Operator.apiKeyHash`.<br>4. Ist kein bestätigtes TOTP-Geheimnis an das Konto gebunden, führt das System [UC-02](#uc-02--zweiten-faktor-einrichten) eingebettet als Teil dieser Anmeldung aus.<br>5. Andernfalls fordert das System das zeitbasierte Einmalpasswort an; der Anwender gibt den aktuellen Code ein; das System prüft ihn gegen `Operator.totpSecret` und weist einen bereits akzeptierten Code zurück (`Operator.totpLastAcceptedStep`).<br>6. Das System richtet eine authentifizierte Session ein.<br>7. Der Anwender gelangt zum Dashboard.<br><br>![UC-01 Anmelden — Hauptszenario](diagrams-png/f2-uc01-sign-in.png) |
| **Ausnahmeszenarien** | *API-Schlüssel wird zurückgewiesen:* Der Anwender kann es innerhalb der Ratenbegrenzung erneut versuchen; es wird keine Session eingerichtet.<br>*TOTP-Code schlägt fehl (weitere Anmeldung):* Der Anwender kann es innerhalb derselben Ratenbegrenzung erneut versuchen oder zu [UC-03](#uc-03--zugang-wiederherstellen) wechseln.<br>*Eingebettete Einrichtung schlägt fehl (erste Anmeldung):* siehe Ausnahmen von [UC-02](#uc-02--zweiten-faktor-einrichten); der Anmeldeversuch wird abgebrochen, und es wird keine Session eingerichtet; der Anwender startet [UC-01](#uc-01--anmelden) für einen neuen Versuch erneut. |
| **Qualitäten** | [NFR-15a-01](N1-nichtfunktional.md) *Zwei-Faktor-Authentifizierung im Browser*; [NFR-15a-02](N1-nichtfunktional.md) *Ratenbegrenzung und Sperre bei der Anmeldung*. |

### UC-02 — Zweiten Faktor einrichten

| Abschnitt | Inhalt |
|---------|---------|
| **Bezeichner** | UC-02 |
| **Name** | Zweiten Faktor einrichten |
| **Beschreibung** | Der Anwender bindet ein bestätigtes TOTP-Geheimnis an das Konto, sodass der zweite Faktor ab diesem Zeitpunkt für [UC-01](#uc-01--anmelden) zur Verfügung steht (auch für die noch laufende erste Anmeldung, wenn [UC-02](#uc-02--zweiten-faktor-einrichten) als deren Teil erreicht wurde). |
| **Auslösendes Ereignis** | [UC-01](#uc-01--anmelden) hat in Schritt 4 kein bestätigtes, an das Konto gebundenes TOTP-Geheimnis vorgefunden — bei der ersten Anmeldung oder bei der ersten Anmeldung, nachdem [UC-03](#uc-03--zugang-wiederherstellen) den zweiten Faktor gelöst hat. |
| **Akteure** | Anwender (primär). |
| **Vorbedingungen** | Der erste Faktor wurde innerhalb eines noch laufenden [UC-01](#uc-01--anmelden) geprüft, und derzeit ist kein bestätigtes TOTP-Geheimnis an das Konto gebunden. |
| **Nachbedingungen** | Ein bestätigtes TOTP-Geheimnis ist an das Konto gebunden (`Operator.totpSecret` und `Operator.totpConfirmedAt` belegt). |
| **Ergebnis** | Neues TOTP-Geheimnis ist an das Konto gebunden und vom Anwender in einer Authenticator-App seiner Wahl erfasst. |
| **Hauptszenario** | 1. Das System erzeugt ein neues TOTP-Geheimnis und bindet es vorläufig an das Konto.<br>2. Das System zeigt das Geheimnis in einer Form an, die eine Authenticator-App erfassen kann (scanbare Einrichtungsinformationen und das Geheimnis im Klartext als Rückfallebene).<br>3. Der Anwender registriert das Geheimnis in seiner Authenticator-App.<br>4. Der Anwender gibt einen Bestätigungscode ein, den der Authenticator aus dem neuen Geheimnis erzeugt.<br>5. Das System prüft den Bestätigungscode und markiert das Geheimnis als bestätigt; der Code gilt als verbraucht (`Operator.totpLastAcceptedStep`).<br><br>![UC-02 Zweiten Faktor einrichten — Hauptszenario](diagrams-png/f2-uc02-enrol-totp.png) |
| **Ausnahmeszenarien** | - *Bestätigungscode falsch:* Der Anwender versucht es erneut; das Geheimnis bleibt vorläufig, und es ist kein bestätigtes TOTP-Geheimnis gebunden.<br>- *Der Anwender bricht die Einrichtung vor der Bestätigung ab:* Das unbestätigte Geheimnis wird beim nächsten Einrichtungsversuch ersetzt; bis Schritt 5 gelingt, ist kein bestätigtes TOTP-Geheimnis gebunden. |
| **Qualitäten** | Es werden keine Backup-Codes ausgegeben. Der Wiederherstellungsweg bei verlorenem Authenticator ist [UC-03](#uc-03--zugang-wiederherstellen) (Out-of-Band-Wiederherstellungs-Token), keine gespeicherte Liste von Backup-Codes. |

### UC-03 — Zugang wiederherstellen

| Abschnitt | Inhalt |
|---------|---------|
| **Bezeichner** | UC-03 |
| **Name** | Zugang wiederherstellen |
| **Beschreibung** | Der Anwender erlangt wieder Zugang zu einem gesperrten Konto, indem er ein einmaliges Wiederherstellungs-Token einlöst, das er Out-of-Band auf dem Host abgelegt hat. Die Einlösung setzt den zweiten Faktor zurück und tauscht den API-Schlüssel aus. |
| **Auslösendes Ereignis** | Der Anwender hat den API-Schlüssel verloren, den Zugriff auf den Authenticator verloren oder beides — und kann [UC-01](#uc-01--anmelden) nicht abschließen. |
| **Akteure** | Anwender (primär). |
| **Vorbedingungen** | Der Anwender hat Out-of-Band-Schreibzugriff auf den Host und hat dort innerhalb der letzten 60 Minuten ein Wiederherstellungs-Token abgelegt (siehe [NFR-15a-04](N1-nichtfunktional.md) *Ablauf des Wiederherstellungs-Tokens*). Inhalt des Tokens ist eine geheime Zeichenkette nach Wahl des Anwenders. |
| **Nachbedingungen** | Keine authentifizierte Session; die Wiederherstellung selbst meldet den Anwender nicht an. Das gebundene TOTP ist gelöst (`Operator.totpSecret` und `Operator.totpConfirmedAt` geleert); ein neuer API-Schlüssel ist an das Konto gebunden (`Operator.apiKeyHash` ersetzt) und wurde dem Anwender genau einmal angezeigt. Das Wiederherstellungs-Token ist verbraucht. |
| **Hauptszenario** | 1. Der Anwender wählt in der Anmeldemaske die Option zur Wiederherstellung.<br>2. Das System prüft, ob ein Wiederherstellungs-Token vorhanden und nicht abgelaufen ist (siehe [NFR-15a-04](N1-nichtfunktional.md) *Ablauf des Wiederherstellungs-Tokens*).<br>3. Der Anwender gibt die geheime Zeichenkette des Tokens ein.<br>4. Das System prüft die eingegebene Zeichenkette gegen das Wiederherstellungs-Token und verbraucht das Token anschließend, sodass es nicht erneut eingelöst werden kann.<br>5. Das System löst das TOTP-Geheimnis und bindet einen neu erzeugten API-Schlüssel an das Konto.<br>6. Das System zeigt dem Anwender den neuen API-Schlüssel genau einmal an; der Anwender notiert ihn und kehrt zur Anmeldemaske zurück.<br><br>![UC-03 Zugang wiederherstellen — Hauptszenario](diagrams-png/f2-uc03-recover-access.png) |
| **Alternativszenarien** | - *Wiederherstellung abgeschlossen:* Der Anwender fährt mit [UC-01](#uc-01--anmelden) *Anmelden* unter Verwendung des neuen API-Schlüssels fort; da kein bestätigtes TOTP-Geheimnis gebunden ist, führt [UC-01](#uc-01--anmelden) eingebettet [UC-02](#uc-02--zweiten-faktor-einrichten) *Zweiten Faktor einrichten* aus (Schritt 4), bevor die normale Nutzung fortgesetzt wird. |
| **Ausnahmeszenarien** | - *Kein Wiederherstellungs-Token vorhanden, Token abgelaufen oder eingegebene Zeichenkette stimmt nicht überein:* Alle drei Fälle liefern dieselbe allgemeine Zurückweisung, ohne preiszugeben, welche Bedingung zutraf; Zurückweisungen unterliegen einer Ratenbegrenzung und werden geloggt.<br>- *Der Anwender schließt die Maske, bevor er den neuen API-Schlüssel in Schritt 6 notiert hat:* Der API-Schlüssel lässt sich nicht mehr abrufen; der Anwender muss [UC-03](#uc-03--zugang-wiederherstellen) mit einem neu abgelegten Wiederherstellungs-Token erneut durchlaufen. |
| **Qualitäten** | [NFR-15a-02](N1-nichtfunktional.md) *Ratenbegrenzung und Sperre bei der Anmeldung* (Wiederherstellungszweig); [NFR-15a-04](N1-nichtfunktional.md) *Ablauf des Wiederherstellungs-Tokens* (Gültigkeitsdauer von 60 Minuten ab dem Zeitpunkt der Ablage des Tokens); [N2.8](N2-querschnittskonzepte.md#n28-umgang-mit-geheimnissen) *Umgang mit Geheimnissen* (das Token-Geheimnis ist ein [OpaqueSecret](D2-datentypen.md#d26-opaquesecret), geprüft in konstanter Zeit). |

### UC-04 — Abmelden

| Abschnitt | Inhalt |
|---------|---------|
| **Bezeichner** | UC-04 |
| **Name** | Abmelden |
| **Beschreibung** | Der Anwender beendet die aktive Session. |
| **Auslösendes Ereignis** | Der Anwender möchte die Session beenden. |
| **Akteure** | Anwender (primär). |
| **Vorbedingungen** | Authentifizierte Session. |
| **Nachbedingungen** | Keine authentifizierte Session. |
| **Hauptszenario** | 1. Der Anwender löst die Abmeldung aus.<br>2. Das System macht die Session ungültig.<br>3. Der Anwender gelangt zurück zur Anmeldemaske. |

---

## F2.3 Notizfluss

Die vier Anwendungsfälle dieser Gruppe bilden das unterstützte Segment des Geschäftsprozesses aus F1.1.2 (Aktivitäten A2–A8). Jeder UC endet in einem stabilen Notizstatus (`recorded`, `processed` oder `sent`); der Anwender kann zwischen den UCs beliebig lange pausieren.

### UC-05 — Sprachnotiz aufnehmen

| Abschnitt | Inhalt |
|---------|---------|
| **Bezeichner** | UC-05 |
| **Name** | Sprachnotiz aufnehmen |
| **Beschreibung** | Der Anwender nimmt im Browser eine Audionotiz auf, wählt dabei einen Nachrichtentyp, füllt erforderliche Zusatzfelder aus und übermittelt die Notiz zur späteren Verarbeitung. |
| **Auslösendes Ereignis** | Der Anwender möchte eine Idee, eine Aufgabe oder eine Beobachtung per Sprache festhalten. |
| **Akteure** | Anwender (primär). |
| **Vorbedingungen** | Authentifizierte Session; mindestens ein konfigurierter Nachrichtentyp ist verfügbar. |
| **Nachbedingungen** | Die Sprachnotiz existiert im Status `recorded`; das Audiodokument liegt in der lokalen Audioablage. |
| **Hauptszenario** | 1. Der Anwender öffnet die Aufnahmemaske.<br>2. Der Anwender wählt einen Nachrichtentyp.<br>3. Deklariert der Typ Zusatzfelder (gemäß [D2.4](D2-datentypen.md#d24-messagetypedt) *MessageTypeDT* und [D2.7](D2-datentypen.md#d27-typespecificdata) *TypeSpecificData*), blendet das System sie ein, und der Anwender füllt die Pflichtfelder aus.<br>4. Der Anwender nimmt im Browser eine Audionotiz auf.<br>5. Der Anwender übermittelt die Aufnahme.<br>6. Das System validiert die Eingaben des Anwenders gegen das Typschema ([D2.7](D2-datentypen.md#d27-typespecificdata)) und das Audio gegen die Upload-Randbedingungen aus [NFR-15a-03](N1-nichtfunktional.md) *Validierung des Audio-Uploads*.<br>7. Das System speichert das Audiodokument (Lebenszyklus-Invarianten gemäß [D1.1](D1-datenmodell.md#voicenote)) und einen neuen Notizdatensatz und überführt diesen in den Status `recorded` ([D2.5](D2-datentypen.md#d25-notestatusdt)).<br><br>![UC-05 Sprachnotiz aufnehmen — Hauptszenario](diagrams-png/f2-uc05-capture-note.png) |
| **Alternativszenarien** | *Der Anwender bricht vor dem Übermitteln ab:* Es wird nichts gespeichert. |
| **Ausnahmeszenarien** | - *Typspezifische Validierung schlägt fehl:* Die betroffenen Felder werden markiert; der Anwender korrigiert sie und übermittelt erneut.<br>- *Audio besteht die Upload-Validierung nicht:* Der Anwender wird informiert; es wird keine Notiz angelegt.<br>- *Der Browser verweigert den Mikrofonzugriff:* Der Anwender wird informiert; es wird keine Notiz angelegt. |
| **Qualitäten** | [NFR-15a-03](N1-nichtfunktional.md) *Validierung des Audio-Uploads*; [NFR-13a-01](N1-nichtfunktional.md) *Mobile und Desktop-Nutzung*. |

### UC-06 — Sprachnotiz verarbeiten

| Abschnitt | Inhalt |
|---------|---------|
| **Bezeichner** | UC-06 |
| **Name** | Sprachnotiz verarbeiten |
| **Beschreibung** | Das System wandelt eine aufgenommene Audionotiz in strukturierten Inhalt (Titel, Body, optionale Zusatzfelder) um, während der Anwender auf das Ergebnis wartet. |
| **Auslösendes Ereignis** | Der Anwender möchte das aufgenommene Audio in strukturierten Notizinhalt umwandeln lassen. |
| **Akteure** | Anwender (primär); OpenAI Whisper API (unterstützend); OpenAI Chat Completion API (unterstützend). |
| **Vorbedingungen** | Eine Sprachnotiz existiert im Status `recorded`. |
| **Nachbedingungen** | Die Notiz befindet sich im Status `processed`, mit angefügtem strukturiertem Inhalt (Titel, Body, optionale Zusatzfelder); das Transkript bleibt bei der Notiz erhalten ([D1.1](D1-datenmodell.md#voicenote)). |
| **Hauptszenario** | 1. Der Anwender öffnet die Detailansicht der Notiz (siehe [UC-10](#uc-10--sprachnotiz-ansehen)).<br>2. Der Anwender stößt die Verarbeitung an.<br>3. Das System transkribiert das Audio über [S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api) *Whisper API*.<br>4. Das System löst den Nachrichtentyp auf ([D2.4](D2-datentypen.md#d24-messagetypedt)) und erzeugt aus dem Transkript über [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api) *Chat Completion API* strukturierten Inhalt.<br>5. Das System bereinigt das generierte Markdown ([AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung)) und speichert das Transkript zusammen mit dem strukturierten Inhalt.<br>6. Das System überführt die Notiz in den Status `processed` ([D2.5](D2-datentypen.md#d25-notestatusdt)).<br><br>![UC-06 Sprachnotiz verarbeiten — Hauptszenario](diagrams-png/f2-uc06-process-note.png) |
| **Alternativszenarien** | *Der Anwender verlässt die Seite während der Verarbeitung:* Der Abschluss ist nicht garantiert. Bei der Rückkehr findet der Anwender die Notiz entweder im Status `processed` oder weiterhin im Status `recorded` vor; im letzteren Fall wiederholt er [UC-06](#uc-06--sprachnotiz-verarbeiten). |
| **Ausnahmeszenarien** | - *Transkription schlägt fehl:* Die Notiz bleibt `recorded`; der Anwender wird informiert und kann es gemäß [NFR-12d-01](N1-nichtfunktional.md) *Synchrone Fehlerbehandlung* erneut versuchen.<br>- *Inhaltsgenerierung schlägt fehl:* wie oben. |
| **Qualitäten** | [NFR-12a-01](N1-nichtfunktional.md) *Synchrone Verarbeitung*; [NFR-12d-01](N1-nichtfunktional.md) *Synchrone Fehlerbehandlung*. |

### UC-07 — Generierten Inhalt bearbeiten

| Abschnitt | Inhalt |
|---------|---------|
| **Bezeichner** | UC-07 |
| **Name** | Generierten Inhalt bearbeiten |
| **Beschreibung** | Der Anwender verfeinert oder korrigiert den systemgenerierten Inhalt einer verarbeiteten Notiz, bevor er sie versendet. |
| **Auslösendes Ereignis** | Der Anwender möchte den systemgenerierten Inhalt verfeinern oder korrigieren. |
| **Akteure** | Anwender (primär). |
| **Vorbedingungen** | Notiz im Status `processed`. |
| **Nachbedingungen** | Die Notiz befindet sich weiterhin im Status `processed`; der Inhalt spiegelt die Änderungen wider. |
| **Hauptszenario** | 1. Der Anwender öffnet die Detailansicht der Notiz (siehe [UC-10](#uc-10--sprachnotiz-ansehen)).<br>2. Der Anwender bearbeitet Titel, Body oder Zusatzfelder.<br>3. Der Anwender speichert.<br>4. Das System bereinigt das bearbeitete Markdown ([AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung)) gemäß [NFR-15b-04](N1-nichtfunktional.md) *Bereinigung des Issue-Inhalts*, validiert die Zusatzfelder erneut gegen das Typschema ([D2.7](D2-datentypen.md#d27-typespecificdata)) und speichert die Änderungen.<br><br>![UC-07 Generierten Inhalt bearbeiten — Hauptszenario](diagrams-png/f2-uc07-edit-content.png) |
| **Alternativszenarien** | - *Der Anwender verlässt die Seite, ohne zu speichern:* Die Änderungen werden verworfen. |
| **Ausnahmeszenarien** | - *Validierung schlägt fehl:* Dem Anwender werden die betroffenen Felder angezeigt, und er korrigiert sie. |
| **Qualitäten** | [NFR-15b-04](N1-nichtfunktional.md) *Bereinigung des Issue-Inhalts*. |

### UC-08 — Sprachnotiz versenden

| Abschnitt | Inhalt |
|---------|---------|
| **Bezeichner** | UC-08 |
| **Name** | Sprachnotiz versenden |
| **Beschreibung** | Das System stellt aus der Notiz ein GitHub Issue zusammen, überträgt es an das konfigurierte Repository und hält anschließend die Issue-Referenz fest. |
| **Auslösendes Ereignis** | Der Anwender möchte die Notiz als GitHub Issue versenden. |
| **Akteure** | Anwender (primär); GitHub Issues (unterstützend). |
| **Vorbedingungen** | Notiz im Status `processed`. |
| **Nachbedingungen** | Notiz im Status `sent`; Issue-Referenz gespeichert. |
| **Hauptszenario** | 1. Der Anwender öffnet die Detailansicht der Notiz (siehe [UC-10](#uc-10--sprachnotiz-ansehen)).<br>2. Der Anwender löst den Versand aus.<br>3. Das System stellt aus der Notiz ein GitHub Issue zusammen, mit dem aus dem Typ aufgelösten Label ([D2.4](D2-datentypen.md#d24-messagetypedt)) und dem bereinigten Inhalt ([AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung)).<br>4. Das System überträgt das Issue über [S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api) *Issues API* an das konfigurierte GitHub-Repository.<br>5. Das System hält die resultierende Issue-Referenz an der Notiz fest und überführt diese in den Status `sent` ([D2.5](D2-datentypen.md#d25-notestatusdt)).<br><br>![UC-08 Sprachnotiz versenden — Hauptszenario](diagrams-png/f2-uc08-dispatch-note.png) |
| **Alternativszenarien** | - *Der Anwender verlässt die Seite während des Versands:* Der Abschluss ist nicht garantiert. Bei der Rückkehr findet der Anwender die Notiz entweder im Status `sent` oder weiterhin im Status `processed` vor; im letzteren Fall kann das Issue dennoch im GitHub-Repository existieren, daher prüft der Anwender dies dort, bevor er [UC-08](#uc-08--sprachnotiz-versenden) wiederholt. |
| **Ausnahmeszenarien** | - *GitHub liefert einen Fehler:* Die Notiz bleibt `processed`; der Anwender wird informiert und kann es gemäß [NFR-12d-01](N1-nichtfunktional.md) *Synchrone Fehlerbehandlung* erneut versuchen.<br>- *Netzwerkfehler während des Versands:* wie oben; das System nimmt nicht an, dass das Issue angelegt wurde. |
| **Qualitäten** | [NFR-12a-01](N1-nichtfunktional.md) *Synchrone Verarbeitung*; [NFR-12d-01](N1-nichtfunktional.md) *Synchrone Fehlerbehandlung*; [NFR-15b-04](N1-nichtfunktional.md) *Bereinigung des Issue-Inhalts*. |

---

## F2.4 Verwaltung

### UC-09 — Sprachnotizen durchsehen

| Abschnitt | Inhalt |
|---------|---------|
| **Bezeichner** | UC-09 |
| **Name** | Sprachnotizen durchsehen |
| **Beschreibung** | Der Anwender sieht die Sammlung der Sprachnotizen durch, um eine bestimmte zu finden oder einen Eindruck davon zu bekommen, was noch offen ist. |
| **Auslösendes Ereignis** | Der Anwender möchte einen Überblick über vergangene und offene Notizen. |
| **Akteure** | Anwender (primär). |
| **Vorbedingungen** | Authentifizierte Session. |
| **Nachbedingungen** | Keine Zustandsänderung. |
| **Hauptszenario** | 1. Der Anwender öffnet die Notizliste.<br>2. Das System zeigt die Notizen nach Aktualität sortiert an, jeweils mit Status, Nachrichtentyp, Zeitstempel und einer kurzen Zusammenfassung. |
| **Alternativszenarien** | - *Der Anwender schränkt die Liste ein (z. B. nach Status oder Nachrichtentyp):* Das System zeigt die Liste entsprechend neu an.<br>- *Der Anwender wählt eine Notiz:* weiter mit [UC-10](#uc-10--sprachnotiz-ansehen) *Sprachnotiz ansehen*.<br>- *Noch keine Notizen vorhanden:* Es wird ein Leerzustand mit Hinweistext angezeigt. |

### UC-10 — Sprachnotiz ansehen

| Abschnitt | Inhalt |
|---------|---------|
| **Bezeichner** | UC-10 |
| **Name** | Sprachnotiz ansehen |
| **Beschreibung** | Der Anwender sieht sich eine einzelne Notiz an: Status, Typ, Zeitstempel, Transkript und strukturierten Inhalt (sobald verarbeitet) sowie (falls versendet) die Issue-Referenz; er kann die Audioaufnahme abspielen. |
| **Auslösendes Ereignis** | Der Anwender möchte sich eine einzelne Notiz ansehen. |
| **Akteure** | Anwender (primär). |
| **Vorbedingungen** | Authentifizierte Session; die ausgewählte Notiz existiert. |
| **Nachbedingungen** | Keine Zustandsänderung. |
| **Hauptszenario** | 1. Das System zeigt die Detailansicht der Notiz: Status, Typ, Zeitstempel, Transkript und strukturierten Inhalt (falls vorhanden), Issue-Referenz (falls `sent`).<br>2. Der Anwender kann die Audioaufnahme abspielen (Lebenszyklus-Invarianten gemäß [D1.1](D1-datenmodell.md#voicenote)). |
| **Alternativszenarien** | - *Der Anwender stößt die Verarbeitung an:* weiter mit [UC-06](#uc-06--sprachnotiz-verarbeiten) *Sprachnotiz verarbeiten* (Status `recorded`).<br>- *Der Anwender bearbeitet den Inhalt:* weiter mit [UC-07](#uc-07--generierten-inhalt-bearbeiten) *Generierten Inhalt bearbeiten* (Status `processed`).<br>- *Der Anwender versendet die Notiz:* weiter mit [UC-08](#uc-08--sprachnotiz-versenden) *Sprachnotiz versenden* (Status `processed`).<br>- *Der Anwender löst das Löschen aus:* weiter mit [UC-11](#uc-11--sprachnotiz-löschen) *Sprachnotiz löschen* (beliebiger Status). |

### UC-11 — Sprachnotiz löschen

| Abschnitt | Inhalt |
|---------|---------|
| **Bezeichner** | UC-11 |
| **Name** | Sprachnotiz löschen |
| **Beschreibung** | Der Anwender entfernt einen Notizdatensatz samt Audiodokument unwiderruflich; ein bereits versendetes GitHub Issue bleibt unberührt. |
| **Auslösendes Ereignis** | Der Anwender möchte die Notiz loswerden. |
| **Akteure** | Anwender (primär). |
| **Vorbedingungen** | Authentifizierte Session; die ausgewählte Notiz existiert, in beliebigem Status. |
| **Nachbedingungen** | Die Notiz und ihr Audiodokument sind entfernt. Das versendete GitHub Issue (falls vorhanden) bleibt bestehen. |
| **Hauptszenario** | 1. Der Anwender öffnet die Detailansicht der Notiz (siehe [UC-10](#uc-10--sprachnotiz-ansehen)).<br>2. Der Anwender löst das Löschen aus.<br>3. Das System bittet den Anwender um Bestätigung, da die Aktion unwiderruflich ist.<br>4. Der Anwender bestätigt.<br>5. Das System entfernt den Notizdatensatz und sein Audiodokument in einem einzigen Alles-oder-nichts-Schritt (Lebenszyklus-Invarianten gemäß [D1.1](D1-datenmodell.md#voicenote)).<br><br>![UC-11 Sprachnotiz löschen — Hauptszenario](diagrams-png/f2-uc11-delete-note.png) |
| **Alternativszenarien** | - *Der Anwender bricht im Bestätigungsschritt ab:* Es ändert sich nichts. |
| **Ausnahmeszenarien** | - *Entfernen schlägt fehl:* Es wird nichts entfernt — die Notiz und ihr Audiodokument bleiben beide erhalten; der Anwender wird informiert und kann es erneut versuchen. |
| **Qualitäten** | Das Löschen ist einseitig und rein lokal — Herold rührt das GitHub Issue nicht an (F1.3; P1-Nicht-Ziel [NG-03](P1-ziele-rahmenbedingungen.md) *Lokaler Ticket-Lebenszyklus*). |

### UC-13 — Dashboard ansehen

| Abschnitt | Inhalt |
|---------|---------|
| **Bezeichner** | UC-13 |
| **Name** | Dashboard ansehen |
| **Beschreibung** | Der Anwender sieht sich einen Überblick über die Aktivität rund um Sprachnotizen auf einen Blick an: aggregierte Anzahlen je Verarbeitungsstatus (mit einer orthogonalen Fehleranzahl) und die neuesten Notizen. Das Dashboard ist das Standardziel nach der Anmeldung und der zentrale Einstieg, von dem aus die häufigste weiterführende Aktion — eine neue Notiz aufnehmen — erreicht wird. |
| **Auslösendes Ereignis** | Der Anwender möchte sich schnell über offene und jüngste Aktivitäten rund um Sprachnotizen orientieren oder hat sich gerade angemeldet. |
| **Akteure** | Anwender (primär). |
| **Vorbedingungen** | Authentifizierte Session. |
| **Nachbedingungen** | Keine Zustandsänderung. |
| **Hauptszenario** | 1. Der Anwender öffnet das Dashboard.<br>2. Das System zeigt aggregierte Anzahlen je `VoiceNote.status` (gemäß [D2.5](D2-datentypen.md#d25-notestatusdt), mit einer orthogonalen Fehleranzahl) sowie die neuesten Notizen mit Status, Nachrichtentyp, Zeitstempel und einer kurzen Zusammenfassung. |
| **Alternativszenarien** | - *Der Anwender wählt eine der neuesten Notizen:* weiter mit [UC-10](#uc-10--sprachnotiz-ansehen) *Sprachnotiz ansehen*.<br>- *Der Anwender löst eine neue Aufnahme aus:* weiter mit [UC-05](#uc-05--sprachnotiz-aufnehmen) *Sprachnotiz aufnehmen*.<br>- *Noch keine Notizen vorhanden:* Der Bereich der neuesten Notizen zeigt einen Leerzustand mit Hinweistext zusammen mit dem Einstieg zur Aufnahme der ersten Notiz. |

---

## F2.5 Konfiguration

### UC-12 — Einstellungen ansehen

| Abschnitt | Inhalt |
|---------|---------|
| **Bezeichner** | UC-12 |
| **Name** | Einstellungen ansehen |
| **Beschreibung** | Der Anwender sieht sich die aktiven, schreibgeschützten Systeminformationen an: das GitHub-Versandziel (Owner und Repository), den Authentifizierungszustand des Anwenders (zweiter Faktor bestätigt, API-Schlüssel aktiv) und die Produktidentifikation (Name, Version). |
| **Auslösendes Ereignis** | Der Anwender möchte die aktive Konfiguration einsehen. |
| **Akteure** | Anwender (primär). |
| **Vorbedingungen** | Authentifizierte Session. |
| **Nachbedingungen** | Keine Zustandsänderung. |
| **Hauptszenario** | 1. Der Anwender öffnet die Einstellungsmaske.<br>2. Das System zeigt die aktive Konfiguration in schreibgeschützter Form an. |
| **Alternativszenarien** | - *Der Anwender löst die Abmeldung aus:* weiter mit [UC-04](#uc-04--abmelden) *Abmelden*. |
| **Qualitäten** | Die Einstellungen sind schreibgeschützt; Konfigurationsänderungen erfolgen Out-of-Band auf dem Host (gemäß den Randbedingungen in P1 und dem Deployment in S3). |

---

## F2.6 Außerhalb des Umfangs von F2

- **Transkription, Inhaltsgenerierung, Versand an GitHub.** Aufrufe von Nachbarsystemen ohne Entscheidungspunkt für den Anwender — siehe [S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api), [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api), [S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api).
- **Markdown-Bereinigung.** Lokaler Algorithmus ohne Entscheidungspunkt für den Anwender — siehe [F3.AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung).
- **Typgesteuerte Auflösung der Konfiguration und typbezogene Eingabevalidierung.** Querschnittskonzepte — siehe [N2](N2-querschnittskonzepte.md), gestützt auf [D2.4](D2-datentypen.md#d24-messagetypedt) und [D2.7](D2-datentypen.md#d27-typespecificdata).
- **Abspielen der Audioaufnahme.** Schritt innerhalb von [UC-10](#uc-10--sprachnotiz-ansehen), kein eigenständiges Ziel.
- **Erneutes Verarbeiten und erneutes Versenden nach einem Fehlschlag.** Der Anwender wiederholt einfach [UC-06](#uc-06--sprachnotiz-verarbeiten) oder [UC-08](#uc-08--sprachnotiz-versenden); der Statusautomat ([D2.5](D2-datentypen.md#d25-notestatusdt)) macht Wiederholungen sicher.
- **Triage, Labeling über das Typ-Label hinaus, Kommentare oder Schließen von Issues auf GitHub-Seite.** Außerhalb von Herold (F1.3; P1-Nicht-Ziel [NG-03](P1-ziele-rahmenbedingungen.md)).
- **Zeitgesteuerte oder Batch-Verarbeitung.** Jeder Verarbeitungsschritt wird vom Anwender ausgelöst und läuft, während er auf das Ergebnis wartet; Herold verarbeitet nichts nach Zeitplan oder als Hintergrundjob, der die Interaktion des Anwenders überdauern würde (B2 nicht anwendbar; P1-Nicht-Ziel [NG-04](P1-ziele-rahmenbedingungen.md) *Asynchrone Verarbeitung*).
- **Zusammenarbeit mehrerer Anwender.** Ausgeschlossen durch [CON-3a-04](P1-randbedingungen.md) *Einzelbenutzersystem*.

---

## F2.7 Querverweise

| Baustein | Bedeutung für F2 |
|-------|-----------------|
| [F1](F1-geschaeftsprozesse.md) | Die Aktivitäten A2–A8 werden durch [UC-05](#uc-05--sprachnotiz-aufnehmen) bis [UC-08](#uc-08--sprachnotiz-versenden) realisiert; die Zugangs-UCs rahmen den Prozess ein. |
| [F3](F3-anwendungsfunktionen.md) | [AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung) *Markdown-Bereinigung* läuft innerhalb von [UC-06](#uc-06--sprachnotiz-verarbeiten), [UC-07](#uc-07--generierten-inhalt-bearbeiten), [UC-08](#uc-08--sprachnotiz-versenden). |
| [S1](S1-nachbarsysteme.md) | [S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api) und [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api) werden von [UC-06](#uc-06--sprachnotiz-verarbeiten) aufgerufen; [S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api) von [UC-08](#uc-08--sprachnotiz-versenden). |
| [D1](D1-datenmodell.md) | Sprachnotiz-Datensatz, Lebenszyklus-Invarianten des Audiodokuments, Issue-Referenz und Metadaten des Nachrichtentyps werden durchgängig referenziert. [UC-11](#uc-11--sprachnotiz-löschen) ist der einzige löschende Anwendungsfall. |
| [D2](D2-datentypen.md) | Der Statusautomat für `VoiceNote.status` ([D2.5](D2-datentypen.md#d25-notestatusdt)) regelt die Übergänge in [UC-05](#uc-05--sprachnotiz-aufnehmen), [UC-06](#uc-06--sprachnotiz-verarbeiten), [UC-08](#uc-08--sprachnotiz-versenden); die Bindungen des Nachrichtentyps ([D2.4](D2-datentypen.md#d24-messagetypedt)) steuern [UC-05](#uc-05--sprachnotiz-aufnehmen), [UC-06](#uc-06--sprachnotiz-verarbeiten), [UC-08](#uc-08--sprachnotiz-versenden); der Slot-Bestand ([D2.7](D2-datentypen.md#d27-typespecificdata)) wird in [UC-05](#uc-05--sprachnotiz-aufnehmen) und [UC-07](#uc-07--generierten-inhalt-bearbeiten) validiert. |
| [B1](B1-dialogspezifikation.md) | Maskenentwürfe und Dialogablauf für jeden UC. |
| [N1](N1-nichtfunktional.md) | Latenzbudget für [UC-06](#uc-06--sprachnotiz-verarbeiten) und [UC-08](#uc-08--sprachnotiz-versenden) ([NFR-12a-01](N1-nichtfunktional.md) *Synchrone Verarbeitung*); Fehlerbehandlung bei Wiederholung ([NFR-12d-01](N1-nichtfunktional.md) *Synchrone Fehlerbehandlung*); Ratenbegrenzung für [UC-01](#uc-01--anmelden), [UC-03](#uc-03--zugang-wiederherstellen) ([NFR-15a-02](N1-nichtfunktional.md) *Ratenbegrenzung und Sperre bei der Anmeldung*); Upload-Randbedingungen für Audio in [UC-05](#uc-05--sprachnotiz-aufnehmen) ([NFR-15a-03](N1-nichtfunktional.md) *Validierung des Audio-Uploads*); Ablauf des Wiederherstellungs-Tokens für [UC-03](#uc-03--zugang-wiederherstellen) ([NFR-15a-04](N1-nichtfunktional.md) *Ablauf des Wiederherstellungs-Tokens*); Inhaltsbereinigung für [UC-08](#uc-08--sprachnotiz-versenden) ([NFR-15b-04](N1-nichtfunktional.md) *Bereinigung des Issue-Inhalts*). |
| [N2](N2-querschnittskonzepte.md) | [N2.4](N2-querschnittskonzepte.md#n24-authentifizierung-und-session) trägt [UC-01](#uc-01--anmelden) bis [UC-04](#uc-04--abmelden) und sichert jeden weiteren Anwendungsfall ab; [N2.2](N2-querschnittskonzepte.md#n22-typgesteuerte-konfiguration) und [N2.3](N2-querschnittskonzepte.md#n23-validierung) wirken übergreifend auf [UC-05](#uc-05--sprachnotiz-aufnehmen) und [UC-07](#uc-07--generierten-inhalt-bearbeiten); [N2.5](N2-querschnittskonzepte.md#n25-fehlerbehandlung) regelt Fehlschläge von [UC-06](#uc-06--sprachnotiz-verarbeiten) und [UC-08](#uc-08--sprachnotiz-versenden); [N2.7](N2-querschnittskonzepte.md#n27-inhaltsbereinigung) läuft in [UC-06](#uc-06--sprachnotiz-verarbeiten), [UC-07](#uc-07--generierten-inhalt-bearbeiten), [UC-08](#uc-08--sprachnotiz-versenden); [N2.6](N2-querschnittskonzepte.md#n26-logging) und [N2.8](N2-querschnittskonzepte.md#n28-umgang-mit-geheimnissen) gelten durchgängig. |
| [E2](E2-glossar.md) | Definitionen für *Nachrichtentyp*, *Wiederherstellung* (Out-of-Band-Wiederherstellungsablauf), *Fine-grained PAT*, *Sprachnotiz*. |
