# N2 — Querschnittskonzepte

Querschnittskonzepte im Sinne von Siedersleben (Kapitel 4.7): einheitliche Strategien für Belange, die das *Verhalten oder Erscheinungsbild des Systems als Ganzes* betreffen, statt zu einer einzelnen Funktion, Entität oder einem einzelnen Anwendungsfall zu gehören. N2 hält fest, welcher Strategie ein wiederkehrender Belang folgt; Details, die nur eine einzelne Funktion oder Entität betreffen, bleiben an ihrer primären Stelle.

Jedes der folgenden Konzepte wird von mindestens zwei anderen Bausteinen *referenziert* — aber nie dort *definiert*. N2 sorgt dafür, dass diese Verweise stimmig bleiben: Die Strategie eines Querschnittsbelangs zu ändern, ist eine einzige Änderung an dieser Stelle und kein Durchgang durch F2, S1, D1, D2 und N1.

---

## N2.1 Konzeptkatalog

| ID | Konzept | Kurzbeschreibung |
|----|---------|------------------|
| [N2.2](#n22-typgesteuerte-konfiguration) | Typgesteuerte Konfiguration | Zentrale Auflösungsstelle für die Zuordnungen je `MessageTypeDT` (Slot-Inventar, Prompt, Label). |
| [N2.3](#n23-validierung) | Validierung | Strikte, schemagesteuerte Validierung der Anwendereingaben an den Grenzen, die sie entgegennehmen. |
| [N2.4](#n24-authentifizierung-und-session) | Authentifizierung und Session | Zwei-Faktor-Authentifizierung im Browser, ein einziger `Operator`, Out-of-Band-Wiederherstellung; alleinige Zugangskontrolle für jeden Anwendungsfall des Anwenders. |
| [N2.5](#n25-fehlerbehandlung) | Fehlerbehandlung | Synchron; fällt ein Nachbarsystem aus, rückt der Status der Entität nicht weiter, `errorMessage` wird befüllt, der Anwender wiederholt ausdrücklich. |
| [N2.6](#n26-logging) | Logging | Strukturiertes Log betrieblicher und sicherheitsrelevanter Ereignisse; enthält niemals Geheimnisse, Transkripte oder vom Anwender stammende Inhalte. |
| [N2.7](#n27-inhaltsbereinigung) | Inhaltsbereinigung | Vom Anwender stammende Inhalte gelten als nicht vertrauenswürdig und werden an jeder Persistenz- und Versandgrenze unschädlich gemacht. |
| [N2.8](#n28-umgang-mit-geheimnissen) | Umgang mit Geheimnissen | Geheimnisse verbleiben in Herold, erreichen nie den Browser, werden nie geloggt und nie im Hin und Zurück übertragen; die Prüfung erfolgt in konstanter Zeit. |

Der Katalog ist auf Spezifikationsebene abgeschlossen. Ein neues Querschnittskonzept hinzuzufügen, ist eine Spezifikationsänderung; häufiger ist der Fall, dass die Strategie eines bestehenden Konzepts verschärft wird.

---

## N2.2 Typgesteuerte Konfiguration

**Anliegen.** Herold unterstützt eine abgeschlossene Menge von Nachrichtentypen ([D2.4](D2-datentypen.md#d24-messagetypedt) *MessageTypeDT*). Mehrere Verhaltensweisen sind je Typ zugeordnet — das Slot-Inventar der Zusatzfelder, der Generierungs-Prompt, das GitHub-Label. Diese Zuordnungen müssen über eine zentrale Auflösungsstelle bezogen werden, damit das Hinzufügen oder Ändern eines Typs genau eine Konfigurationsstelle berührt und kein Verwender Wissen über Nachrichtentypen fest einprogrammiert.

**Strategie.**

- Der Katalog gültiger Kennungen ist abgeschlossen und steht in [D2.4](D2-datentypen.md#d24-messagetypedt). Das Slot-Inventar je Kennung ist auf Spezifikationsebene in [D2.7](D2-datentypen.md#d27-typespecificdata) festgelegt.
- Prompt und Label je Kennung stellt die Host-Konfiguration Out-of-Band bereit; sie gehören nicht zu den persistierten Daten der Anwendung ([D1](D1-datenmodell.md) modelliert sie nicht).
- Jeder Verwender ([UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen), [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api), [S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api), [UC-12](F2-anwendungsfaelle.md#uc-12--einstellungen-ansehen)) bezieht seine Zuordnung über diese zentrale Auflösungsstelle. Unbekannte Kennungen werden an der Grenze abgewiesen, an der sie auftreten.
- Die Trennung zwischen Spezifikations-/Code-Schicht (Katalog + Slot-Inventar) und Host-Konfigurationsschicht (Prompt + Label + Anzeigeattribute) wird durch [NFR-14a-01](N1-nichtfunktional.md) *Geschichtete Definition der Nachrichtentypen* bekräftigt.

**Querverweise.** [D2.4](D2-datentypen.md#d24-messagetypedt), [D2.7](D2-datentypen.md#d27-typespecificdata), [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api), [S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api), [NFR-14a-01](N1-nichtfunktional.md).

---

## N2.3 Validierung

**Anliegen.** Eingaben des Anwenders gelangen an zwei Stellen ins System: beim Absenden einer Aufnahme ([UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen)) und beim Speichern einer Bearbeitung ([UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten)). Beide müssen auf dieselbe Datenstruktur ([D2.7](D2-datentypen.md#d27-typespecificdata) *TypeSpecificData*) dieselben Regeln anwenden.

**Strategie.**

- Die Validierung ist *strikt*: Fehlende Pflicht-Slots, Werte mit falschem Typ und unbekannte Slot-Namen führen jeweils zur Abweisung.
- Die Validierung ist *schemagesteuert*: Das Schema ist das Slot-Inventar, das in [D2.7](D2-datentypen.md#d27-typespecificdata) für den zugeordneten `MessageTypeDT` deklariert ist.
- Die Validierung ist *begrenzt*: Freitextinhalte (Transkript, Titel, Body) und jeder Freitext- oder URL-Slot der typspezifischen Zusatzfelder haben eine Maximallänge. Die Grenze für den Body folgt der Längenbegrenzung für Issue-Bodys in GitHub Issues; da der versendete Issue-Body auch die typspezifischen Zusatzfelder enthält, wird der zusammengesetzte Body vor dem Versand gegen dieselbe Grenze geprüft, und eine zu große Notiz wird abgewiesen, ohne GitHub zu kontaktieren, und bleibt bearbeitbar. Die Grenze für das Transkript lässt reichlich Spielraum für Transkripte zulässiger Aufnahmen und schneidet nur missbräuchliche Eingaben ab. Für generierte Inhalte gelten dieselben Grenzen, weil sie die Bearbeitungsgrenze nie passieren: Ein zu langer generierter Titel wird gekürzt, und ein extrahierter Zusatzfeldwert, der gegen die Regeln seines Slots verstößt, wird verworfen.
- Die Validierung erfolgt an der Grenze, die die Eingabe entgegennimmt. Vor der Annahme der Eingabe wird nichts persistiert; bei Abweisung werden dem Anwender die betroffenen Felder angezeigt. Die Dialogebene ([B1](B1-dialogspezifikation.md)) gibt an, wo jeder Verstoß auf dem Bildschirm erscheint — *wie* er ermittelt wird, ist hier festgelegt.
- Die Audioaufnahme selbst wird nicht gegen dieses Schema validiert; ihre Format- und Größenvorgaben regelt [NFR-15a-03](N1-nichtfunktional.md) *Validierung des Audio-Uploads*, und sie gelten an der Upload-Grenze, die [S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api) speist.

**Querverweise.** [D2.7](D2-datentypen.md#d27-typespecificdata), [UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen), [UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten), [NFR-15a-03](N1-nichtfunktional.md), [B1](B1-dialogspezifikation.md).

---

## N2.4 Authentifizierung und Session

**Anliegen.** Der Browserzugriff auf jeden Anwendungsfall des Anwenders — außer den Abläufen für Anmeldung und Wiederherstellung selbst — muss an eine geprüfte Identität des Anwenders gebunden sein. Diese Zugangskontrolle muss für [UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen) bis [UC-13](F2-anwendungsfaelle.md#uc-13--dashboard-ansehen) einheitlich greifen; kein Anwendungsfall implementiert seine eigene Prüfung erneut. Die Wiederherstellung nach Verlust eines Faktors muss ohne privilegierten Shell-Zugang möglich sein ([NFR-14a-02](N1-nichtfunktional.md)).

**Strategie.**

- *Zwei Faktoren, ein Anwender.* Die Authentifizierung erfolgt über API-Schlüssel + TOTP gemäß [NFR-15a-01](N1-nichtfunktional.md). Der einzige `Operator` ([D1.1](D1-datenmodell.md#operator)) trägt beide Prüfwerte — `apiKeyHash` und `totpSecret` —, die Markierung `totpConfirmedAt` sowie `totpLastAcceptedStep`, wodurch jeder Code des zweiten Faktors nur einmal verwendbar ist. Es gibt höchstens eine Instanz des Anwenders ([CON-3a-04](P1-randbedingungen.md)).
- *Eine einzige Zugangskontrolle.* Eine Anfrage, die nicht beide Faktoren vorgewiesen hat und nicht zu den Abläufen für Anmeldung oder Wiederherstellung gehört, wird an der Grenze abgewiesen, bevor irgendein Anwendungsfall ausgeführt wird. Eine einmal aufgebaute Session bestätigt beide Faktoren für ihre gesamte Lebensdauer; die Abmeldung ([UC-04](F2-anwendungsfaelle.md#uc-04--abmelden)) ist der einzige vom Anwender ausgelöste Weg, sie zu beenden.
- *Out-of-Band-Wiederherstellung, nicht per E-Mail.* Die Wiederherstellung ([UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen)) läuft über das `RecoveryToken` ([D1.1](D1-datenmodell.md#recoverytoken)) — ein einzelnes, kurzlebiges Artefakt, das der Anwender in der Dateiablage des Hosts ablegt. Eine erfolgreiche Einlösung ersetzt beide Faktoren und zeigt den neuen API-Schlüssel genau einmal an. Die Gültigkeitsdauer des Tokens regelt [NFR-15a-04](N1-nichtfunktional.md); die drei Abweisungsgründe (fehlend, nicht passend, abgelaufen) sind von außen nicht unterscheidbar.
- *Ratenbegrenzung an der Zugangskontrolle.* Anmeldung und Wiederherstellung setzen Ratenbegrenzungen und Sperren je IP gemäß [NFR-15a-02](N1-nichtfunktional.md) durch. Die Begrenzung greift an derselben Grenze, an der die Zugangsdaten geprüft werden, und zwar vor dieser Prüfung.
- *Keine zweite Rolle.* Die Autorisierung ist entartet: Es gibt eine einzige Rolle mit vollem Zugriff auf alle Anwendungsfälle. Siehe [N2.9](#n29-außerhalb-des-umfangs-von-n2).

**Querverweise.** [UC-01](F2-anwendungsfaelle.md#uc-01--anmelden)–[UC-04](F2-anwendungsfaelle.md#uc-04--abmelden), [D1.1 *Operator*](D1-datenmodell.md#operator), [D1.1 *RecoveryToken*](D1-datenmodell.md#recoverytoken), [NFR-15a-01](N1-nichtfunktional.md), [NFR-15a-02](N1-nichtfunktional.md), [NFR-15a-04](N1-nichtfunktional.md), [NFR-14a-02](N1-nichtfunktional.md), [CON-3a-04](P1-randbedingungen.md).

---

## N2.5 Fehlerbehandlung

**Anliegen.** Die Verarbeitungs-Pipeline ([F1](F1-geschaeftsprozesse.md)) durchläuft nacheinander drei externe Dienste ([S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api), [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api), [S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api)), und jeder Schritt wird abgeschlossen, während der Anwender wartet ([NFR-12a-01](N1-nichtfunktional.md)). Fehler an jeder der drei Grenzen müssen gleich behandelt werden: sichtbar, ohne Datenverlust und ohne vorauseilende Zustandsfortschreibung.

**Strategie.**

- *Bei einem Fehler rückt der Status nicht weiter.* Die zulässigen Statusübergänge für `VoiceNote` sind in [D2.5](D2-datentypen.md#d25-notestatusdt) *NoteStatusDT* aufgeführt. Ein Übergang erfolgt nur, wenn der zugehörige Anwendungsfall erfolgreich abgeschlossen wurde. Fehler des Anbieters lassen den Status unverändert.
- *Ein Fehler wird als Datum festgehalten, nicht als Zustand.* Die Fehlerursache wird in `VoiceNote.errorMessage` ([D1.1](D1-datenmodell.md#voicenote)) eingetragen. `errorMessage` ist eine orthogonale Fehlermarkierung, kein Statuswert. Eine erfolgreiche Wiederholung leert das Feld.
- *Die Wiederholung ist eine ausdrückliche Aktion des Anwenders.* Keine automatischen Wiederholungen, keine Warteschlangen, keine Hintergrund-Worker ([NG-04](P1-ziele-rahmenbedingungen.md)). Der Anwender ruft denselben Anwendungsfall aus dem Dialog ([B1](B1-dialogspezifikation.md)) erneut auf.
- *Fehler an den Grenzen werden unverändert weitergegeben.* Fehler an [S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api), [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api) oder [S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api) werden gleich behandelt: Der Anwendungsfall meldet den Fehler dem Anwender, und es gelten die obigen Regeln. Ein Netzwerkfehler während eines Aufrufs an [S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api) gilt als Fehler; das System nimmt nicht an, dass das Issue angelegt wurde.
- *Eine Abweisung durch die Validierung ist kein Fehler.* Validierungsabweisungen ([N2.3](#n23-validierung)) erscheinen direkt am betroffenen Feld und befüllen `errorMessage` nicht; es wird nichts persistiert, also gibt es keinen fehlgeschlagenen Zustand, der zu markieren wäre.

**Querverweise.** [NFR-12a-01](N1-nichtfunktional.md), [NFR-12d-01](N1-nichtfunktional.md), [D2.5](D2-datentypen.md#d25-notestatusdt), [D1.1 *VoiceNote*](D1-datenmodell.md#voicenote), [S1.1](S1-nachbarsysteme.md#s11-konventionen), [NG-04](P1-ziele-rahmenbedingungen.md).

---

## N2.6 Logging

**Anliegen.** Das System benötigt eine betriebliche Aufzeichnung von Pipeline-Ereignissen und sicherheitsrelevanten Ereignissen. Dasselbe Log muss Einträge aus der gesamten Codebasis aufnehmen, ohne Geheimnisse, Transkripte oder vom Anwender stammende Inhalte preiszugeben. Das Log ist die einzige dauerhafte Quelle für Beobachtbarkeit; einen separaten Audit-Trail gibt es nicht (siehe [N2.9](#n29-außerhalb-des-umfangs-von-n2)).

**Strategie.**

- *Zwei Ereigniskategorien.* Betriebliche Ereignisse (Pipeline-Fortschritt, Ergebnisse von Aufrufen der Nachbarsysteme, Fehlerursachen) sind über `VoiceNote.id` ([D1.1](D1-datenmodell.md#voicenote)) zugeordnet. Sicherheitsereignisse (Ergebnisse der Authentifizierung, ausgelöste Ratenbegrenzungen, Abweisungen von Wiederherstellungs-Tokens gemäß [NFR-15a-04](N1-nichtfunktional.md)) tragen Quell-IP und Zeitstempel und werden an der in [N2.4](#n24-authentifizierung-und-session) beschriebenen Zugangskontrolle erzeugt.
- *Referenzieren, nie einbetten.* Ein betrieblicher Eintrag referenziert eine `VoiceNote` über ihre `id`; er bettet weder das `transcript` noch den generierten Inhalt noch das aufgenommene Audio ein. Diagnostische Tiefe ergibt sich aus der Entität selbst, nicht aus dem Log.
- *Schwärzung ist eine harte Regel.* Jedes Geheimnis, das die verbindliche Anforderung [NFR-15b-03](N1-nichtfunktional.md) *Schwärzung von Geheimnissen in Logs* aufführt — der eigene geheime Schlüssel der Anwendung, der API-Schlüssel des Anwenders, das TOTP-Geheimnis des Anwenders, Zugangsdaten Dritter (der OpenAI-API-Schlüssel, das GitHub Personal Access Token) sowie jedes Session- oder Bearer-Token —, muss maskiert werden, bevor der Eintrag die Anwendung verlässt. Die Regel wird einheitlich durchgesetzt, unabhängig von der Aufrufstelle.
- *Keine vom Anwender stammenden Inhalte.* Das Transkript, der generierte Titel und Body, die Slot-Werte je `MessageTypeDT` und die Bearbeitungen des Anwenders erscheinen nie in Log-Einträgen. Sie werden über `VoiceNote.id` *referenziert*.
- *Keine Spur personenbezogener Daten.* Die Quell-IP erscheint nur in Einträgen zu Sicherheitsereignissen (fehlgeschlagene Anmeldung, Sperre, Abweisung eines Wiederherstellungs-Tokens); betriebliche Einträge enthalten sie nicht.

**Querverweise.** [NFR-15b-03](N1-nichtfunktional.md), [NFR-15a-04](N1-nichtfunktional.md), [D1.1 *VoiceNote*](D1-datenmodell.md#voicenote), [D2.6](D2-datentypen.md#d26-opaquesecret).

---

## N2.7 Inhaltsbereinigung

**Anliegen.** Drei Inhaltsquellen sind aus Sicht des Systems *nicht vertrauenswürdig*: das Sprache-zu-Text-Transkript ([S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api)), der generierte Titel und Body ([S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api)) sowie die manuellen Bearbeitungen des Anwenders ([UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten)). Alle drei fließen in `VoiceNote.processedBody` ([D1.1](D1-datenmodell.md#voicenote)) und weiter in das versendete Issue ([S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api)), wo nachgelagerte Leser — Menschen wie KI-Agenten — das Vorgefundene darstellen oder ihm folgen können.

**Strategie.**

- *Eine Bereinigungsfunktion, mehrere Aufrufstellen.* Der algorithmische Kern ist [F3.AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung) *Markdown-Bereinigung*, idempotent und wiederverwendbar. Die querschnittliche Regel legt fest, *wann* sie ausgeführt werden muss.
- *An jeder Persistenz- und Versandgrenze ausführen.* Generierter Inhalt wird vor der Persistierung bereinigt ([UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten)); Bearbeitungen des Anwenders werden vor der Persistierung bereinigt ([UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten)); der zu versendende Body wird unmittelbar vor dem Push erneut bereinigt ([UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden)). Die Idempotenz macht den wiederholten Aufruf unbedenklich.
- *Sichtbare Abgrenzung im versendeten Body.* Gemäß [NFR-15b-04](N1-nichtfunktional.md) muss der versendete Issue-Body vom Anwender stammende Inhalte sichtbar von der durch die Anwendung erzeugten Struktur trennen, damit ein nachgelagerter Leser beides auch dort unterscheiden kann, wo der Inhalt die Bereinigung übersteht.
- *Prompts sind keine Inhalte.* Der konfigurierte Vorverarbeitungs-Prompt eines `MessageTypeDT`-Werts erscheint nie im versendeten Body und erreicht nie den Browser ([NFR-15b-02](N1-nichtfunktional.md)). Prompt-Material und vom Anwender stammende Inhalte werden durchgängig getrennt gehalten.

**Querverweise.** [F3.AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung), [NFR-15b-04](N1-nichtfunktional.md), [NFR-15b-02](N1-nichtfunktional.md), [UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten), [UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten), [UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden), [D1.1 *VoiceNote*](D1-datenmodell.md#voicenote).

---

## N2.8 Umgang mit Geheimnissen

**Anliegen.** Geheimes Material gibt es an vier Stellen: den API-Schlüssel des Anwenders (als Hash in `Operator.apiKeyHash` abgelegt), das TOTP-Geheimnis des Anwenders (`Operator.totpSecret`), das Wiederherstellungs-Token (`RecoveryToken.token`) und die vom Host bereitgestellten Zugangsdaten Dritter (OpenAI, GitHub), die bei jedem ausgehenden Aufruf aus [S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api), [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api) und [S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api) mitgeführt werden. Alle müssen gleich behandelt werden: vorhanden, wo sie gebraucht werden, und nirgends sonst.

**Strategie.**

- *Eine Typkennzeichnung, ein Regelwerk.* Jedes Geheimnis ist als `OpaqueSecret` ([D2.6](D2-datentypen.md#d26-opaquesecret)) typisiert. Die Regeln für den Umgang — nie angezeigt, nie geloggt, nie im Hin und Zurück übertragen, Prüfung in konstanter Zeit — hängen am Typ, nicht an der Aufrufstelle. Ein Verwender, der ein `OpaqueSecret` hält, kann sich ihnen nicht entziehen.
- *Verbleib in Herold.* Zugangsdaten Dritter verlassen Herold nie ([NFR-15b-01](N1-nichtfunktional.md)). Der Browser bekommt sie in nichts zu sehen, was er sendet oder empfängt.
- *Konfigurierte Prompts sind keine Geheimnisse, folgen aber demselben Weg.* Vorverarbeitungs-Prompts je `MessageTypeDT` dürfen nicht an den Browser übertragen werden ([NFR-15b-02](N1-nichtfunktional.md)). [UC-12](F2-anwendungsfaelle.md#uc-12--einstellungen-ansehen) zeigt nur die vom Anwender auswählbaren Attribute (Label, Icon, GitHub-Label, Slot-Schema).
- *Prüfen, nicht auslesen.* Der API-Schlüssel des Anwenders wird bei der Anmeldung vorgelegt und gegen den gespeicherten Hash geprüft; er wird nie ausgelesen. Das TOTP-Geheimnis wird einmal eingerichtet und je Code geprüft; der Rohwert wird nie zurückgelesen. Wiederherstellungsabläufe *ersetzen*, sie *offenbaren* nie — einzige Ausnahme ist der frisch erzeugte API-Schlüssel, der am Ende von [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) genau einmal angezeigt wird.
- *Vergleich in konstanter Zeit.* Jeder Gleichheitsvergleich, der über den Erfolg einer Authentifizierung oder Wiederherstellung entscheidet, läuft in konstanter Zeit auf der Byte-Darstellung des Werts ([D2.6](D2-datentypen.md#d26-opaquesecret), [NFR-15a-01](N1-nichtfunktional.md)).
- *In Logs geschwärzt.* Jedes Geheimnis durchläuft den in [N2.6](#n26-logging) beschriebenen Schwärzungsmechanismus, bevor ein Log-Eintrag die Anwendung verlässt.

**Querverweise.** [D2.6](D2-datentypen.md#d26-opaquesecret), [D1.1 *Operator*](D1-datenmodell.md#operator), [D1.1 *RecoveryToken*](D1-datenmodell.md#recoverytoken), [NFR-15b-01](N1-nichtfunktional.md), [NFR-15b-02](N1-nichtfunktional.md), [NFR-15b-03](N1-nichtfunktional.md), [NFR-15a-01](N1-nichtfunktional.md), [UC-12](F2-anwendungsfaelle.md#uc-12--einstellungen-ansehen), [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen).

---

## N2.9 Außerhalb des Umfangs von N2

Mehrere Querschnittsbelange, die Siedersleben als typische Beispiele nennt, sind in diesem System bewusst keine Konzepte:

- **Mandantenfähigkeit.** Herold ist ein Einzelanwender-System ([CON-3a-04](P1-randbedingungen.md), [NG-01](P1-ziele-rahmenbedingungen.md)). Alle Daten gehören einem einzigen `Operator`; keine Entität trägt ein Mandantenmerkmal.
- **Autorisierung / Rollenkonzept.** Eine einzige Rolle; jede authentifizierte Anfrage hat Zugriff auf jeden Anwendungsfall. Die Zugangskontrolle der Authentifizierung ([N2.4](#n24-authentifizierung-und-session)) ist die einzige Zugriffskontrolle. Rollen und Berechtigungen für mehrere Benutzer liegen ausdrücklich außerhalb des Umfangs ([NG-01](P1-ziele-rahmenbedingungen.md)).
- **Historisierung / Audit-Trail.** Das System bewahrt keine früheren Versionen eines Felds auf. Bearbeitungen in [UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten) überschreiben `VoiceNote.processedTitle` und `VoiceNote.processedBody`; das Löschen in [UC-11](F2-anwendungsfaelle.md#uc-11--sprachnotiz-löschen) ist unumkehrbar. Neben dem in [N2.6](#n26-logging) beschriebenen Betriebs- und Sicherheitslog gibt es kein eigenes Audit-Log der Anwenderaktionen; siehe [N1 § 15d](N1-nichtfunktional.md) *Audit-Anforderungen* (nicht anwendbar).

Diese Punkte sind ausdrücklich vermerkt, damit das Fehlen der jeweiligen Strategie als bewusste Entscheidung und nicht als Versäumnis erkennbar ist.

---

## N2.10 Querverweise

| Baustein | Bedeutung für N2 |
|-------|-----------------|
| [P1](P1-ziele-rahmenbedingungen.md) | [CON-3a-04](P1-randbedingungen.md) (Einzelbenutzer) sowie [NG-01](P1-ziele-rahmenbedingungen.md) und [NG-04](P1-ziele-rahmenbedingungen.md) begrenzen die nicht anwendbaren Belange in [N2.9](#n29-außerhalb-des-umfangs-von-n2) und die synchrone Behandlung in [N2.5](#n25-fehlerbehandlung). |
| [F1](F1-geschaeftsprozesse.md) | Die Pipeline, deren Fehlersemantik [N2.5](#n25-fehlerbehandlung) regelt. |
| [F2](F2-anwendungsfaelle.md) | Der Ablauf für Anmeldung / Wiederherstellung ([UC-01](F2-anwendungsfaelle.md#uc-01--anmelden)–[UC-04](F2-anwendungsfaelle.md#uc-04--abmelden)) ist die sichtbare Seite von [N2.4](#n24-authentifizierung-und-session); [UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen)–[UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden) ist die sichtbare Seite von [N2.5](#n25-fehlerbehandlung) und [N2.7](#n27-inhaltsbereinigung); [UC-12](F2-anwendungsfaelle.md#uc-12--einstellungen-ansehen) ist die sichtbare Seite von [N2.2](#n22-typgesteuerte-konfiguration) und [N2.8](#n28-umgang-mit-geheimnissen). |
| [F3](F3-anwendungsfunktionen.md) | [AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung) ist der algorithmische Kern von [N2.7](#n27-inhaltsbereinigung). |
| [B1](B1-dialogspezifikation.md) | Zeigt die Validierungsergebnisse aus [N2.3](#n23-validierung), die Fehlermeldungen aus [N2.5](#n25-fehlerbehandlung) und die Dialoge für Anmeldung / Wiederherstellung, die den Zugang nach [N2.4](#n24-authentifizierung-und-session) kontrollieren. |
| [D1](D1-datenmodell.md) | Die Struktur von `VoiceNote.metadata` regeln [N2.2](#n22-typgesteuerte-konfiguration) / [N2.3](#n23-validierung); `errorMessage` trägt [N2.5](#n25-fehlerbehandlung); `Operator` und `RecoveryToken` bilden die Grundlage von [N2.4](#n24-authentifizierung-und-session) und [N2.8](#n28-umgang-mit-geheimnissen). |
| [D2](D2-datentypen.md) | [D2.4](D2-datentypen.md#d24-messagetypedt) und [D2.7](D2-datentypen.md#d27-typespecificdata) stützen [N2.2](#n22-typgesteuerte-konfiguration) / [N2.3](#n23-validierung); [D2.5](D2-datentypen.md#d25-notestatusdt) stützt [N2.5](#n25-fehlerbehandlung); [D2.6](D2-datentypen.md#d26-opaquesecret) stützt [N2.8](#n28-umgang-mit-geheimnissen). |
| [S1](S1-nachbarsysteme.md) | [S1.1](S1-nachbarsysteme.md#s11-konventionen) und [S1.3](S1-nachbarsysteme.md#s13-nb-02--openai-whisper-api)–[S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api) setzen [N2.5](#n25-fehlerbehandlung) und [N2.8](#n28-umgang-mit-geheimnissen) konkret um; [S1.4](S1-nachbarsysteme.md#s14-nb-03--openai-chat-completion-api) und [S1.5](S1-nachbarsysteme.md#s15-nb-04--github-issues-api) verwenden die von [N2.2](#n22-typgesteuerte-konfiguration) aufgelösten Zuordnungen. |
| [N1](N1-nichtfunktional.md) | Die NFRs 12a-01, 12d-01, 14a-01, 14a-02, 14c-01, 15a-01, 15a-02, 15a-03, 15a-04, 15b-01, 15b-02, 15b-03, 15b-04 sind die verbindlichen Anforderungen, die die obigen Strategien an den Grenzen umsetzen. |
