# B1 — Dialogspezifikation

Dialogspezifikation im Sinne von Siedersleben (Kapitel 4.5): die Bildschirme, die Herold dem Anwender bietet, die Navigation zwischen ihnen und die Dialogmuster, die mehrere Bildschirme gemeinsam nutzen. B1 beschreibt, **was jeder Bildschirm dem Anwender bietet** und **wie die Bildschirme zusammenhängen** — unabhängig von visueller Gestaltungssprache, Komponentenbibliothek oder Frontend-Technologie. Die visuelle Identität (Farbe, Typografie, Glow, Abstände) ist *nicht* Teil von B1; sie ist in `DESIGN.md` festgelegt und wird von jedem hier beschriebenen Bildschirm einheitlich übernommen.

Jeder Bildschirm realisiert einen oder mehrere Anwendungsfälle aus F2; umgekehrt wird jeder für den Anwender bedeutsame Schritt in F2 von genau einem Bildschirm in B1 dargestellt. Die Zuordnung ist in B1.1 festgehalten und wird in B1.3 je Bildschirm wiederholt. Die Nummerierung der Dialogkennungen (`DLG-xx`) ist stabil; sobald eine ID von einem anderen Baustein referenziert wird, wird sie nicht mehr umnummeriert.

**Inhalt**

- [B1.1 Dialogübersicht](#b11-dialogübersicht)
- [B1.2 Vorlage für die Spezifikation je Bildschirm](#b12-vorlage-für-die-spezifikation-je-bildschirm)
  - [B1.2.1 Übersichtstabelle](#b121-übersichtstabelle)
  - [B1.2.2 GUI Statik](#b122-gui-statik)
  - [B1.2.3 GUI Dynamik](#b123-gui-dynamik)
  - [B1.2.4 Dialoge mit mehreren Zuständen](#b124-dialoge-mit-mehreren-zuständen)
- [B1.3 Dialogspezifikationen](#b13-dialogspezifikationen)
  - [B1.3.1 Zugang](#b131-zugang)
    - [DLG-01 — Anmeldung (erster Faktor)](#dlg-01--anmeldung-erster-faktor)
    - [DLG-02 — Prüfung des zweiten Faktors](#dlg-02--prüfung-des-zweiten-faktors)
    - [DLG-03 — Einrichtung des zweiten Faktors](#dlg-03--einrichtung-des-zweiten-faktors)
    - [DLG-04 — Wiederherstellung](#dlg-04--wiederherstellung)
    - [DLG-05 — Wiederherstellungsergebnis](#dlg-05--wiederherstellungsergebnis)
  - [B1.3.2 Notizfluss](#b132-notizfluss)
    - [DLG-09 — Sprachnotiz aufnehmen](#dlg-09--sprachnotiz-aufnehmen)
  - [B1.3.3 Verwaltung](#b133-verwaltung)
    - [DLG-06 — Dashboard](#dlg-06--dashboard)
    - [DLG-07 — Notizliste](#dlg-07--notizliste)
    - [DLG-08 — Notizdetail](#dlg-08--notizdetail)
  - [B1.3.4 Konfiguration](#b134-konfiguration)
    - [DLG-10 — Einstellungen](#dlg-10--einstellungen)
- [B1.4 Querschnittliche Dialogmuster](#b14-querschnittliche-dialogmuster)
  - [B1.4.1 Anwendungsrahmen](#b141-anwendungsrahmen)
  - [B1.4.2 Umleitung ohne Authentifizierung](#b142-umleitung-ohne-authentifizierung)
  - [B1.4.3 Rückmeldung bei synchronen Operationen](#b143-rückmeldung-bei-synchronen-operationen)
  - [B1.4.4 Synchrone Fehlerbehandlung](#b144-synchrone-fehlerbehandlung)
  - [B1.4.5 Bestätigungsdialoge](#b145-bestätigungsdialoge)
  - [B1.4.6 Rückmeldung zur Formularvalidierung](#b146-rückmeldung-zur-formularvalidierung)
  - [B1.4.7 Leerzustände](#b147-leerzustände)
  - [B1.4.8 Einmalige Anzeige von Geheimnissen](#b148-einmalige-anzeige-von-geheimnissen)
  - [B1.4.9 Mobile Nutzung](#b149-mobile-nutzung)
- [B1.5 Außerhalb des Umfangs von B1](#b15-außerhalb-des-umfangs-von-b1)
- [B1.6 Querverweise](#b16-querverweise)

---

## B1.1 Dialogübersicht

| ID | Bildschirm | Gruppe | Realisiert UC | Anmeldung erforderlich |
|----|--------|-------|-------------|---------------|
| [DLG-01](#dlg-01--anmeldung-erster-faktor) | Anmeldung (erster Faktor) | Zugang | [UC-01](F2-anwendungsfaelle.md#uc-01--anmelden) (Schritte 1–3) | nein |
| [DLG-02](#dlg-02--prüfung-des-zweiten-faktors) | Prüfung des zweiten Faktors | Zugang | [UC-01](F2-anwendungsfaelle.md#uc-01--anmelden) (Schritt 5) | nein (mitten im Ablauf) |
| [DLG-03](#dlg-03--einrichtung-des-zweiten-faktors) | Einrichtung des zweiten Faktors | Zugang | [UC-02](F2-anwendungsfaelle.md#uc-02--zweiten-faktor-einrichten) | nein (mitten im Ablauf) |
| [DLG-04](#dlg-04--wiederherstellung) | Wiederherstellung | Zugang | [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) (Schritte 1–4) | nein |
| [DLG-05](#dlg-05--wiederherstellungsergebnis) | Wiederherstellungsergebnis | Zugang | [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) (Schritt 6) | ja (nach der Wiederherstellung) |
| [DLG-06](#dlg-06--dashboard) | Dashboard | Verwaltung | [UC-13](F2-anwendungsfaelle.md#uc-13--dashboard-ansehen) | ja |
| [DLG-07](#dlg-07--notizliste) | Notizliste | Verwaltung | [UC-09](F2-anwendungsfaelle.md#uc-09--sprachnotizen-durchsehen) | ja |
| [DLG-08](#dlg-08--notizdetail) | Notizdetail | Verwaltung / Notizfluss | [UC-10](F2-anwendungsfaelle.md#uc-10--sprachnotiz-ansehen) (Hauptdialog); [UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten), [UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten), [UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden), [UC-11](F2-anwendungsfaelle.md#uc-11--sprachnotiz-löschen) (von hier aus gestartet) | ja |
| [DLG-09](#dlg-09--sprachnotiz-aufnehmen) | Sprachnotiz aufnehmen | Notizfluss | [UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen) | ja |
| [DLG-10](#dlg-10--einstellungen) | Einstellungen | Konfiguration | [UC-12](F2-anwendungsfaelle.md#uc-12--einstellungen-ansehen) | ja |

Der systemweite Anwendungsrahmen (Anwendungskopf, Navigation, Abmelde-Element) wird in B1.4 beschrieben und nicht als eigenständiger Dialog, da er in jeden authentifizierten Bildschirm eingebettet ist und kein eigenes Ziel verfolgt.

![B1-Navigationskarte der Dialoge — Herold](diagrams-png/b1-navigation.png)

Die Navigationskarte zeigt, wie sich der Anwender zwischen den Dialogen bewegt. Die beiden Cluster-Hintergründe trennen die nicht authentifizierten *Zugangs*-Dialoge von denen, die über eine *authentifizierte Session* erreicht werden. Die Füllfarbe je Dialog folgt der Kodierung aus F2: warme Töne für Dialoge, die ohne bestehende Session erreichbar sind, ein kühler Ton für Dialoge, die eine Session voraussetzen ([DLG-05](#dlg-05--wiederherstellungsergebnis) liegt dazwischen — die Wiederherstellung ist gelungen, eine Session ist aber noch nicht aufgebaut).

Innerhalb des authentifizierten Clusters wird der dauerhafte Navigationsrahmen (seitliche Navigation auf dem Desktop, untere Navigation auf Mobilgeräten) in einer Randnotiz zusammengefasst statt als N×N Kanten dargestellt, da jeder authentifizierte Bildschirm dieselben vier Ziele anbietet — *Dashboard*, *Record*, *Notes*, *Settings* — sowie das Element *Sign out*, das den Cluster vollständig verlässt (siehe B1.4). [DLG-10](#dlg-10--einstellungen) *Einstellungen* erscheint daher in der Karte ohne eigene Ablaufkanten; dieser Dialog ist ausschließlich über den Anwendungsrahmen erreichbar.

---

## B1.2 Vorlage für die Spezifikation je Bildschirm

Jeder Eintrag in B1.3 besteht aus einer Übersichtstabelle, gefolgt von zwei formalen Unterabschnitten (*GUI Statik* und *GUI Dynamik*). Die Übersicht hält Absicht und Qualitäten fest; die formalen Unterabschnitte zählen jedes Feld und jede Aktion auf.

### B1.2.1 Übersichtstabelle

| Abschnitt | Bedeutung |
|---------|---------|
| **Kennung** | Stabile `DLG-xx`-ID. |
| **Name** | Lesbarer Name des Bildschirms. |
| **Realisiert** | UC(s) aus F2 und die konkreten Szenarioschritte, die hier dargestellt werden. |
| **Zweck** | Ein Satz dazu, was der Anwender auf diesem Bildschirm erreicht. |
| **Einstiegspunkte** | Wie der Anwender diesen Bildschirm erreicht. |
| **Layoutbereiche** | Logische Bereiche des Bildschirms (Kopf, Hauptinhalt, Aktionsbereich, Seitenleisten), unabhängig vom pixelgenauen Layout. |
| **Ergebnisse** | Resultierende Bildschirmübergänge je Aktion (Erfolg, Fehlschlag, Abbruch). Die vollständige Aufzählung der Felder steht unten in *GUI Statik*, die vollständige Aufzählung der Aktionen unten in *GUI Dynamik*. |
| **Validierung** | Validierungsregeln auf Dialogebene. Die algorithmische Validierung steht in [N2](N2-querschnittskonzepte.md) *Validierung* (gestützt auf [D2.7](D2-datentypen.md#d27-typespecificdata)); hier steht nur, was der Anwender wann sieht. |
| **Leer-/Lade-/Fehlerzustände** | Was der Bildschirm zeigt, wenn keine Daten vorliegen, während eine synchrone Operation läuft oder wenn die letzte Aktion fehlgeschlagen ist. |
| **Qualitäten** | Querverweise auf N1 (NFRs) und N2 (Querschnittskonzepte), wo relevant. |

### B1.2.2 GUI Statik

Eine Tabelle, die jedes Feld des Dialogs aufzählt. Die Feldzeilen stehen in der Reihenfolge, in der sie auf dem Bildschirm erscheinen.

| Spalte | Bedeutung |
|--------|---------|
| **Feld** | Die Beschriftung, die der Anwender sieht, oder — bei unbeschrifteten visuellen Elementen — eine kurze Nominalphrase. |
| **Art** | Eine von: `display` (reine Ausgabe), `input (mandatory)` (Pflichteingabe), `input (optional)` (optionale Eingabe). |
| **Abbildung** | Verweis in [D1](D1-datenmodell.md) als `Entity.attribute` oder `—` für Felder ohne persistentes Gegenstück (z. B. flüchtige Eingaben, die gegen einen Hash geprüft werden, oder rein gestaltende Elemente). Spiegelt ein Feld mehr als ein Attribut wider, werden mehrere Abbildungen kommagetrennt aufgeführt. |
| **Vorbelegung** | Der vorausgefüllte Wert, die Regel, nach der er abgeleitet wird, oder `—`, wenn das Feld beim Aufruf leer ist. |

### B1.2.3 GUI Dynamik

Eine Liste, die jedes aktionsauslösende Bedienelement des Dialogs aufzählt. Jede Aktion umfasst:

- **Auslöser** — die Geste oder das Bedienelement, das die Aktion auslöst (z. B. *Klick auf den Button Verify*).
- **Vorbedingungen** — Bedingungen, die erfüllt sein müssen, damit die Aktion zulässig ist; `None` (keine), wenn die Aktion immer verfügbar ist.
- **Wirkung** — was geschieht, ausgedrückt als Übergang zu einem Zielbildschirm und/oder als der F2-Anwendungsfallschritt, den die Aktion antreibt.

### B1.2.4 Dialoge mit mehreren Zuständen

Wo ein Dialog über seine Lebenszykluszustände hinweg tatsächlich unterschiedliche Felder und Aktionen hat ([DLG-08](#dlg-08--notizdetail) über `recorded` / `processed` / *editing* / `sent`; [DLG-09](#dlg-09--sprachnotiz-aufnehmen) über *idle* / *recording* / *review*), werden die Unterabschnitte *GUI Statik* und *GUI Dynamik* je Zustand aufgeteilt, jeweils mit einer Überschrift, die den Zustand benennt. Querschnittliche Lade- und Fehlerdarstellungen (z. B. [DLG-08](#dlg-08--notizdetail) *processing* und *error*) sind keine eigenen Zustände; sie richten sich nach [§B1.4.3](#b143-rückmeldung-bei-synchronen-operationen) und [§B1.4.4](#b144-synchrone-fehlerbehandlung) und werden aus den Einträgen je Zustand referenziert, statt erneut tabelliert zu werden.

> [!NOTE]
> **Notation der Zustandsnamen.** Zustandsnamen werden in zwei unterschiedlichen Stilen gesetzt, je nachdem, welche Art von Zustand sie bezeichnen:
>
> - **Backticks** — persistierte Aufzählungswerte aus [D2.5 NoteStatusDT](D2-datentypen.md#d25-notestatusdt) (`recorded`, `processed`, `sent`). Das sind die tatsächlich in `VoiceNote.status` gespeicherten und systemweit sichtbaren Werte; ein Zustandswechsel ist ein persistierter Übergang im Datenmodell.
> - *Kursiv* — flüchtige UI-Zustände des Dialogs selbst, weder persistiert noch Teil von [D1](D1-datenmodell.md)/[D2](D2-datentypen.md). Sie existieren nur innerhalb der aktuellen Darstellung des Bildschirms. *editing* in [DLG-08](#dlg-08--notizdetail) ist eine UI-Überlagerung, während die zugrunde liegende Notiz in `processed` bleibt; *idle*, *recording* und *review* in [DLG-09](#dlg-09--sprachnotiz-aufnehmen) sind clientseitige Zustände, bevor überhaupt etwas persistiert wurde.
>
> Die Unterscheidung ist wichtig, weil die Unterabschnitte je Zustand je nach Stil zwei verschiedene Dinge beschreiben: Backtick-Zustände gliedern den Dialog nach Datenstatus (derselbe Bildschirm stellt sich für unterschiedliche gespeicherte Werte unterschiedlich dar), kursive Zustände gliedern ihn nach Interaktionsphase (derselbe gespeicherte Wert wird unterschiedlich dargestellt, während der Anwender den Dialog durchläuft).

---

## B1.3 Dialogspezifikationen

Die in diesem Abschnitt eingebetteten Screenshots sind aus den statischen Mockups in `poc-ui/` erzeugt; sie dokumentieren die Absicht auf Dialogebene, kein verbindliches visuelles Design (siehe [§B1.5](#b15-außerhalb-des-umfangs-von-b1)).

### B1.3.1 Zugang

#### DLG-01 — Anmeldung (erster Faktor)

![DLG-01 — Anmeldung (erster Faktor)](screenshots/dlg-01-signin-key.png)

| Abschnitt | Inhalt |
|---------|---------|
| **Kennung** | DLG-01 |
| **Name** | Anmeldung (erster Faktor) |
| **Realisiert** | [UC-01](F2-anwendungsfaelle.md#uc-01--anmelden) Schritte 1–3. |
| **Zweck** | Den ersten Faktor des Anwenders (den API-Schlüssel) authentifizieren und ihn weiterleiten — bei der ersten Anmeldung zur integrierten Einrichtung des zweiten Faktors ([DLG-03](#dlg-03--einrichtung-des-zweiten-faktors)), bei jeder weiteren Anmeldung zur Prüfung des zweiten Faktors ([DLG-02](#dlg-02--prüfung-des-zweiten-faktors)). |
| **Einstiegspunkte** | Der Anwender öffnet Herold ohne aktive Session; Umleitung hierher von jedem authentifizierten Bildschirm durch das Muster *Umleitung ohne Authentifizierung* ([§B1.4.2](#b142-umleitung-ohne-authentifizierung)); Rückkehr hierher nach [UC-04](F2-anwendungsfaelle.md#uc-04--abmelden) *Abmelden*. |
| **Layoutbereiche** | Markenkopf; einspaltiger Formularbereich mit dem API-Schlüssel-Feld; primäre Aktion; sekundärer Wiederherstellungslink. |
| **Ergebnisse** | *Erste Anmeldung (kein bestätigter zweiter Faktor gebunden):* [DLG-03](#dlg-03--einrichtung-des-zweiten-faktors).<br>*Weitere Anmeldung (bestätigter zweiter Faktor gebunden):* [DLG-02](#dlg-02--prüfung-des-zweiten-faktors).<br>*Prüfung schlägt fehl:* verbleibt auf [DLG-01](#dlg-01--anmeldung-erster-faktor) mit einem generischen Fehler; erneuter Versuch innerhalb der Ratenbegrenzung.<br>*Recover Access:* [DLG-04](#dlg-04--wiederherstellung). |
| **Validierung** | Dialogebene: Das API-Schlüssel-Feld darf nicht leer sein. Die algorithmische Prüfung des Schlüssels gegen die gespeicherten Zugangsdaten steht in [N2.4](N2-querschnittskonzepte.md#n24-authentifizierung-und-session). |
| **Leer-/Lade-/Fehlerzustände** | *Leer:* leeres Feld bei der ersten Anzeige.<br>*Laden:* *Rückmeldung bei synchronen Operationen* ([§B1.4.3](#b143-rückmeldung-bei-synchronen-operationen)), während die Prüfung läuft.<br>*Fehler:* *Synchrone Fehlerbehandlung* ([§B1.4.4](#b144-synchrone-fehlerbehandlung)) und *Rückmeldung zur Formularvalidierung* ([§B1.4.6](#b146-rückmeldung-zur-formularvalidierung)); eine Sperre durch die Ratenbegrenzung wird gemäß [NFR-15a-02](N1-nichtfunktional.md) *Ratenbegrenzung und Sperre bei der Anmeldung* angezeigt. |
| **Qualitäten** | [NFR-15a-01](N1-nichtfunktional.md) *Zwei-Faktor-Authentifizierung im Browser*; [NFR-15a-02](N1-nichtfunktional.md) *Ratenbegrenzung und Sperre bei der Anmeldung*. |

##### GUI Statik

| Feld | Art | Abbildung | Vorbelegung |
|-------|------|---------|---------|
| Markenidentität (Logo, Produktname, Tagline) | display | — | Statisch. |
| Schrittanzeige (zwei Punkte, erster aktiv) | display | — | Gibt die Position am Ablaufbeginn wieder; vom Anwender nicht änderbar. |
| API Key | input (mandatory) | `Operator.apiKeyHash` (Prüfziel; behandelt gemäß [D2.6](D2-datentypen.md#d26-opaquesecret) *OpaqueSecret*, nie im Klartext gespeichert) | — |

##### GUI Dynamik

**Verify**

- **Auslöser:** Klick auf den Button *Verify* (oder `Enter`, während der Fokus im API-Schlüssel-Feld liegt).
- **Vorbedingungen:** Das Feld *API Key* ist nicht leer. Es gilt [NFR-15a-02](N1-nichtfunktional.md) *Ratenbegrenzung und Sperre bei der Anmeldung* — die Aktion wird abgewiesen, solange der Anwender gesperrt ist.
- **Wirkung:** Übermittelt den eingegebenen Wert zur Prüfung des ersten Faktors ([UC-01](F2-anwendungsfaelle.md#uc-01--anmelden) Schritt 3). Bei einer *ersten* Anmeldung (kein bestätigter zweiter Faktor gebunden) Weiterleitung zu [DLG-03](#dlg-03--einrichtung-des-zweiten-faktors); bei einer *weiteren* Anmeldung (bestätigter zweiter Faktor gebunden) Weiterleitung zu [DLG-02](#dlg-02--prüfung-des-zweiten-faktors). Schlägt die Prüfung fehl, bleibt der Dialog auf [DLG-01](#dlg-01--anmeldung-erster-faktor) und zeigt einen generischen Fehler gemäß *Synchrone Fehlerbehandlung* ([§B1.4.4](#b144-synchrone-fehlerbehandlung)).

**Recover Access**

- **Auslöser:** Klick auf den Link *Recover Access*.
- **Vorbedingungen:** Keine.
- **Wirkung:** Weiterleitung zu [DLG-04](#dlg-04--wiederherstellung), um [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) zu starten.

---

#### DLG-02 — Prüfung des zweiten Faktors

![DLG-02 — Prüfung des zweiten Faktors](screenshots/dlg-02-totp-verify.png)

| Abschnitt | Inhalt |
|---------|---------|
| **Kennung** | DLG-02 |
| **Name** | Prüfung des zweiten Faktors |
| **Realisiert** | [UC-01](F2-anwendungsfaelle.md#uc-01--anmelden) Schritt 5 (Zweig der weiteren Anmeldung). |
| **Zweck** | Das zeitbasierte Einmalpasswort als zweiten Faktor bei einer weiteren Anmeldung prüfen und den Aufbau der authentifizierten Session abschließen. |
| **Einstiegspunkte** | Nur von [DLG-01](#dlg-01--anmeldung-erster-faktor) aus erreichbar, nach erfolgreicher Prüfung des ersten Faktors, wenn an das Konto ein bestätigtes Geheimnis für den zweiten Faktor gebunden ist. |
| **Layoutbereiche** | Markenkopf; Hinweistext; einspaltiger Formularbereich mit dem Feld für den Einmalcode; primäre Aktion; sekundäre Links für Wiederherstellung und Zurück. |
| **Ergebnisse** | *Prüfung erfolgreich:* authentifizierte Session aufgebaut; Weiterleitung zu [DLG-06](#dlg-06--dashboard).<br>*Prüfung schlägt fehl:* verbleibt auf [DLG-02](#dlg-02--prüfung-des-zweiten-faktors) mit einem generischen Fehler; erneuter Versuch innerhalb der Ratenbegrenzung.<br>*Recover Access:* [DLG-04](#dlg-04--wiederherstellung). |
| **Validierung** | Dialogebene: Das Codefeld ist ein Pflichtfeld und akzeptiert genau sechs Ziffern. |
| **Leer-/Lade-/Fehlerzustände** | *Laden* und *Fehler* gemäß *Rückmeldung bei synchronen Operationen* ([§B1.4.3](#b143-rückmeldung-bei-synchronen-operationen)) und *Synchrone Fehlerbehandlung* ([§B1.4.4](#b144-synchrone-fehlerbehandlung)); Sperre durch die Ratenbegrenzung gemäß [NFR-15a-02](N1-nichtfunktional.md). |
| **Qualitäten** | [NFR-15a-01](N1-nichtfunktional.md) *Zwei-Faktor-Authentifizierung im Browser*; [NFR-15a-02](N1-nichtfunktional.md) *Ratenbegrenzung und Sperre bei der Anmeldung*. |

##### GUI Statik

| Feld | Art | Abbildung | Vorbelegung |
|-------|------|---------|---------|
| Markenidentität (Logo, Produktname, Tagline) | display | — | Statisch. |
| Schrittanzeige (zwei Punkte, zweiter aktiv) | display | — | Gibt die Position mitten im Ablauf wieder; vom Anwender nicht änderbar. |
| Hinweistext | display | — | „Enter the 6-digit code from your authenticator app.“ |
| TOTP Code | input (mandatory) | `Operator.totpSecret` (Prüfziel; der eingegebene Code wird gemäß [D2.6](D2-datentypen.md#d26-opaquesecret) gegen das gespeicherte gemeinsame Geheimnis geprüft) | — |

##### GUI Dynamik

**Login**

- **Auslöser:** Klick auf den Button *Login* (oder `Enter`, während der Fokus im TOTP-Code-Feld liegt).
- **Vorbedingungen:** Das Feld *TOTP Code* enthält genau sechs Ziffern. Es gilt [NFR-15a-02](N1-nichtfunktional.md) *Ratenbegrenzung und Sperre bei der Anmeldung*.
- **Wirkung:** Übermittelt den Code zur Prüfung des zweiten Faktors ([UC-01](F2-anwendungsfaelle.md#uc-01--anmelden) Schritt 5). Bei Erfolg wird die authentifizierte Session aufgebaut und zu [DLG-06](#dlg-06--dashboard) weitergeleitet. Schlägt die Prüfung fehl, bleibt der Dialog auf [DLG-02](#dlg-02--prüfung-des-zweiten-faktors) und zeigt einen generischen Fehler gemäß *Synchrone Fehlerbehandlung* ([§B1.4.4](#b144-synchrone-fehlerbehandlung)).

**Recover Access**

- **Auslöser:** Klick auf den Link *Recover Access*.
- **Vorbedingungen:** Keine.
- **Wirkung:** Weiterleitung zu [DLG-04](#dlg-04--wiederherstellung), um [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) zu starten. Die bereits laufende Prüfung des ersten Faktors wird verworfen; der Wiederherstellungsablauf hängt nicht von ihr ab.

**Back**

- **Auslöser:** Klick auf den Link *Back*.
- **Vorbedingungen:** Keine.
- **Wirkung:** Weiterleitung zu [DLG-01](#dlg-01--anmeldung-erster-faktor). Die laufende Anmeldung wird verworfen; beim nächsten Versuch muss der API-Schlüssel erneut eingegeben werden.

---

#### DLG-03 — Einrichtung des zweiten Faktors

![DLG-03 — Einrichtung des zweiten Faktors](screenshots/dlg-03-totp-setup.png)

| Abschnitt | Inhalt |
|---------|---------|
| **Kennung** | DLG-03 |
| **Name** | Einrichtung des zweiten Faktors |
| **Realisiert** | [UC-02](F2-anwendungsfaelle.md#uc-02--zweiten-faktor-einrichten). |
| **Zweck** | Ein neues Geheimnis für den zweiten Faktor an das Konto binden und es vom Anwender über seine Authenticator-App bestätigen lassen, damit weitere Anmeldungen ([DLG-02](#dlg-02--prüfung-des-zweiten-faktors)) es prüfen können. |
| **Einstiegspunkte** | Integriert aus [DLG-01](#dlg-01--anmeldung-erster-faktor), wenn kein bestätigtes Geheimnis für den zweiten Faktor gebunden ist (erste Anmeldung); erneut erreicht, nachdem eine Wiederherstellung nach [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) das bisherige Geheimnis gelöst hat und der Anwender sich wieder anmeldet. |
| **Layoutbereiche** | Markenkopf; Hinweistext; Bereitstellungsbereich, der das neue Geheimnis in einer Form darstellt, die eine Authenticator-App erfassen kann (und als Rohwert zur Ausweichnutzung); einspaltiger Formularbereich mit dem Feld für den Bestätigungscode; primäre Aktion; Zurück-Link. |
| **Ergebnisse** | *Bestätigung erfolgreich:* authentifizierte Session aufgebaut; Weiterleitung zu [DLG-06](#dlg-06--dashboard).<br>*Bestätigung schlägt fehl:* verbleibt auf [DLG-03](#dlg-03--einrichtung-des-zweiten-faktors); das Geheimnis bleibt vorläufig; erneuter Versuch. |
| **Validierung** | Dialogebene: Das Codefeld ist ein Pflichtfeld und akzeptiert genau sechs Ziffern. |
| **Leer-/Lade-/Fehlerzustände** | *Einmalige Anzeige von Geheimnissen* ([§B1.4.8](#b148-einmalige-anzeige-von-geheimnissen)) — das Geheimnis im Rohformat wird nur auf diesem Bildschirm angezeigt und ist später nicht abrufbar; bricht der Anwender die Einrichtung vor der Bestätigung ab, wird [UC-02](F2-anwendungsfaelle.md#uc-02--zweiten-faktor-einrichten) wiederholt und ein neues Geheimnis erzeugt. *Laden* und *Fehler* gemäß [§B1.4.3](#b143-rückmeldung-bei-synchronen-operationen) und [§B1.4.4](#b144-synchrone-fehlerbehandlung). |
| **Qualitäten** | [NFR-15a-01](N1-nichtfunktional.md) *Zwei-Faktor-Authentifizierung im Browser*. Es wird keine Liste von Backup-Codes angeboten; der Wiederherstellungsweg bei verlorenem Authenticator ist [DLG-04](#dlg-04--wiederherstellung) ([UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen)). |

##### GUI Statik

| Feld | Art | Abbildung | Vorbelegung |
|-------|------|---------|---------|
| Markenidentität (Logo, Produktname, Tagline) | display | — | Statisch. |
| Schrittanzeige (zwei Punkte, zweiter aktiv) | display | — | Gibt die Position mitten im Ablauf wieder; vom Anwender nicht änderbar. |
| Hinweistext | display | — | „Scan this QR code with your authenticator app, then enter the code below.“ |
| Bereitstellungsmaterial (QR-Code-Darstellung des neu gebundenen TOTP-Geheimnisses) | display | `Operator.totpSecret` (der unbestätigte Wert wird hier genau einmal dargestellt; behandelt gemäß *Einmalige Anzeige von Geheimnissen* [§B1.4.8](#b148-einmalige-anzeige-von-geheimnissen) — der zugrunde liegende Wert ist ein [`OpaqueSecret`](D2-datentypen.md#d26-opaquesecret) und wird vom System nie erneut angezeigt) | Wird beim Öffnen des Dialogs erzeugt. |
| Verification Code | input (mandatory) | `Operator.totpSecret` (Prüfziel; die Eingabe eines gültigen, aus dem angezeigten Geheimnis berechneten Codes markiert das Geheimnis als bestätigt und setzt `Operator.totpConfirmedAt`) | — |

##### GUI Dynamik

**Verify & Login**

- **Auslöser:** Klick auf den Button *Verify & Login* (oder `Enter`, während der Fokus im Feld für den Bestätigungscode liegt).
- **Vorbedingungen:** Das Feld *Verification Code* enthält genau sechs Ziffern.
- **Wirkung:** Übermittelt den Code zur Bestätigung ([UC-02](F2-anwendungsfaelle.md#uc-02--zweiten-faktor-einrichten) Schritt 5). Bei Erfolg wird das Geheimnis als bestätigt persistiert (`Operator.totpConfirmedAt` gesetzt), die authentifizierte Session aufgebaut und zu [DLG-06](#dlg-06--dashboard) weitergeleitet. Schlägt die Bestätigung fehl, bleibt der Dialog auf [DLG-03](#dlg-03--einrichtung-des-zweiten-faktors) — das Geheimnis bleibt vorläufig, und der Anwender kann es erneut versuchen; eine ausdrückliche Neuausstellung erfolgt, indem er die Einrichtung verlässt und erneut aufruft.

**Back**

- **Auslöser:** Klick auf den Link *Back*.
- **Vorbedingungen:** Keine.
- **Wirkung:** Weiterleitung zu [DLG-01](#dlg-01--anmeldung-erster-faktor), ohne das vorläufige Geheimnis zu bestätigen. Der unbestätigte Wert wird beim nächsten Einrichtungsversuch ersetzt; ein zweiter Faktor ist erst gebunden, wenn eine Bestätigung gelingt.

---

#### DLG-04 — Wiederherstellung

![DLG-04 — Wiederherstellung](screenshots/dlg-04-recovery-form.png)

| Abschnitt | Inhalt |
|---------|---------|
| **Kennung** | DLG-04 |
| **Name** | Wiederherstellung |
| **Realisiert** | [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) Schritte 1–4. |
| **Zweck** | Dem Anwender ermöglichen, wieder Zugang zu einem gesperrten Konto zu erlangen, indem er ein einmaliges Wiederherstellungs-Token einlöst, das er Out-of-Band auf dem Host abgelegt hat. |
| **Einstiegspunkte** | Erreichbar von [DLG-01](#dlg-01--anmeldung-erster-faktor) oder [DLG-02](#dlg-02--prüfung-des-zweiten-faktors) über den Link *Recover Access*. |
| **Layoutbereiche** | Markenkopf; Hinweistext zur Out-of-Band-Vorbedingung (der Anwender muss ein Wiederherstellungs-Token auf dem Host abgelegt haben); einspaltiger Formularbereich mit dem Feld für das Wiederherstellungsgeheimnis; primäre Aktion; Zurück-Link zu [DLG-01](#dlg-01--anmeldung-erster-faktor). |
| **Ergebnisse** | *Einlösung erfolgreich:* Es wird keine Session aufgebaut; der gebundene zweite Faktor wird gelöst, ein neuer API-Schlüssel erzeugt, und der Bildschirm wechselt zu [DLG-05](#dlg-05--wiederherstellungsergebnis), um ihn anzuzeigen.<br>*Einlösung schlägt fehl (kein Token vorhanden, Token abgelaufen oder eingegebene Zeichenkette stimmt nicht überein):* verbleibt auf [DLG-04](#dlg-04--wiederherstellung) mit einer einzigen generischen Ablehnung, die nicht verrät, welche Bedingung zutraf; ratenbegrenzt und protokolliert. |
| **Validierung** | Dialogebene: Das Geheimnisfeld darf nicht leer sein. Existenz, Alter und Inhalt des Tokens prüft Herold; das Ergebnis erscheint hier als eine einzige, nicht differenzierte Ablehnung gemäß den Ausnahmeszenarien von [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen). |
| **Leer-/Lade-/Fehlerzustände** | *Laden* gemäß *Rückmeldung bei synchronen Operationen* ([§B1.4.3](#b143-rückmeldung-bei-synchronen-operationen)); *Fehler* gemäß *Synchrone Fehlerbehandlung*, jedoch mit dem von [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) vorgegebenen generischen Ablehnungswortlaut. |
| **Qualitäten** | [NFR-15a-02](N1-nichtfunktional.md) *Ratenbegrenzung und Sperre bei der Anmeldung* (Wiederherstellungszweig); [NFR-15a-04](N1-nichtfunktional.md) *Ablauf des Wiederherstellungs-Tokens*. |

##### GUI Statik

| Feld | Art | Abbildung | Vorbelegung |
|-------|------|---------|---------|
| Markenidentität (Logo, Produktname, Tagline *Account Recovery*) | display | — | Statisch. |
| Hinweistext | display | — | „Place your recovery token file on the host, then enter the secret string you wrote into it.“ |
| Recovery Token | input (mandatory) | `RecoveryToken.token` (Prüfziel; die eingegebene Zeichenkette wird gemäß [D2.6](D2-datentypen.md#d26-opaquesecret) gegen das vom Anwender abgelegte Token geprüft, dessen Alter durch [NFR-15a-04](N1-nichtfunktional.md) *Ablauf des Wiederherstellungs-Tokens* begrenzt ist) | — |

##### GUI Dynamik

**Recover Account**

- **Auslöser:** Klick auf den Button *Recover Account* (oder `Enter`, während der Fokus im Feld für das Wiederherstellungs-Token liegt).
- **Vorbedingungen:** Das Feld *Recovery Token* ist nicht leer. Es gilt [NFR-15a-02](N1-nichtfunktional.md) *Ratenbegrenzung und Sperre bei der Anmeldung* (Wiederherstellungszweig).
- **Wirkung:** Übermittelt die eingegebene Zeichenkette zur Einlösung ([UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) Schritt 4). Bei Erfolg löscht das System das Artefakt auf dem Host, leert `Operator.totpSecret` und `Operator.totpConfirmedAt`, erzeugt einen neuen API-Schlüssel (der `Operator.apiKeyHash` ersetzt) und leitet zu [DLG-05](#dlg-05--wiederherstellungsergebnis) weiter, um den neuen Schlüssel anzuzeigen. Bei einem Fehlschlag (kein Token vorhanden, Token abgelaufen oder Zeichenkette stimmt nicht überein) bleibt der Dialog auf [DLG-04](#dlg-04--wiederherstellung) mit einer einzigen generischen Ablehnung gemäß [NFR-15a-04](N1-nichtfunktional.md) *Ablauf des Wiederherstellungs-Tokens* — die drei Fehlerarten werden bewusst nicht unterschieden.

**Back to Login**

- **Auslöser:** Klick auf den Link *Back to Login*.
- **Vorbedingungen:** Keine.
- **Wirkung:** Weiterleitung zu [DLG-01](#dlg-01--anmeldung-erster-faktor) ohne Einlösung. Ein auf dem Host abgelegtes Token bleibt erhalten, bis es gemäß [NFR-15a-04](N1-nichtfunktional.md) abläuft.

---

#### DLG-05 — Wiederherstellungsergebnis

![DLG-05 — Wiederherstellungsergebnis](screenshots/dlg-05-recovery-result.png)

| Abschnitt | Inhalt |
|---------|---------|
| **Kennung** | DLG-05 |
| **Name** | Wiederherstellungsergebnis |
| **Realisiert** | [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) Schritt 6 (einmalige Anzeige des neuen API-Schlüssels). |
| **Zweck** | Den neu erzeugten API-Schlüssel dem Anwender genau einmal anzeigen, damit er ihn notieren kann, bevor er den Bildschirm verlässt. |
| **Einstiegspunkte** | Wird nach einer erfolgreichen Einlösung auf [DLG-04](#dlg-04--wiederherstellung) automatisch erreicht. Durch direkte Navigation ist der Bildschirm nicht erreichbar. |
| **Layoutbereiche** | Markenkopf (visuell vom primären Wiederherstellungs-Cluster abgesetzt — das Muster *Einmalige Anzeige von Geheimnissen* in [§B1.4.8](#b148-einmalige-anzeige-von-geheimnissen) kennzeichnet den Bildschirm als einmalig); Erfolgsanzeige; Bereich für den neuen API-Schlüssel mit Kopiermöglichkeit; Warnbereich, der wiederholt, dass der Schlüssel nicht erneut abrufbar ist und der zweite Faktor bei der nächsten Anmeldung neu eingerichtet werden muss; primäre Aktion zum Verlassen des Clusters. |
| **Ergebnisse** | *Weiter:* [DLG-01](#dlg-01--anmeldung-erster-faktor).<br>*Der Anwender schließt den Bildschirm, bevor er den Schlüssel notiert hat:* Der Schlüssel ist nicht mehr abrufbar; der Anwender muss [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) mit einem neu abgelegten Wiederherstellungs-Token erneut durchlaufen. |
| **Validierung** | Entfällt (keine Eingabe des Anwenders). |
| **Leer-/Lade-/Fehlerzustände** | Entfällt; dieser Bildschirm hat nur eine Erfolgsdarstellung. |
| **Qualitäten** | *Einmalige Anzeige von Geheimnissen* ([§B1.4.8](#b148-einmalige-anzeige-von-geheimnissen)). Der Bildschirm ist nur mit bereits aufgebauter Session erreichbar; er liegt im nicht authentifizierten Cluster der Navigationskarte aus B1.1 nur deshalb, weil noch kein zweiter Faktor gebunden ist. |

##### GUI Statik

| Feld | Art | Abbildung | Vorbelegung |
|-------|------|---------|---------|
| Markenidentität (Logo, Produktname, Tagline *Account Recovered*) | display | — | Statisch. |
| Erfolgsanzeige | display | — | „Your account has been successfully recovered.“ |
| New API Key | display | `Operator.apiKeyHash` (der neu erzeugte Schlüssel wird hier genau einmal *im Rohformat* dargestellt; nur sein Hash wird persistiert, der Klartextwert wird gemäß *Einmalige Anzeige von Geheimnissen* [§B1.4.8](#b148-einmalige-anzeige-von-geheimnissen) behandelt und ist später nicht abrufbar) | Erzeugt durch die Einlösung in [DLG-04](#dlg-04--wiederherstellung). |
| Warnhinweis | display | — | „Save this API key now. It will not be shown again. You will also need to set up TOTP again on your next login.“ |

##### GUI Dynamik

**Copy**

- **Auslöser:** Klick auf den Button *Copy*.
- **Vorbedingungen:** Keine.
- **Wirkung:** Kopiert den angezeigten neuen API-Schlüssel in die Zwischenablage des Anwenders. Der Dialog wechselt nicht.

**Go to Login**

- **Auslöser:** Klick auf den Button *Go to Login*.
- **Vorbedingungen:** Keine.
- **Wirkung:** Verlässt den Wiederherstellungs-Cluster und leitet zu [DLG-01](#dlg-01--anmeldung-erster-faktor) weiter. Die nächste Anmeldung führt über [DLG-03](#dlg-03--einrichtung-des-zweiten-faktors) zur Einrichtung eines neuen zweiten Faktors, da `Operator.totpConfirmedAt` durch die Einlösung geleert wurde.

---

### B1.3.2 Notizfluss

#### DLG-09 — Sprachnotiz aufnehmen

Der Bildschirm hat drei Zustände, die den Lebenszyklus der Aufnahme widerspiegeln. Der Anwender durchläuft sie der Reihe nach, kann aber jederzeit verwerfen und zu *idle* zurückkehren.

*Idle — bereit zur Aufnahme:*

![DLG-09 (idle)](screenshots/dlg-09-capture-idle.png)

*Recording — laufende Aufnahme:*

![DLG-09 (recording)](screenshots/dlg-09-capture-recording.png)

*Review — Wiedergabe nach der Aufnahme:*

![DLG-09 (review)](screenshots/dlg-09-capture-review.png)

| Abschnitt | Inhalt |
|---------|---------|
| **Kennung** | DLG-09 |
| **Name** | Sprachnotiz aufnehmen |
| **Realisiert** | [UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen). |
| **Zweck** | Dem Anwender ermöglichen, einen Nachrichtentyp zu wählen, eine Audionotiz im Browser aufzunehmen, die vom Typ deklarierten Zusatzfelder auszufüllen und das Ergebnis zur späteren Verarbeitung einzureichen. |
| **Einstiegspunkte** | Eintrag *Record* im Navigationsrahmen; Aktion *New Recording* auf [DLG-06](#dlg-06--dashboard). |
| **Layoutbereiche** | Navigationsrahmen; Seitenkopf; Auswahl des Nachrichtentyps mit den konfigurierten Nachrichtentypen ([E2](E2-glossar.md) *Nachrichtentyp*); typgesteuerter Bereich für Zusatzfelder (nur eingeblendet, wenn der aktive Typ gemäß [D2.4](D2-datentypen.md#d24-messagetypedt)/[D2.7](D2-datentypen.md#d27-typespecificdata) Zusatzfelder deklariert); Aufnahmebereich mit Pegelanzeige, Anzeige der verstrichenen Zeit, einem primären Bedienelement für Aufnahme bzw. Stopp und einem sekundären Pause-Bedienelement; Prüfbereich (erst nach der Aufnahme sichtbar) mit Wiedergabe, Speichern und Verwerfen. |
| **Ergebnisse** | *Speichern erfolgreich:* [DLG-08](#dlg-08--notizdetail), mit der Notiz im Zustand `recorded`.<br>*Re-record:* verwirft die Aufnahme im Browser und kehrt zu *idle* zurück; nichts wird persistiert (Abbruch-Alternative von [UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen)). |
| **Validierung** | Dialogebene: Ein Nachrichtentyp muss ausgewählt sein; vom Typ deklarierte Zusatzfelder werden gemäß ihrem Schema validiert; das aufgenommene Audio muss [NFR-15a-03](N1-nichtfunktional.md) *Validierung des Audio-Uploads* erfüllen. Die algorithmische Validierung steht in [N2](N2-querschnittskonzepte.md) *Validierung*. |
| **Leer-/Lade-/Fehlerzustände** | *Idle* (anfangs): noch keine Aufnahme; das Aufnahme-Bedienelement ist hervorgehoben.<br>*Recording:* Live-Anzeigen; das Aufnahme-Bedienelement wird durch Stopp und Pause ersetzt.<br>*Review:* Wiedergabe sowie Speichern/Verwerfen.<br>*Fehler:* gemäß *Synchrone Fehlerbehandlung* ([§B1.4.4](#b144-synchrone-fehlerbehandlung)) — umfasst verweigerte Mikrofonberechtigung, Audio, das die Upload-Randbedingungen verletzt, und fehlgeschlagene Übermittlungen. |
| **Qualitäten** | [NFR-13a-01](N1-nichtfunktional.md) *Nutzung auf Mobilgeräten und Desktop* (der Aufnahmebereich ist auf kleinen Bildschirmen das dominante Bedienziel — siehe *Mobile Nutzung* in [§B1.4.9](#b149-mobile-nutzung)); [NFR-15a-03](N1-nichtfunktional.md) *Validierung des Audio-Uploads*. |

Der Dialog hat mehrere Zustände: *idle*, *recording*, *review*. Die Auswahl des Nachrichtentyps und der typgesteuerte Bereich für Zusatzfelder bestehen in allen drei Zuständen; der Inhalt des Aufnahmebereichs unterscheidet sich. *GUI Statik* und *GUI Dynamik* sind unten je Zustand aufgeteilt; Felder und Aktionen, die in allen drei Zuständen identisch sind, werden einmal im Block *idle* aufgeführt und in den anderen referenziert.

##### GUI Statik — Zustand *idle*

| Feld | Art | Abbildung | Vorbelegung |
|-------|------|---------|---------|
| Seitentitel | display | — | „New Recording“. |
| Seitenuntertitel | display | — | „Select a type, record your voice note, then save.“ |
| Message Type | input (mandatory) | `VoiceNote.type` (gemäß [D2.4](D2-datentypen.md#d24-messagetypedt)) | Der erste konfigurierte Typ (derzeit `general`). |
| Typspezifisches Zusatzfeld — *YouTube URL* (nur sichtbar, wenn *Message Type* `youtube` ist) | input (mandatory) | `VoiceNote.metadata.youtubeUrl` (Slot gemäß [D2.7](D2-datentypen.md#d27-typespecificdata)) | — |
| Typspezifisches Zusatzfeld — *Entry Date* (nur sichtbar, wenn *Message Type* `diary` ist) | input (optional) | `VoiceNote.metadata.entryDate` (Slot gemäß [D2.7](D2-datentypen.md#d27-typespecificdata)) | — |
| Typspezifisches Zusatzfeld — *Vault* (nur sichtbar, wenn *Message Type* `obsidian` ist) | input (optional) | `VoiceNote.metadata.vault` (Slot gemäß [D2.7](D2-datentypen.md#d27-typespecificdata)) | — |
| Typspezifisches Zusatzfeld — *Deadline* (nur sichtbar, wenn *Message Type* `todo` ist) | input (optional) | `VoiceNote.metadata.deadline` (Slot gemäß [D2.7](D2-datentypen.md#d27-typespecificdata)) | — |
| Wellenformanzeige | display | — | Statisch (ruhende Balken). |
| Anzeige der verstrichenen Zeit | display | — | „00:00“. |

##### GUI Dynamik — Zustand *idle*

**Nachrichtentyp auswählen**

- **Auslöser:** Klick auf einen Chip in der Gruppe *Message Type*.
- **Vorbedingungen:** Keine.
- **Wirkung:** Setzt den gebundenen `VoiceNote.type` für die laufende Aufnahme und blendet den typgesteuerten Bereich für Zusatzfelder gemäß [D2.7](D2-datentypen.md#d27-typespecificdata) ein oder aus. Der Aufnahmebereich bleibt unberührt.

**Typspezifisches Zusatzfeld bearbeiten**

- **Auslöser:** Eingabe in das sichtbare Zusatzfeld.
- **Vorbedingungen:** Der zugehörige *Message Type* ist ausgewählt.
- **Wirkung:** Setzt den Slot-Wert der laufenden Aufnahme; die Validierung gemäß [§B1.4.6](#b146-rückmeldung-zur-formularvalidierung) läuft beim Absenden.

**Aufnahme starten**

- **Auslöser:** Klick auf das Aufnahme-Bedienelement.
- **Vorbedingungen:** Ein *Message Type* ist ausgewählt (der Dialog erzwingt beim Aufruf eine Vorauswahl, die Bedingung ist also implizit erfüllt). Der Browser hat die Mikrofonberechtigung erhalten; wird sie verweigert, zeigt *Synchrone Fehlerbehandlung* ([§B1.4.4](#b144-synchrone-fehlerbehandlung)) den Berechtigungsfehler an, und der Dialog bleibt im Zustand *idle*.
- **Wirkung:** Versetzt den Dialog in den Zustand *recording*; die Aufnahme beginnt ([UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen) Schritt 4).

##### GUI Statik — Zustand *recording*

Die obigen Felder (Seitentitel, Seitenuntertitel, *Message Type*, typspezifische Zusatzfelder) bleiben vorhanden und unverändert. Zusätzlich:

| Feld | Art | Abbildung | Vorbelegung |
|-------|------|---------|---------|
| Live-Wellenform/Pegelanzeige | display | — | Aktueller Audiopegel. |
| Anzeige der verstrichenen Zeit | display | — | Laufender MM:SS-Zähler seit *Aufnahme starten*. |

##### GUI Dynamik — Zustand *recording*

**Pause / Resume**

- **Auslöser:** Klick auf das Pause-Bedienelement (wechselt zwischen *Pause* und *Resume*).
- **Vorbedingungen:** Der Dialog ist im Zustand *recording*.
- **Wirkung:** Unterbricht die Aufnahme oder setzt sie fort, ohne sie abzuschließen. Die Zeitanzeige läuft an der Stelle weiter, an der sie stand.

**Stop**

- **Auslöser:** Klick auf das Stopp-Bedienelement.
- **Vorbedingungen:** Der Dialog ist im Zustand *recording*.
- **Wirkung:** Beendet die Aufnahme und versetzt den Dialog in den Zustand *review*. Noch ist nichts persistiert — das aufgenommene Audio existiert nur im Browser.

Die Aktionen der Auswahl *Message Type* und der typspezifischen Zusatzfelder bleiben unverändert verfügbar und werden hier nicht erneut aufgeführt.

##### GUI Statik — Zustand *review*

Die obigen Felder (Seitentitel, Seitenuntertitel, *Message Type*, typspezifische Zusatzfelder) bleiben vorhanden und unverändert. Der Aufnahmebereich enthält nun:

| Feld | Art | Abbildung | Vorbelegung |
|-------|------|---------|---------|
| Fortschrittsbalken der Wiedergabe | display | — | Gibt die Wiedergabeposition im aufgenommenen Audio wieder. |
| Anzeige verstrichene/Gesamtzeit | display | — | Laufend MM:SS / MM:SS. |

##### GUI Dynamik — Zustand *review*

**Wiedergabe abspielen/pausieren**

- **Auslöser:** Klick auf das Bedienelement für Wiedergabe/Pause.
- **Vorbedingungen:** Eine Aufnahme liegt vor (Zustand *review*).
- **Wirkung:** Startet oder pausiert die lokale Wiedergabe des aufgenommenen Audios; der Dialog bleibt in *review*. Nichts wird persistiert.

**Re-record (lokale Aufnahme verwerfen)**

- **Auslöser:** Klick auf das Bedienelement zum Verwerfen.
- **Vorbedingungen:** Eine Aufnahme liegt vor (Zustand *review*).
- **Wirkung:** Verwirft die Aufnahme im Browser und versetzt den Dialog zurück in den Zustand *idle* (Abbruch-Alternative von [UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen)). Die Auswahl *Message Type* und alle Werte der Zusatzfelder bleiben erhalten.

**Save Voice Note**

- **Auslöser:** Klick auf den Button *Save Voice Note*.
- **Vorbedingungen:** Eine Aufnahme liegt vor (Zustand *review*); das aufgenommene Audio erfüllt [NFR-15a-03](N1-nichtfunktional.md) *Validierung des Audio-Uploads*; typspezifische Zusatzfelder erfüllen ihr deklariertes Schema gemäß [D2.7](D2-datentypen.md#d27-typespecificdata).
- **Wirkung:** Übermittelt Aufnahme und Metadaten ([UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen) Schritt 6). Bei Erfolg wird eine neue Sprachnotiz angelegt mit `VoiceNote.status` = `recorded`, gesetztem `VoiceNote.type`, befülltem `VoiceNote.audioPath` und `VoiceNote.metadata`, befüllt gemäß dem Slot-Bestand des gebundenen Typs; Weiterleitung zu [DLG-08](#dlg-08--notizdetail) für die neue Notiz. Bei einem Fehlschlag bleibt der Dialog in *review* und zeigt den Fehler direkt am Bedienelement gemäß *Synchrone Fehlerbehandlung* ([§B1.4.4](#b144-synchrone-fehlerbehandlung)); Validierungsverstöße erscheinen direkt am Feld gemäß *Rückmeldung zur Formularvalidierung* ([§B1.4.6](#b146-rückmeldung-zur-formularvalidierung)).

---

### B1.3.3 Verwaltung

#### DLG-06 — Dashboard

![DLG-06 — Dashboard](screenshots/dlg-06-dashboard.png)

| Abschnitt | Inhalt |
|---------|---------|
| **Kennung** | DLG-06 |
| **Name** | Dashboard |
| **Realisiert** | [UC-13](F2-anwendungsfaelle.md#uc-13--dashboard-ansehen) *Dashboard ansehen*. |
| **Zweck** | Dem Anwender einen Überblick über seine Sprachnotizen nach Status geben, die neuesten Notizen zeigen und die häufigste Folgeaktion anbieten — das Aufnehmen einer neuen Notiz. |
| **Einstiegspunkte** | Standardziel nach erfolgreicher Anmeldung ([UC-01](F2-anwendungsfaelle.md#uc-01--anmelden)); Eintrag *Dashboard* im dauerhaften Navigationsrahmen ([§B1.4.1](#b141-anwendungsrahmen)). |
| **Layoutbereiche** | Dauerhafter Navigationsrahmen; Seitenkopf; Statuskacheln (eine je Verarbeitungszustand, mit Anzahl); primärer Einstieg in die Aufnahme; Bereich mit den neuesten Notizen, der die letzten Notizen mit Titel, Zusammenfassung, Status, Nachrichtentyp-Kennzeichen, Issue-Referenz (falls versendet) und Zeitstempel auflistet. |
| **Ergebnisse** | Nur Navigation; das Dashboard selbst ändert keinen Zustand. |
| **Validierung** | Entfällt. |
| **Leer-/Lade-/Fehlerzustände** | *Leer:* Gibt es noch keine Notizen, verwendet der Bereich mit den neuesten Notizen das Muster *Leerzustände* ([§B1.4.7](#b147-leerzustände)); die Aktion *New Recording* bleibt sichtbar.<br>*Laden/Fehler* der zugrunde liegenden Daten folgen den querschnittlichen Mustern in [§B1.4](#b14-querschnittliche-dialogmuster). |
| **Qualitäten** | *Anwendungsrahmen* ([§B1.4.1](#b141-anwendungsrahmen)). |

##### GUI Statik

| Feld | Art | Abbildung | Vorbelegung |
|-------|------|---------|---------|
| Seitentitel | display | — | „Dashboard“. |
| Seitenuntertitel | display | — | „Overview of your voice notes and processing status.“ |
| Anzahl *Total Notes* | display | Aggregation: Anzahl der Sprachnotizen | Aktuelle Anzahl. |
| Anzahl *Recorded* | display | Aggregation: Anzahl der Sprachnotizen mit `VoiceNote.status` = `recorded` (gemäß [D2.5](D2-datentypen.md#d25-notestatusdt)) | Aktuelle Anzahl. |
| Anzahl *Processed* | display | Aggregation: Anzahl der Sprachnotizen mit `VoiceNote.status` = `processed` | Aktuelle Anzahl. |
| Anzahl *Sent* | display | Aggregation: Anzahl der Sprachnotizen mit `VoiceNote.status` = `sent` | Aktuelle Anzahl. |
| Anzahl *Errors* | display | Aggregation: Anzahl der Sprachnotizen mit nicht leerem `VoiceNote.errorMessage` (orthogonal zum Status — siehe [D2.5](D2-datentypen.md#d25-notestatusdt) *Fehlerbehandlung*) | Aktuelle Anzahl. |
| Abschnittsüberschrift der neuesten Notizen | display | — | „Recent Notes“. |
| Zeile der neuesten Notizen — Typkennzeichen | display | `VoiceNote.type` (gemäß [D2.4](D2-datentypen.md#d24-messagetypedt)) | — |
| Zeile der neuesten Notizen — Titel | display | `VoiceNote.processedTitle`, falls gesetzt, sonst ein Platzhalter für die unverarbeitete Notiz | — |
| Zeile der neuesten Notizen — Auszug | display | Auszug aus `VoiceNote.processedBody` (bzw. aus dem Transkript, solange noch nicht verarbeitet) | — |
| Zeile der neuesten Notizen — Status-Badge | display | `VoiceNote.status`, mit der visuellen *error*-Variante, wenn `VoiceNote.errorMessage` nicht leer ist | — |
| Zeile der neuesten Notizen — Issue-Referenz | display | `VoiceNote.githubIssueNumber` (dargestellt als `#<n>`); nur angezeigt, wenn vorhanden | — |
| Zeile der neuesten Notizen — Zeitstempel | display | `VoiceNote.createdAt` | — |

##### GUI Dynamik

**New Recording**

- **Auslöser:** Klick auf den Button *New Recording*.
- **Vorbedingungen:** Keine.
- **Wirkung:** Weiterleitung zu [DLG-09](#dlg-09--sprachnotiz-aufnehmen), um [UC-05](F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen) zu starten.

**Neueste Notiz öffnen**

- **Auslöser:** Klick auf eine Zeile der Liste *Recent Notes*.
- **Vorbedingungen:** Keine.
- **Wirkung:** Weiterleitung zu [DLG-08](#dlg-08--notizdetail) für die ausgewählte `VoiceNote` ([UC-10](F2-anwendungsfaelle.md#uc-10--sprachnotiz-ansehen)).

**Über den Anwendungsrahmen navigieren**

- **Auslöser:** Klick auf ein Ziel im dauerhaften Navigationsrahmen ([§B1.4.1](#b141-anwendungsrahmen)).
- **Vorbedingungen:** Keine.
- **Wirkung:** Weiterleitung zu [DLG-06](#dlg-06--dashboard) / [DLG-09](#dlg-09--sprachnotiz-aufnehmen) / [DLG-07](#dlg-07--notizliste) / [DLG-10](#dlg-10--einstellungen) je nach gewähltem Ziel oder zu [UC-04](F2-anwendungsfaelle.md#uc-04--abmelden) bei *Sign out*. Einmal in [§B1.4.1](#b141-anwendungsrahmen) dokumentiert und nicht in der *GUI Dynamik* jedes authentifizierten Dialogs wiederholt.

---

#### DLG-07 — Notizliste

![DLG-07 — Notizliste](screenshots/dlg-07-notes-list.png)

| Abschnitt | Inhalt |
|---------|---------|
| **Kennung** | DLG-07 |
| **Name** | Notizliste |
| **Realisiert** | [UC-09](F2-anwendungsfaelle.md#uc-09--sprachnotizen-durchsehen). |
| **Zweck** | Dem Anwender ermöglichen, den gesamten Bestand an Sprachnotizen nach Aktualität sortiert durchzusehen, die Ansicht nach Nachrichtentyp oder Status einzugrenzen und eine Notiz zur Ansicht auszuwählen. |
| **Einstiegspunkte** | Eintrag *Notes* im Navigationsrahmen; Rücksprung *Back to Notes* aus [DLG-08](#dlg-08--notizdetail). |
| **Layoutbereiche** | Navigationsrahmen; Seitenkopf; Filterbereich mit zwei Eingrenzungselementen (Nachrichtentyp und Verarbeitungsstatus); Listenbereich mit einer Zeile je Notiz, die Nachrichtentyp-Kennzeichen, Titel, Zusammenfassung, Status-Badge, Issue-Referenz (falls versendet), Zeitstempel und ein Element zum Öffnen der Detailansicht zeigt. |
| **Ergebnisse** | Die Auswahl einer Notiz wechselt zu [DLG-08](#dlg-08--notizdetail); eine Filteränderung stellt die Liste neu dar, ohne [DLG-07](#dlg-07--notizliste) zu verlassen. |
| **Validierung** | Entfällt (Filter sind vorgegebene Auswahlen). |
| **Leer-/Lade-/Fehlerzustände** | *Leer (noch keine Notizen):* Muster *Leerzustände* ([§B1.4.7](#b147-leerzustände)); der Anwender wird eingeladen, eine Notiz aufzunehmen.<br>*Leer nach Filterung:* Erläuterung, dass die aktuelle Filterkombination keine Treffer hat.<br>*Laden/Fehler* gemäß [§B1.4](#b14-querschnittliche-dialogmuster). |
| **Qualitäten** | *Anwendungsrahmen* ([§B1.4.1](#b141-anwendungsrahmen)) und *Leerzustände* ([§B1.4.7](#b147-leerzustände)). |

##### GUI Statik

| Feld | Art | Abbildung | Vorbelegung |
|-------|------|---------|---------|
| Seitentitel | display | — | „Notes“. |
| Seitenuntertitel | display | — | „All your voice notes in one place.“ |
| Typfilter | input (optional) | Die Auswahl grenzt die Liste nach `VoiceNote.type` ein (gemäß [D2.4](D2-datentypen.md#d24-messagetypedt)) | *All* — keine Eingrenzung nach Typ. |
| Statusfilter | input (optional) | Die Auswahl grenzt die Liste nach `VoiceNote.status` ein (gemäß [D2.5](D2-datentypen.md#d25-notestatusdt)); der Filterwert *Error* wählt Notizen mit nicht leerem `VoiceNote.errorMessage` (orthogonales Kennzeichen, siehe [D2.5](D2-datentypen.md#d25-notestatusdt) *Fehlerbehandlung*) | *All* — keine Eingrenzung nach Status. |
| Notizzeile — Typkennzeichen | display | `VoiceNote.type` | — |
| Notizzeile — Titel | display | `VoiceNote.processedTitle`, falls gesetzt, sonst ein Platzhalter für die unverarbeitete Notiz | — |
| Notizzeile — Auszug | display | Auszug aus `VoiceNote.processedBody` (bzw. aus dem Transkript, solange noch nicht verarbeitet) | — |
| Notizzeile — Status-Badge | display | `VoiceNote.status`, mit der visuellen *error*-Variante, wenn `VoiceNote.errorMessage` nicht leer ist | — |
| Notizzeile — Issue-Referenz | display | `VoiceNote.githubIssueNumber` (dargestellt als `#<n>`); nur angezeigt, wenn vorhanden | — |
| Notizzeile — Zeitstempel | display | `VoiceNote.createdAt` | — |
| Seitenanzeige | display | — | Seite 1; Gesamtzahl der Seiten aus dem Listenumfang abgeleitet. |

##### GUI Dynamik

**Typfilter ändern**

- **Auslöser:** Auswahl eines Werts in der Auswahl *Type*.
- **Vorbedingungen:** Keine.
- **Wirkung:** Stellt den Listenbereich an Ort und Stelle gemäß der neuen Eingrenzung neu dar; ist die resultierende Liste leer, greift das Muster *Leerzustände* ([§B1.4.7](#b147-leerzustände)) in seiner filterbedingten Variante.

**Statusfilter ändern**

- **Auslöser:** Auswahl eines Werts in der Auswahl *Status*.
- **Vorbedingungen:** Keine.
- **Wirkung:** Wie *Typfilter ändern*, grenzt aber nach `VoiceNote.status` ein.

**Notizzeile öffnen**

- **Auslöser:** Klick auf eine Notizzeile.
- **Vorbedingungen:** Keine.
- **Wirkung:** Weiterleitung zu [DLG-08](#dlg-08--notizdetail) für die ausgewählte `VoiceNote` ([UC-10](F2-anwendungsfaelle.md#uc-10--sprachnotiz-ansehen)).

**Seiten blättern**

- **Auslöser:** Klick auf eine Seitenzahl oder auf den Vor-/Zurück-Pfeil im Blätter-Element.
- **Vorbedingungen:** Die Zielseite existiert.
- **Wirkung:** Stellt den Listenbereich an Ort und Stelle mit der passenden Seite der Sprachnotizen neu dar, absteigend sortiert nach `VoiceNote.createdAt`. Der Dialog bleibt auf [DLG-07](#dlg-07--notizliste).

**Clear filter** (nur im filterbedingten Leerzustand)

- **Auslöser:** Klick auf das Bedienelement *Clear filter*, das das Muster *Leerzustände* darstellt, wenn die aktuelle Filterkombination keine Treffer hat.
- **Vorbedingungen:** Die Liste ist aktuell durch Filterung leer (siehe [§B1.4.7](#b147-leerzustände)).
- **Wirkung:** Setzt *Type* und *Status* auf *All* zurück und stellt den Listenbereich neu dar.

---

#### DLG-08 — Notizdetail

[DLG-08](#dlg-08--notizdetail) ist Hauptdialog für [UC-10](F2-anwendungsfaelle.md#uc-10--sprachnotiz-ansehen) und Einstiegspunkt für [UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten), [UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten), [UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden) und [UC-11](F2-anwendungsfaelle.md#uc-11--sprachnotiz-löschen). Der Bildschirm stellt die drei Lebenszyklusstufen der Notiz (`recorded`, `processed`, `sent` gemäß [D2.5](D2-datentypen.md#d25-notestatusdt)) als vertikale Zeitleiste dar; welche Bedienmöglichkeiten in jeder Stufe angeboten werden, hängt vom aktuellen Status der Notiz ab.

*Status `recorded` — nur die Audiowiedergabe ist verfügbar; die nächste Folgeaktion ist *Process Note* ([UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten)):*

![DLG-08 (recorded)](screenshots/dlg-08-note-detail-recorded.png)

*Processing — synchroner Ladezustand während [UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten) (gemäß [NFR-12a-01](N1-nichtfunktional.md) *Synchrone Verarbeitung*):*

![DLG-08 (processing)](screenshots/dlg-08-note-detail-processing.png)

*Status `processed` — der strukturierte Inhalt ist schreibgeschützt sichtbar; *Edit* ([UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten)) und *Create Ticket* ([UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden)) werden angeboten:*

![DLG-08 (processed)](screenshots/dlg-08-note-detail-processed.png)

*Bearbeitungsvariante der Stufe `processed` ([UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten)) — Titel, Body und typspezifische Zusatzfelder sind bearbeitbar:*

![DLG-08 (editing)](screenshots/dlg-08-note-detail-editing.png)

*Status `sent` — die von [UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden) erzeugte Issue-Referenz wird angezeigt; keine weiteren Folgeaktionen:*

![DLG-08 (sent)](screenshots/dlg-08-note-detail-sent.png)

*Error — zeigt eine fehlgeschlagene synchrone Operation gemäß [NFR-12d-01](N1-nichtfunktional.md) *Synchrone Fehlerbehandlung*:*

![DLG-08 (error)](screenshots/dlg-08-note-detail-error.png)

| Abschnitt | Inhalt |
|---------|---------|
| **Kennung** | DLG-08 |
| **Name** | Notizdetail |
| **Realisiert** | [UC-10](F2-anwendungsfaelle.md#uc-10--sprachnotiz-ansehen) (Hauptdialog); [UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten), [UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten), [UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden), [UC-11](F2-anwendungsfaelle.md#uc-11--sprachnotiz-löschen) — alle von diesem Bildschirm aus gestartet. |
| **Zweck** | Eine einzelne Sprachnotiz ansehen und jeden weiteren Anwendungsfall ausführen, der für ihren aktuellen Status in Frage kommt — sie verarbeiten, den generierten Inhalt bearbeiten, sie als GitHub-Issue versenden oder sie löschen. |
| **Einstiegspunkte** | Zeile der neuesten Notizen auf [DLG-06](#dlg-06--dashboard); Klick auf eine Zeile in [DLG-07](#dlg-07--notizliste). |
| **Layoutbereiche** | Navigationsrahmen; Rücksprung zu [DLG-07](#dlg-07--notizliste); Kopfbereich mit Titel, Status-Badge, Nachrichtentyp-Kennzeichen und Zeitstempel; Bereich der Lebenszyklusstufen, der die drei Stufen (`recorded`, `processed`, `sent`) darstellt — die Audiowiedergabe in der Stufe *recorded*, den strukturierten Inhalt (Transkript, generierter Titel, generierter Body, typspezifische Zusatzfelder gemäß [D2.7](D2-datentypen.md#d27-typespecificdata)) in der Stufe *processed*, die bei Bedarf in eine Bearbeitungsvariante wechselt, und die Issue-Referenz in der Stufe *sent*; Gefahrenbereich mit der Aktion *Delete Note*. |
| **Ergebnisse** | *Process / Save / Create Ticket erfolgreich:* Die betreffende Stufe wird an Ort und Stelle aktualisiert; der Anwender bleibt auf [DLG-08](#dlg-08--notizdetail), und die Bedienmöglichkeiten der nächsten Stufe werden verfügbar.<br>*Löschen bestätigt:* [DLG-07](#dlg-07--notizliste).<br>*Back to Notes:* [DLG-07](#dlg-07--notizliste). |
| **Validierung** | Dialogebene: Im Bearbeitungsmodus dürfen Pflichtfelder nicht leer sein, Freitextfelder müssen ihre Längengrenzen einhalten und typspezifische Zusatzfelder ihr deklariertes Schema erfüllen. Die algorithmische Validierung steht in [N2](N2-querschnittskonzepte.md) *Validierung* (gestützt auf [D2.7](D2-datentypen.md#d27-typespecificdata)); die Markdown-Bereinigung steht in [F3.AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung). |
| **Leer-/Lade-/Fehlerzustände** | *Laden:* *Rückmeldung bei synchronen Operationen* ([§B1.4.3](#b143-rückmeldung-bei-synchronen-operationen)) ersetzt die Aktionen der betroffenen Stufe durch eine Fortschrittsanzeige, solange *Process Note* oder *Create Ticket* läuft ([NFR-12a-01](N1-nichtfunktional.md)).<br>*Fehler:* *Synchrone Fehlerbehandlung* ([§B1.4.4](#b144-synchrone-fehlerbehandlung)) zeigt Fehlschläge der Transkription, der Inhaltsgenerierung oder des Versands an GitHub an, wo sinnvoll mit der Möglichkeit eines erneuten Versuchs ([NFR-12d-01](N1-nichtfunktional.md)).<br>*Formularvalidierung:* Fehler auf Dialogebene erscheinen direkt am Feld in der Bearbeitungsvariante. |
| **Qualitäten** | [NFR-12a-01](N1-nichtfunktional.md) *Synchrone Verarbeitung*; [NFR-12d-01](N1-nichtfunktional.md) *Synchrone Fehlerbehandlung*; [NFR-15b-04](N1-nichtfunktional.md) *Bereinigung des Issue-Inhalts* über [F3.AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung). |

Der Dialog hat mehrere Zustände: `recorded`, `processed`, *editing* (ein Unterzustand von `processed`), `sent`. Der *Kopfbereich* und der *Rücksprung* sind in allen vier Zuständen vorhanden und identisch; je Zustand unterscheidet sich der Bereich der Lebenszyklusstufen darin, welche Stufen befüllt sind und welche Aktionen angeboten werden. Die Darstellungen *processing* und *error* richten sich nach den querschnittlichen Mustern in [§B1.4.3](#b143-rückmeldung-bei-synchronen-operationen) bzw. [§B1.4.4](#b144-synchrone-fehlerbehandlung) und werden nicht als eigene Zustände erneut tabelliert.

Die folgenden Felder des Kopfbereichs sind in jedem Zustand vorhanden; die Tabellen *GUI Statik* je Zustand führen nur die zusätzlichen Felder auf, die der Bereich der Lebenszyklusstufen einbringt.

| Feld | Art | Abbildung | Vorbelegung |
|-------|------|---------|---------|
| Kopfbereich — Titel | display | `VoiceNote.processedTitle`, falls gesetzt, sonst ein Platzhalter („Voice Note“) für die unverarbeitete Notiz | — |
| Kopfbereich — Status-Badge | display | `VoiceNote.status`, mit der visuellen *error*-Variante, wenn `VoiceNote.errorMessage` nicht leer ist | — |
| Kopfbereich — Typkennzeichen | display | `VoiceNote.type` (gemäß [D2.4](D2-datentypen.md#d24-messagetypedt)) | — |
| Kopfbereich — Zeitstempel | display | `VoiceNote.createdAt` | — |

Die folgenden Aktionen sind in jedem Zustand vorhanden und werden nicht je Zustand erneut aufgeführt:

**Back to Notes**

- **Auslöser:** Klick auf den Rücksprung *Back to Notes*.
- **Vorbedingungen:** Keine.
- **Wirkung:** Weiterleitung zu [DLG-07](#dlg-07--notizliste).

**Audioaufnahme abspielen**

- **Auslöser:** Klick auf das Wiedergabe-Bedienelement in der Stufenkarte *Recorded*.
- **Vorbedingungen:** Keine (das Audio ist gemäß [D1](D1-datenmodell.md#voicenote) *Invarianten des Audiodokuments* für die gesamte Lebensdauer an die `VoiceNote` gebunden).
- **Wirkung:** Spielt die Audioaufnahme ab, auf die `VoiceNote.audioPath` verweist. Der Dialog wechselt nicht.

**Delete Note**

- **Auslöser:** Klick auf den Button *Delete Note* im Gefahrenbereich.
- **Vorbedingungen:** Keine — die Aktion wird in jedem Zustand angeboten.
- **Wirkung:** Öffnet das Muster *Bestätigungsdialoge* ([§B1.4.5](#b145-bestätigungsdialoge)). Bei *Cancel* bleibt der Dialog unverändert; bei *Confirm* löscht das System die Notiz ([UC-11](F2-anwendungsfaelle.md#uc-11--sprachnotiz-löschen)) — Sprachnotiz und gebundenes Audiodokument werden gemäß [D1](D1-datenmodell.md#voicenote) *Invarianten des Audiodokuments* in einem einzigen Alles-oder-nichts-Schritt entfernt — und leitet zu [DLG-07](#dlg-07--notizliste) weiter.

##### GUI Statik — Zustand `recorded`

| Feld | Art | Abbildung | Vorbelegung |
|-------|------|---------|---------|
| Stufe 1 — Überschrift der Karte *Recorded* | display | — | „Recorded“. |
| Stufe 1 — Bedienelement der Audiowiedergabe | display | `VoiceNote.audioPath` | — |
| Stufe 2 — Überschrift der Karte *Processed* | display | — | „Processed“ (ausgegraut — noch nicht erreicht). |
| Stufe 3 — Überschrift der Karte *Sent to GitHub* | display | — | „Sent to GitHub“ (ausgegraut — noch nicht erreicht). |

##### GUI Dynamik — Zustand `recorded`

**Process Note**

- **Auslöser:** Klick auf den Button *Process* in der Stufenkarte *Processed*.
- **Vorbedingungen:** Die Notiz hat `VoiceNote.status` = `recorded`.
- **Wirkung:** Löst Transkription und Inhaltsgenerierung aus ([UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten)). Während der Anwender auf das Ergebnis wartet, ist das Bedienelement *Process* gemäß *Rückmeldung bei synchronen Operationen* ([§B1.4.3](#b143-rückmeldung-bei-synchronen-operationen)) und [NFR-12a-01](N1-nichtfunktional.md) *Synchrone Verarbeitung* durch eine Fortschrittsanzeige ersetzt. Bei Erfolg befüllt das System `VoiceNote.transcript`, `VoiceNote.processedTitle`, `VoiceNote.processedBody` sowie alle aus der Sprache ableitbaren `VoiceNote.metadata`-Slots, setzt `VoiceNote.status` auf `processed`, und der Dialog wird im Zustand `processed` neu dargestellt. Bei einem Fehlschlag bleibt der Dialog im Zustand `recorded` und zeigt den Fehler direkt am Bedienelement gemäß *Synchrone Fehlerbehandlung* ([§B1.4.4](#b144-synchrone-fehlerbehandlung)) und [NFR-12d-01](N1-nichtfunktional.md); `VoiceNote.errorMessage` wird befüllt, `VoiceNote.status` rückt nicht vor.

##### GUI Statik — Zustand `processed`

Die Stufenkarte *Recorded* aus dem Zustand `recorded` bleibt vorhanden und unverändert. Zusätzlich:

| Feld | Art | Abbildung | Vorbelegung |
|-------|------|---------|---------|
| Stufe 2 — *Transcript* (schreibgeschützt) | display | `VoiceNote.transcript` | — |
| Stufe 2 — *Title* (schreibgeschützt) | display | `VoiceNote.processedTitle` | — |
| Stufe 2 — *Body* (schreibgeschützt) | display | `VoiceNote.processedBody` | — |
| Stufe 3 — Überschrift der Karte *Sent to GitHub* | display | — | „Sent to GitHub“ (ausgegraut — noch nicht erreicht). |

##### GUI Dynamik — Zustand `processed`

**Edit**

- **Auslöser:** Klick auf den Button *Edit* in der Stufenkarte *Processed*.
- **Vorbedingungen:** Die Notiz hat `VoiceNote.status` = `processed`.
- **Wirkung:** Versetzt den Dialog in den Zustand *editing*. Der Wert von `VoiceNote.status` ändert sich nicht.

**Create Ticket**

- **Auslöser:** Klick auf den Button *Create Ticket* in der Stufenkarte *Sent to GitHub*.
- **Vorbedingungen:** Die Notiz hat `VoiceNote.status` = `processed`.
- **Wirkung:** Löst den Versand an GitHub aus ([UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden)). Markdown wird vor dem Versand gemäß [F3.AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung) bereinigt. Während der Anwender auf das Ergebnis wartet, ist das Bedienelement *Create Ticket* gemäß *Rückmeldung bei synchronen Operationen* ([§B1.4.3](#b143-rückmeldung-bei-synchronen-operationen)) durch eine Fortschrittsanzeige ersetzt. Bei Erfolg erzeugt das System ein `GitHubIssue` aus `VoiceNote.processedTitle` / `VoiceNote.processedBody` (bereinigt) / dem konfigurierten Label je Typ (gemäß [D2.4](D2-datentypen.md#d24-messagetypedt)), befüllt `VoiceNote.githubIssueNumber` und `VoiceNote.githubIssueUrl`, setzt `VoiceNote.status` auf `sent` und stellt den Dialog im Zustand `sent` neu dar. Bei einem Fehlschlag bleibt der Dialog im Zustand `processed`, zeigt den Fehler direkt am Bedienelement gemäß *Synchrone Fehlerbehandlung* ([§B1.4.4](#b144-synchrone-fehlerbehandlung)), befüllt `VoiceNote.errorMessage` und bietet die Aktion erneut an.

##### GUI Statik — Zustand *editing*

Die Stufenkarten *Recorded* und *Sent to GitHub* bleiben vorhanden und unverändert. Zusätzlich:

| Feld | Art | Abbildung | Vorbelegung |
|-------|------|---------|---------|
| Stufe 2 — *Transcript* (schreibgeschützte Referenz) | display | `VoiceNote.transcript` | — |
| Stufe 2 — *Title* (bearbeitbar) | input (mandatory) | `VoiceNote.processedTitle` | Vorausgefüllt mit dem aktuell persistierten Wert. |
| Stufe 2 — *Body* (bearbeitbar) | input (mandatory) | `VoiceNote.processedBody` | Vorausgefüllt mit dem aktuell persistierten Wert. |
| Stufe 2 — *Extra fields* — *YouTube URL* (nur sichtbar, wenn `VoiceNote.type` = `youtube`) | input (mandatory) | `VoiceNote.metadata.youtubeUrl` (Slot gemäß [D2.7](D2-datentypen.md#d27-typespecificdata)) | Vorausgefüllt mit dem aktuell persistierten Wert. |
| Stufe 2 — *Extra fields* — *Entry Date* (nur sichtbar, wenn `VoiceNote.type` = `diary`) | input (optional) | `VoiceNote.metadata.entryDate` (Slot gemäß [D2.7](D2-datentypen.md#d27-typespecificdata)) | Vorausgefüllt mit dem aktuell persistierten Wert. |
| Stufe 2 — *Extra fields* — *Vault* (nur sichtbar, wenn `VoiceNote.type` = `obsidian`) | input (optional) | `VoiceNote.metadata.vault` (Slot gemäß [D2.7](D2-datentypen.md#d27-typespecificdata)) | Vorausgefüllt mit dem aktuell persistierten Wert. |
| Stufe 2 — *Extra fields* — *Deadline* (nur sichtbar, wenn `VoiceNote.type` = `todo`) | input (optional) | `VoiceNote.metadata.deadline` (Slot gemäß [D2.7](D2-datentypen.md#d27-typespecificdata)) | Vorausgefüllt mit dem aktuell persistierten Wert. |

Das Bedienelement *Create Ticket* in der Stufenkarte *Sent to GitHub* wird dargestellt, ist aber deaktiviert, solange die Bearbeitung läuft.

##### GUI Dynamik — Zustand *editing*

**Save**

- **Auslöser:** Klick auf den Button *Save* in der Stufenkarte *Processed*.
- **Vorbedingungen:** *Title* und *Body* sind nicht leer; typspezifische Zusatzfelder erfüllen ihr deklariertes Schema gemäß [D2.7](D2-datentypen.md#d27-typespecificdata). Validierungsverstöße erscheinen direkt am Feld gemäß *Rückmeldung zur Formularvalidierung* ([§B1.4.6](#b146-rückmeldung-zur-formularvalidierung)).
- **Wirkung:** Übermittelt den bearbeiteten Inhalt ([UC-07](F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten)). Markdown wird vor der Persistierung gemäß [F3.AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung) und [NFR-15b-04](N1-nichtfunktional.md) bereinigt. Bei Erfolg werden die neuen Werte in `VoiceNote.processedTitle`, `VoiceNote.processedBody` und den betroffenen `VoiceNote.metadata`-Slots persistiert; `VoiceNote.status` ändert sich nicht; der Dialog wird im Zustand `processed` neu dargestellt. Bei einem Fehlschlag bleibt der Dialog im Zustand *editing*, und der Fehler wird direkt angezeigt.

**Cancel**

- **Auslöser:** Klick auf den Link *Cancel* in der Stufenkarte *Processed*.
- **Vorbedingungen:** Keine.
- **Wirkung:** Verwirft die ungespeicherten Änderungen und versetzt den Dialog zurück in den Zustand `processed`. Persistierte Werte bleiben unberührt.

##### GUI Statik — Zustand `sent`

Die Stufenkarten *Recorded* und *Processed* bleiben vorhanden und unverändert (das Bedienelement *Edit* in der Karte *Processed* wird nicht mehr angeboten — siehe *GUI Dynamik* unten). Zusätzlich:

| Feld | Art | Abbildung | Vorbelegung |
|-------|------|---------|---------|
| Stufe 3 — Issue-Referenz (dargestellt als `Issue #<n>` und als Link) | display | `VoiceNote.githubIssueNumber` und `VoiceNote.githubIssueUrl` | — |

##### GUI Dynamik — Zustand `sent`

In diesem Zustand werden keine Folgeaktionen angeboten. Die Inhaltsstufen der Notiz sind schreibgeschützt — das Bedienelement *Edit* aus dem Zustand `processed` wird nicht dargestellt, da das versendete Issue bei GitHub nicht dem Lebenszyklus von Herold unterliegt ([NG-03](P1-ziele-rahmenbedingungen.md) *Lokaler Ticket-Lebenszyklus*).

**Versendetes Issue öffnen**

- **Auslöser:** Klick auf den Link der Issue-Referenz in der Stufenkarte *Sent to GitHub*.
- **Vorbedingungen:** Keine.
- **Wirkung:** Öffnet `VoiceNote.githubIssueUrl` in einem neuen Tab. Herold selbst navigiert nicht.

Die gemeinsamen Aktionen *Back to Notes*, *Audioaufnahme abspielen* und *Delete Note* bleiben unverändert verfügbar.

---

### B1.3.4 Konfiguration

#### DLG-10 — Einstellungen

![DLG-10 — Einstellungen](screenshots/dlg-10-settings.png)

| Abschnitt | Inhalt |
|---------|---------|
| **Kennung** | DLG-10 |
| **Name** | Einstellungen |
| **Realisiert** | [UC-12](F2-anwendungsfaelle.md#uc-12--einstellungen-ansehen); bietet eine Abkürzung zu [UC-04](F2-anwendungsfaelle.md#uc-04--abmelden). |
| **Zweck** | Dem Anwender ermöglichen, die aktiven, schreibgeschützten Systeminformationen einzusehen — Versandziel bei GitHub, Authentifizierungszustand und Produktkennung — und daneben eine ausdrückliche Abmeldung anbieten. |
| **Einstiegspunkte** | Eintrag *Settings* im Navigationsrahmen. |
| **Layoutbereiche** | Navigationsrahmen; Seitenkopf; Bereich *GitHub* mit dem Versandziel (Owner und Repository, mit teilweise maskierten, nicht geheimen Zeichen dargestellt); Bereich *Authentication* mit dem Zustand des zweiten Faktors und des API-Schlüssels; Bereich *About* mit Produktname und Version; Abmeldeaktion. |
| **Ergebnisse** | *Logout:* Session ungültig gemacht; Weiterleitung zu [DLG-01](#dlg-01--anmeldung-erster-faktor).<br>*Keine andere Zustandsänderung ist von diesem Bildschirm aus möglich* — Konfigurationsänderungen erfolgen Out-of-Band auf dem Host (siehe P1-Randbedingungen). |
| **Validierung** | Entfällt. |
| **Leer-/Lade-/Fehlerzustände** | Für die Seite selbst keine zu erwarten; die angezeigten Werte sind statische Konfiguration plus kontobezogener Zustand. |
| **Qualitäten** | *Anwendungsrahmen* ([§B1.4.1](#b141-anwendungsrahmen)); der schreibgeschützte Charakter entspricht der P1-Randbedingung, dass die Konfiguration auf dem Host verwaltet wird. |

##### GUI Statik

| Feld | Art | Abbildung | Vorbelegung |
|-------|------|---------|---------|
| Seitentitel | display | — | „Settings“. |
| Seitenuntertitel | display | — | „Configuration and account management.“ |
| GitHub *Owner* | display | `GitHubRepository.owner`, teilweise maskiert (nur die ersten und letzten Zeichen des konfigurierten Werts werden dargestellt, die Mitte wird durch `*`-Zeichen ersetzt) | Aus der Host-Konfiguration ([UC-12](F2-anwendungsfaelle.md#uc-12--einstellungen-ansehen)). |
| GitHub *Repo* | display | `GitHubRepository.name`, nach derselben Regel teilweise maskiert | Aus der Host-Konfiguration. |
| Authentication — *TOTP Confirmed* | display | Abgeleitet aus `Operator.totpConfirmedAt` (gesetzt ⇒ bestätigt; nicht gesetzt ⇒ nicht bestätigt) | Aktueller Wert. |
| Authentication — *API Key Active* | display | Abgeleitet aus `Operator.apiKeyHash` (vorhanden ⇒ aktiv; fehlend ⇒ inaktiv) | Aktueller Wert. |
| About — Produktname | display | — | „Herold — Voice Dispatch System“. |
| About — Version | display | — | Build-Version der laufenden Herold-Instanz ([UC-12](F2-anwendungsfaelle.md#uc-12--einstellungen-ansehen)). |

##### GUI Dynamik

**Logout**

- **Auslöser:** Klick auf den Button *Logout* (oder auf das Element *Sign out* im dauerhaften Navigationsrahmen — siehe [§B1.4.1](#b141-anwendungsrahmen)).
- **Vorbedingungen:** Keine.
- **Wirkung:** Löst [UC-04](F2-anwendungsfaelle.md#uc-04--abmelden) aus. Die Session wird ungültig gemacht, und der Dialog leitet zu [DLG-01](#dlg-01--anmeldung-erster-faktor) weiter.

---

## B1.4 Querschnittliche Dialogmuster

Muster, die auf mehreren Bildschirmen wiederverwendet werden. Jeder Unterabschnitt beschreibt das Muster einmal; die Spezifikationen je Bildschirm in B1.3 verweisen nur namentlich auf den Unterabschnitt.

### B1.4.1 Anwendungsrahmen

Jeder authentifizierte Bildschirm ([DLG-06](#dlg-06--dashboard) bis [DLG-10](#dlg-10--einstellungen)) ist in dieselbe dauerhafte Navigationsfläche eingebettet, die die vier Hauptziele anbietet — *Dashboard* ([DLG-06](#dlg-06--dashboard)), *Record* ([DLG-09](#dlg-09--sprachnotiz-aufnehmen)), *Notes* ([DLG-07](#dlg-07--notizliste)), *Settings* ([DLG-10](#dlg-10--einstellungen)) — sowie ein Element *Sign out*, das [UC-04](F2-anwendungsfaelle.md#uc-04--abmelden) realisiert. Die Position des Elements passt sich dem Layout an (eine dauerhafte Seitenleiste im Desktop-Formfaktor und eine Leiste am unteren Rand auf Mobilgeräten gemäß [§B1.4.9](#b149-mobile-nutzung)), sein Bestand ist jedoch unveränderlich. Der Rahmen wird auf allen authentifizierten Bildschirmen identisch dargestellt; das aktive Ziel ist hervorgehoben. Auf allen Bildschirmen in [§B1.3.1](#b131-zugang) (Zugang) fehlt der Rahmen, da noch keine Session aufgebaut ist.

*Desktop-Rahmen — dauerhafte Seitenleiste mit Marke, vier Zielen und einer am unteren Ende verankerten Abmeldung:*

![Desktop-Rahmen — Seitenleiste](screenshots/pattern-desktop-chrome.png)

*Mobiler Rahmen — dieselben Ziele als Leiste am unteren Rand; die Marke entfällt, und der obere Bereich zeigt nur den Bildschirmtitel:*

![Mobiler Rahmen — Leiste am unteren Rand](screenshots/pattern-mobile-chrome.png)

### B1.4.2 Umleitung ohne Authentifizierung

Ruft der Anwender einen authentifizierten Bildschirm ([DLG-06](#dlg-06--dashboard) bis [DLG-10](#dlg-10--einstellungen)) ohne aktive Session auf — etwa nachdem die Session durch [UC-04](F2-anwendungsfaelle.md#uc-04--abmelden) ungültig gemacht wurde oder anderweitig abgelaufen ist —, leitet das System ihn zu [DLG-01](#dlg-01--anmeldung-erster-faktor) um, statt den angeforderten Bildschirm darzustellen. Es wird kein Teilinhalt des angeforderten Bildschirms gezeigt. Nach erfolgreicher Anmeldung landet der Anwender auf [DLG-06](#dlg-06--dashboard); der ursprünglich angeforderte Bildschirm wird nach der Anmeldung *nicht* erneut aufgelöst (die Erhaltung von Deep Links liegt außerhalb des Umfangs).

### B1.4.3 Rückmeldung bei synchronen Operationen

Operationen, bei denen der Anwender gemäß [NFR-12a-01](N1-nichtfunktional.md) *Synchrone Verarbeitung* warten muss — *Process Note* ([UC-06](F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten)), *Create Ticket* ([UC-08](F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden)) und die Aktionen zur Prüfung von Zugangsdaten in [DLG-01](#dlg-01--anmeldung-erster-faktor)/[DLG-02](#dlg-02--prüfung-des-zweiten-faktors)/[DLG-03](#dlg-03--einrichtung-des-zweiten-faktors)/[DLG-04](#dlg-04--wiederherstellung) —, ersetzen ihr auslösendes Bedienelement durch eine nicht interaktive Fortschrittsanzeige und deaktivieren jede andere Aktion, die die laufende Operation stören würde. Die Ladeanzeige ist auf die betroffene Stufe bzw. den betroffenen Formularbereich beschränkt; der übrige Bildschirm bleibt sichtbar, damit der Anwender den Kontext behält. Die erwartete Dauer liegt in dem in [NFR-12a-01](N1-nichtfunktional.md) genannten Rahmen — typischerweise bis zu ~5 s bei kurzen Notizen und ~10–15 s bei Notizen von etwa ein bis zwei Minuten. Das Muster enthält kein ausdrückliches Abbruch-Bedienelement, da sich ein bereits laufender Aufruf an ein Nachbarsystem nicht sinnvoll abbrechen lässt.

*Beispiel — [DLG-08](#dlg-08--notizdetail) während *Process Note*: Die Stufenkarte *Processed* wird durch eine Fortschrittsanzeige ersetzt, während der Anwender auf das Ergebnis wartet; Navigationsrahmen und umgebende Stufen bleiben sichtbar:*

![Rückmeldung bei synchronen Operationen (DLG-08 processing)](screenshots/dlg-08-note-detail-processing.png)

### B1.4.4 Synchrone Fehlerbehandlung

Schlägt eine Aktion fehl, die unter [NFR-12d-01](N1-nichtfunktional.md) *Synchrone Fehlerbehandlung* fällt, zeigt das System den Fehler direkt neben dem auslösenden Bedienelement an (nicht als flüchtigen Toast) und hält den Anwender auf demselben Bildschirm. Der Status der Notiz rückt *nicht* vor, der Fehlergrund bleibt an der Notiz gespeichert, und die ursprüngliche Aktion bleibt verfügbar, damit der Anwender bewusst einen erneuten Versuch starten kann — es gibt keine automatische Wiederholung. Der Wortlaut ist der von der zugrunde liegenden Operation gelieferte Fehlergrund; im Wiederherstellungszweig ([UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen)) wird er durch eine einzige generische Ablehnung gemäß [NFR-15a-04](N1-nichtfunktional.md) *Ablauf des Wiederherstellungs-Tokens* ersetzt, die die drei Fehlerarten bewusst nicht unterscheidet.

*Beispiel — [DLG-08](#dlg-08--notizdetail) nach einem fehlgeschlagenen Verarbeitungsversuch: Der Fehlergrund wird direkt angezeigt, der Status bleibt `recorded`, und das Bedienelement *Process Note* wird erneut angeboten, damit der Anwender es noch einmal versuchen kann:*

![Synchrone Fehlerbehandlung (DLG-08 error)](screenshots/dlg-08-note-detail-error.png)

### B1.4.5 Bestätigungsdialoge

Irreversible Aktionen — derzeit nur *Delete Note* ([UC-11](F2-anwendungsfaelle.md#uc-11--sprachnotiz-löschen)) — öffnen eine Bestätigungsabfrage, die die betroffene Notiz benennt, die Unumkehrbarkeit der Aktion bekräftigt und zwei klar unterscheidbare Bedienelemente anbietet: *Confirm* und *Cancel*. Das destruktive *Confirm* ist gegenüber *Cancel* visuell zurückgenommen, damit es nicht reflexhaft ausgelöst werden kann. Die Abfrage blockiert die Interaktion mit dem darunterliegenden Bildschirm, bis sie beantwortet ist. *Cancel* lässt den darunterliegenden Bildschirm unverändert; *Confirm* führt das synchrone Löschen aus und wechselt bei Erfolg von [DLG-08](#dlg-08--notizdetail) zu [DLG-07](#dlg-07--notizliste).

*Beispiel — Bestätigungsdialog, geöffnet aus [DLG-08](#dlg-08--notizdetail) für [UC-11](F2-anwendungsfaelle.md#uc-11--sprachnotiz-löschen); der darunterliegende Bildschirm ist abgedunkelt, aber sichtbar, damit der Anwender den Kontext behält:*

![Bestätigungsdialog (Delete Note)](screenshots/pattern-confirm-modal.png)

### B1.4.6 Rückmeldung zur Formularvalidierung

Validierungsmeldungen auf Dialogebene erscheinen direkt neben dem betroffenen Feld (nicht in einem globalen Banner) und erst beim Absenden; sie unterbrechen den Anwender nicht, während er noch tippt. Die algorithmische Validierung steht in [N2](N2-querschnittskonzepte.md) *Validierung* und wird von Herold ausgeführt; B1 legt nur fest, *wo* ihr Ergebnis erscheint, nicht *wie* es berechnet wird. In der Bearbeitungsvariante von [DLG-08](#dlg-08--notizdetail) werden die typspezifischen Zusatzfelder gegen ihr in [D2.7](D2-datentypen.md#d27-typespecificdata) deklariertes Schema validiert; jedes verletzende Feld erhält eine eigene Meldung, das Formular wird nicht abgeschickt, und das Bedienelement *Save* bleibt verfügbar, damit der Anwender korrigieren und es erneut versuchen kann.

*Beispiel — Bearbeitungsvariante von [DLG-08](#dlg-08--notizdetail) für eine Notiz vom Typ *YouTube Transcription*: Das Feld für die Quell-URL zeigt eine feldbezogene Verstoßmeldung („Must be a valid `http(s)` URL“); andere Felder sind nicht betroffen; das Bedienelement *Save* bleibt sichtbar:*

![Rückmeldung zur Formularvalidierung (DLG-08 editing)](screenshots/dlg-08-note-detail-editing.png)

### B1.4.7 Leerzustände

Wo ein listenförmiger Bereich noch keinen Inhalt hat — der Bereich der neuesten Notizen in [DLG-06](#dlg-06--dashboard), der Listenbereich in [DLG-07](#dlg-07--notizliste) ([UC-09](F2-anwendungsfaelle.md#uc-09--sprachnotizen-durchsehen)) —, ersetzt der Bildschirm die Liste durch eine kurze Meldung, die benennt, was fehlt, und eine direkt eingebettete Aktion, mit der sich der fehlende Inhalt anlegen lässt (typischerweise *Capture a note*, mit Weiterleitung zu [DLG-09](#dlg-09--sprachnotiz-aufnehmen)). Der Leerzustand ist kein Fehler: keine Fehlergestaltung, kein erneuter Versuch. Eine durch Filterung geleerte Liste ([DLG-07](#dlg-07--notizliste)) verwendet dasselbe Muster, erläutert aber stattdessen die Filterkombination, und die Einstiegsaktion ist *Clear filter*.

*Beispiel — anfänglicher Leerzustand in [DLG-07](#dlg-07--notizliste): erläutert, was fehlt, und bietet die Einstiegsaktion an:*

![Leerzustand — noch keine Notizen](screenshots/pattern-empty-list.png)

*Beispiel — filterbedingter Leerzustand in [DLG-07](#dlg-07--notizliste): Die Filterauswahl bleibt sichtbar, der leere Bereich nennt die aktive Kombination, und die Einstiegsaktion ist *Clear filter*:*

![Leerzustand — Filter ohne Treffer](screenshots/pattern-empty-filtered.png)

### B1.4.8 Einmalige Anzeige von Geheimnissen

Ein Wert, den das System erzeugt und dem Anwender genau einmal zeigt und der danach nie wieder abrufbar ist, wird mit drei sich gegenseitig verstärkenden Hinweisen dargestellt: einem visuell abgesetzten Container ([DLG-03](#dlg-03--einrichtung-des-zweiten-faktors) nutzt scannbares Bereitstellungsmaterial; [DLG-05](#dlg-05--wiederherstellungsergebnis) nutzt den in der Farbe des zweiten Faktors gehaltenen Rahmen), einer Kopiermöglichkeit und einer ausdrücklichen Warnung, dass der Wert nicht erneut angezeigt wird. Wer den Bildschirm verlässt, verliert den Wert unwiderruflich; im Wiederherstellungsablauf bedeutet das, dass der Anwender [UC-03](F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) mit einem neu abgelegten Token erneut durchlaufen muss. Das Muster bietet kein Bedienelement „erneut anzeigen“.

Die beiden Bildschirme, die dieses Muster anwenden, sind [DLG-03](#dlg-03--einrichtung-des-zweiten-faktors) (TOTP-Geheimnis in scannbarer Form, siehe [§B1.3.1](#b131-zugang)) und [DLG-05](#dlg-05--wiederherstellungsergebnis) (neuer API-Schlüssel mit Kopiermöglichkeit und Warnung, siehe [§B1.3.1](#b131-zugang)).

### B1.4.9 Mobile Nutzung

Gemäß [NFR-13a-01](N1-nichtfunktional.md) *Nutzung auf Mobilgeräten und Desktop* ist jeder Bildschirm sowohl in einem aktuellen mobilen Browser (Safari iOS, Chrome Android) als auch in einem aktuellen Desktop-Browser nutzbar. Der Anwendungsrahmen ([§B1.4.1](#b141-anwendungsrahmen)) wechselt auf kleinen Viewports von einer Seitenleiste zu einer Leiste am unteren Rand; primäre Aktionen (insbesondere *Record* in [DLG-09](#dlg-09--sprachnotiz-aufnehmen) und *Save* in der Bearbeitungsvariante von [DLG-08](#dlg-08--notizdetail)) bleiben im Hochformat mit einem Daumen erreichbar. [DLG-09](#dlg-09--sprachnotiz-aufnehmen) ist eigens so gestaltet, dass das Aufnahme-/Stopp-Bedienelement während der Aufnahme das dominante Bedienziel ist, da dieser Anwendungsfall am häufigsten unterwegs genutzt wird.

*Beispiel — [DLG-09](#dlg-09--sprachnotiz-aufnehmen) im mobilen Hochformat: Das Aufnahme-Bedienelement ist das dominante Bedienziel; die Navigation rückt an den unteren Rand:*

![Mobile Nutzung (DLG-09 idle)](screenshots/pattern-mobile-recording.png)

---

## B1.5 Außerhalb des Umfangs von B1

- **Visuelle Gestaltungssprache.** Farben, Typografie, Glow, Abstände — zentral in `DESIGN.md` festgelegt, nicht je Bildschirm wiederholt.
- **Pixelgenaues Layout, Komponentenbibliothek oder Frontend-Framework.** Das sind Implementierungsentscheidungen; B1 bleibt auf der Ebene von Bereichen und Bedienelementen.
- **Interne URLs und Routennamen zwischen Bildschirmen.** Implementierungsgebunden; dokumentiert im Code und in der Architektur.
- **Algorithmische Validierung und Bereinigung.** Stehen in [N2](N2-querschnittskonzepte.md) *Validierung* (typspezifische Eingaben) und [F3.AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung) *Markdown-Bereinigung*; B1 benennt nur, wo ihr Ergebnis sichtbar wird.
- **Lokalisierung und Übersetzung.** Herold läuft in einer einzigen Sprache für einen einzigen Anwender; Mehrsprachigkeit ist nicht im Umfang.
- **Konformitätsstufen der Barrierefreiheit.** Verantwortet von [N1 §11d](N1-nichtfunktional.md#11d-anforderungen-an-die-barrierefreiheit); B1 beachtet nur die dort genannten Standardvorgaben des Frameworks zur Barrierefreiheit (a11y).

---

## B1.6 Querverweise

| Baustein | Bedeutung für B1 |
|-------|-----------------|
| [F2](F2-anwendungsfaelle.md) | Jeder Bildschirm in B1.3 realisiert einen oder mehrere Anwendungsfälle; die Zeile *Realisiert* in jeder Tabelle je Bildschirm nennt den UC und den Szenarioschritt. |
| [F3](F3-anwendungsfunktionen.md) | Die in B1 sichtbar werdende Bereinigung wird durch [AF-03](F3-anwendungsfunktionen.md#af-03--markdown-bereinigung) umgesetzt. |
| [N1](N1-nichtfunktional.md) | Rückmeldung bei synchroner Verarbeitung ([NFR-12a-01](N1-nichtfunktional.md)), Fehlerbehandlung ([NFR-12d-01](N1-nichtfunktional.md)), Ratenbegrenzung und Sperre ([NFR-15a-02](N1-nichtfunktional.md)), Randbedingungen für den Audio-Upload ([NFR-15a-03](N1-nichtfunktional.md)), Ablauf des Wiederherstellungs-Tokens ([NFR-15a-04](N1-nichtfunktional.md)), mobile Bedienbarkeit ([NFR-13a-01](N1-nichtfunktional.md)). |
| [N2](N2-querschnittskonzepte.md) | [N2.3](N2-querschnittskonzepte.md#n23-validierung) bildet die Grundlage der Rückmeldung zur Formularvalidierung in B1; [N2.4](N2-querschnittskonzepte.md#n24-authentifizierung-und-session) bildet die Grundlage für [DLG-01](#dlg-01--anmeldung-erster-faktor) bis [DLG-05](#dlg-05--wiederherstellungsergebnis) und das Muster der Umleitung ohne Authentifizierung in B1.4; [N2.5](N2-querschnittskonzepte.md#n25-fehlerbehandlung) ist die Quelle des Musters *Synchrone Fehlerbehandlung*; [N2.7](N2-querschnittskonzepte.md#n27-inhaltsbereinigung) ist die Richtlinie hinter dem Bereinigungsschritt, den B1 für die Bearbeitungsvariante von [DLG-08](#dlg-08--notizdetail) anführt. |
| `DESIGN.md` | Visuelle Identität. B1 abstrahiert bewusst davon. |
| [E2](E2-glossar.md) | Definitionen für *Nachrichtentyp*, *Sprachnotiz*, *Wiederherstellung*. |
