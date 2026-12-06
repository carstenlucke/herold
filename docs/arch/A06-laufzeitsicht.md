# 6 Laufzeitsicht

Die Laufzeitsicht zeigt, wie die Bausteine aus [Kapitel 5](A05-bausteinsicht.md) in den architektonisch entscheidenden Szenarien zusammenwirken. Auswahlkriterium nach arc42: Relevanz, nicht Vollständigkeit — die fünf folgenden Szenarien tragen jede nicht offensichtliche Laufzeitentscheidung (synchrone Pipeline, Fehlersemantik, Zwei-Faktor-Schranke, Out-of-Band-Wiederherstellung). Einfache CRUD-Szenarien (durchsehen, ansehen, bearbeiten, löschen — [UC-09](../spec/F2-anwendungsfaelle.md#uc-09--sprachnotizen-durchsehen)–[UC-11](../spec/F2-anwendungsfaelle.md#uc-11--sprachnotiz-löschen)) folgen dem üblichen Request/Response-Muster von Inertia und werden nicht als Diagramm dargestellt.

| Szenario | Anwendungsfall | Warum architektonisch relevant |
|----------|----------|------------------------------|
| [6.1](#61-sprachnotiz-aufnehmen) Aufnahme | [UC-05](../spec/F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen) | Aufnahme per `MediaRecorder` im Browser; Multipart-Upload; schemagesteuerte Validierung vor jeder Persistierung. |
| [6.2](#62-sprachnotiz-verarbeiten) Verarbeitung | [UC-06](../spec/F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten) | Die synchrone Pipeline mit zwei Anbietern aus [ADR-002](A09-architekturentscheidungen.md#adr-002-parität-von-entwicklung-und-produktion----apache--synchrone-verarbeitung); der am längsten laufende Request im System. |
| [6.3](#63-versand-an-github) Versand | [UC-08](../spec/F2-anwendungsfaelle.md#uc-08--sprachnotiz-versenden) | Bereinigung an der Versandgrenze; Einweg-Push; kein spekulativer Zustand bei einem Fehler mitten im Aufruf. |
| [6.4](#64-anmeldung-mit-integrierter-totp-einrichtung) Anmeldung | [UC-01](../spec/F2-anwendungsfaelle.md#uc-01--anmelden) + [UC-02](../spec/F2-anwendungsfaelle.md#uc-02--zweiten-faktor-einrichten) | Die zweistufige Session-Schranke inkl. Einrichtung beim ersten Start — die einzige Zugriffskontrolle des Systems ([N2.4](../spec/N2-querschnittskonzepte.md#n24-authentifizierung-und-session)). |
| [6.5](#65-zugang-wiederherstellen) Wiederherstellung | [UC-03](../spec/F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) | Der einzige Ablauf, der einen Out-of-Band-Kanal (Dateiablage des Hosts) in den Request-Pfad einbindet. |

Alle serverseitigen Schritte laufen innerhalb eines einzigen Apache/PHP-Requests; in diesem gesamten Kapitel gibt es keinen Umweg über eine Queue, kein Polling und keine Fortsetzung im Hintergrund.

---

## 6.1 Sprachnotiz aufnehmen

![Laufzeit — Aufnahme (UC-05)](diagrams-png/a06-capture.png)

*Quelle: [`diagrams/a06-capture.plantuml`](diagrams/a06-capture.plantuml).*

Bemerkenswerte Aspekte:

- **Die Aufnahme findet bis zum Absenden vollständig im Client statt.** `useAudioRecorder.ts` greift auf das Mikrofon zu, bevorzugt `audio/webm;codecs=opus` und fällt auf `audio/webm`, danach auf `audio/ogg;codecs=opus` zurück; alle 250 ms trifft ein Chunk ein, die Chunks werden zu einem einzigen `Blob` zusammengesetzt. Ein Abbruch vor *Save* persistiert daher nichts.
- **Validierung vor Persistierung.** `StoreVoiceNoteRequest` setzt die Upload-Randbedingungen aus [NFR-15a-03](../spec/N1-nichtfunktional.md#15a-zugriffsanforderungen) (zulässige MIME-Typen, Obergrenze 25 MB) und das typspezifische Metadatenschema durch; unbekannte Metadatenschlüssel werden in `validated()` stillschweigend entfernt. Ein 422 hinterlässt weder eine Zeile noch eine Datei ([N2.3](../spec/N2-querschnittskonzepte.md#n23-validierung)).
- **Zwei Schreibvorgänge, eine Besitzregel.** Zuerst wird die `VoiceNote`-Zeile (ULID-ID, `status = recorded`) angelegt, dann wird die Audiodatei als `audio/{ulid}.{ext}` gespeichert — die Endung ergibt sich aus dem tatsächlichen MIME-Typ (`webm`, `ogg` oder `m4a`) — und `audio_path` wird zurückverknüpft. Die Datei existiert nie ohne die Zeile, der sie gehört ([D1.1](../spec/D1-datenmodell.md#voicenote)).

## 6.2 Sprachnotiz verarbeiten

![Laufzeit — Verarbeitung (UC-06)](diagrams-png/a06-process.png)

*Quelle: [`diagrams/a06-process.plantuml`](diagrams/a06-process.plantuml).*

Bemerkenswerte Aspekte:

- **Zwei Anbieteraufrufe nacheinander, ein Request.** Transkription (`AIService::transcribe`, Timeout 120 s) und Generierung (`AIService::chat`, JSON-Modus) blockieren den Request des Anwenders unmittelbar hintereinander — die akzeptierte Abwägung aus [ADR-002](A09-architekturentscheidungen.md#adr-002-parität-von-entwicklung-und-produktion----apache--synchrone-verarbeitung), begrenzt durch [NFR-12a-01](../spec/N1-nichtfunktional.md#12a-anforderungen-an-geschwindigkeit-und-latenz).
- **Die Transkription entfällt, wenn bereits ein Transkript existiert.** `process` lässt sich nach einem Generierungsfehler günstig erneut ausführen: Das persistierte Transkript überspringt den Whisper-Aufruf, sodass eine Wiederholung nur die Chat Completion kostet.
- **Keine Statusprüfung beim Eintritt.** `process` akzeptiert eine Notiz in jedem Status und leert zuerst `error_message`; diese eine Aktion ist zugleich die erstmalige Verarbeitung und der Wiederholungsmechanismus aus [NFR-12d-01](../spec/N1-nichtfunktional.md#12d-anforderungen-an-zuverlässigkeit-und-verfügbarkeit).
- **Typwissen kommt über die Konfiguration.** `PreprocessingService` ermittelt Prompt, Schema der Zusatzfelder und das Flag `needs_current_date_context` (die Typen `diary` und `todo` erhalten das aktuelle Datum, um relative Datumsangaben aufzulösen) aus `config/herold.php` — keine Typ-Fallunterscheidungen in der Pipeline ([§ 8.2](A08-querschnittliche-konzepte.md#82-typgesteuerte-konfiguration)).
- **Fehler sind Daten.** Jedes `Throwable` wird genau einmal abgefangen, mit der Notiz-ID protokolliert (über den schwärzenden Kanal, [§ 8.7](A08-querschnittliche-konzepte.md#87-logging)) und als `status = error` + `error_message` festgehalten; Audio und Transkript bleiben erhalten. Die Fehlersemantik im Detail: [§ 8.6](A08-querschnittliche-konzepte.md#86-fehlerbehandlung).

## 6.3 Versand an GitHub

![Laufzeit — Versand (UC-08)](diagrams-png/a06-send.png)

*Quelle: [`diagrams/a06-send.plantuml`](diagrams/a06-send.plantuml).*

Bemerkenswerte Aspekte:

- **Geschützter Eintritt.** `send` lässt nur `status = processed` zu; alles andere wird mit einer Inline-Fehlermeldung abgewiesen. Damit ist ein doppelter Versand einer Notiz, die bereits im Status `sent` ist, weder über die Oberfläche noch über einen wiederholt eingespielten Request möglich.
- **Erst bereinigen, dann übertragen.** `IssueContentSanitizer::sanitizeAndWrap` erzeugt den ausgehenden Body unmittelbar vor dem API-Aufruf: Markup wird neutralisiert, der vom Anwender stammende Inhalt und der generierte Abschnitt `## Metadata` werden durch horizontale Linien optisch voneinander abgegrenzt ([NFR-15b-04](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen)). Das persistierte `processed_body` bleibt unverändert; nur das versendete Artefakt wird umgeformt.
- **Genau ein Label.** Das `github_label` des Typs aus `config/herold.php` ist das einzige angehängte Label — jede weitere Triage findet nachgelagert statt ([S1.5](../spec/S1-nachbarsysteme.md#s15-nb-04--github-issues-api)).
- **Ein Fehler mitten im Aufruf speichert nichts Spekulatives.** Bei jedem `Throwable` wechselt die Notiz ohne Issue-Referenz auf `status = error`; Herold nimmt nie an, dass das Issue angelegt wurde. Der Wiederholungspfad führt zuerst über *Process* (das die Notiz auf `processed` zurücksetzt), dann über *Send* — eine Folge der Eintrittsprüfung, dokumentiert als Teil des Fehlerkonzepts ([§ 8.6](A08-querschnittliche-konzepte.md#86-fehlerbehandlung)).

## 6.4 Anmeldung mit integrierter TOTP-Einrichtung

![Laufzeit — Anmeldung (UC-01/UC-02)](diagrams-png/a06-sign-in.png)

*Quelle: [`diagrams/a06-sign-in.plantuml`](diagrams/a06-sign-in.plantuml).*

Bemerkenswerte Aspekte:

- **Ein Controller, drei Schritte, eine Session.** `showLogin` leitet den aktuellen Schritt (`key` → `totp_setup` → `totp`) aus Session-Flags und dem Einrichtungsstand des Benutzers ab; der Zwischenerfolg des ersten Faktors wird als `auth.key_verified` in der Session gehalten, nie als halb authentifizierte Anmeldung.
- **Die Einrichtung erfolgt verzögert und integriert.** Die erste erfolgreiche Schlüsselprüfung erzeugt automatisch ein TOTP-Geheimnis (160 Bit Zufall, Base32) und führt den Anwender durch die Übernahme der Provisioning-URI und die Bestätigung eines Codes, bevor überhaupt eine Session ausgestellt wird — [UC-02](../spec/F2-anwendungsfaelle.md#uc-02--zweiten-faktor-einrichten) als integrierter Zweig von [UC-01](../spec/F2-anwendungsfaelle.md#uc-01--anmelden), genau wie spezifiziert.
- **Die Session bestätigt beide Faktoren.** `Auth::login` wird erst ausgelöst, wenn der zweite Faktor geprüft ist; die Session-ID wird neu erzeugt und die Zwischen-Flags werden verworfen. Jede geschützte Route verlässt sich danach ausschließlich auf den Standard-Session-Guard `auth` ([§ 8.4](A08-querschnittliche-konzepte.md#84-authentifizierung-und-session)).
- **Die Einrichtung kann einen bestätigten zweiten Faktor nicht ersetzen.** `verifyKey` erzeugt ein TOTP-Geheimnis nur, solange `totp_confirmed_at` nicht gesetzt ist, und der Einrichtungs-Endpunkt leitet zurück auf `/login`, sobald es gesetzt ist; der API-Schlüssel allein kann für einen Anwender mit eingerichtetem zweitem Faktor also nie ein neues TOTP-Geheimnis erzeugen oder bestätigen.
- **Jeder TOTP-Code ist nur einmal verwendbar.** Beide Code-Endpunkte belegen den getroffenen Zeitschritt per bedingtem Update in `users.totp_last_counter`; ein Code, dessen Schritt nicht über dem gespeicherten liegt, scheitert wie ein falscher Code ([NFR-15a-01](../spec/N1-nichtfunktional.md#15a-zugriffsanforderungen), RFC 6238 § 5.2).
- **Ratenbegrenzungen liegen vor den Prüfungen der Zugangsdaten.** `throttle:5,1` schützt beide Faktor-Endpunkte und den Einrichtungs-Endpunkt; Fehlversuche werden mit Quell-IP protokolliert ([NFR-15a-02](../spec/N1-nichtfunktional.md#15a-zugriffsanforderungen), [N2.6](../spec/N2-querschnittskonzepte.md#n26-logging)).

## 6.5 Zugang wiederherstellen

![Laufzeit — Wiederherstellung (UC-03)](diagrams-png/a06-recovery.png)

*Quelle: [`diagrams/a06-recovery.plantuml`](diagrams/a06-recovery.plantuml).*

Bemerkenswerte Aspekte:

- **Der Out-of-Band-Kanal ist eine Datei.** Der Anwender legt `.herold-recovery` (Inhalt: ein selbst gewähltes Geheimnis) per FTP in `storage/app/private/` ab; der Änderungszeitpunkt der Datei ist das `placedAt` aus [D1.1](../spec/D1-datenmodell.md#recoverytoken) und setzt die TTL von 60 Minuten aus [NFR-15a-04](../spec/N1-nichtfunktional.md#15a-zugriffsanforderungen) durch.
- **Einheitliche Ablehnung.** Fehlende Datei, abgelaufene Datei und nicht passendes Geheimnis führen alle zum selben `404`; der unterscheidende Grund steht nur im (geschwärzten) Log, zusammen mit der Quell-IP. `throttle:5,60` begrenzt die Versuche.
- **Die Einlösung ist in ihrer Wirkung atomar.** Bei Übereinstimmung löscht ein einziger Codepfad die Token-Datei, rotiert den API-Schlüssel (`api_key_hash` ← SHA-256 eines frischen 64-stelligen Zufallswerts), leert `totp_secret` und `totp_confirmed_at` und zeigt den neuen Schlüssel genau einmal an — ersetzen, nie offenlegen ([N2.8](../spec/N2-querschnittskonzepte.md#n28-umgang-mit-geheimnissen)).
- **Die Wiederherstellung authentifiziert nicht.** Wie in der Nachbedingung von [UC-03](../spec/F2-anwendungsfaelle.md#uc-03--zugang-wiederherstellen) spezifiziert, endet der Ablauf ohne Session: Der Anwender fährt mit einer normalen Anmeldung mit dem neuen Schlüssel fort, die die TOTP-Einrichtung erneut integriert auslöst.
