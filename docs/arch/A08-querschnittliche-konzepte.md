# 8 Querschnittliche Konzepte

Dieses Kapitel dokumentiert die Konzepte, die mehrere Bausteine übergreifen. Die *Strategien* sind implementierungsfrei auf Spezifikationsebene in [`N2 — Querschnittskonzepte`](../spec/N2-querschnittskonzepte.md) festgelegt; jeder Abschnitt hier hält fest, wie die Strategie **im Code umgesetzt** ist — Klassen, Konfigurationsschlüssel, Algorithmen — und benennt Abweichungen dort, wo die Implementierung von der Spezifikation abweicht (zusammengefasst als technische Schuld [D-07](A11-risiken-und-technische-schulden.md#112-technische-schulden)). Die Abschnitte 8.1 und 8.9–8.11 haben kein Gegenstück in N2; sie sind architektureigene Konzepte (Persistenzabbildung, Audioverarbeitung, UI-Struktur, Entwicklung und Test), verankert in den Spezifikationsbausteinen, die die Tabelle unten nennt. Wo ein Konzept auf einem Laravel-Mechanismus aufbaut, verlinkt der Mechanismus auf die Framework-Dokumentation der eingesetzten Version — [13.x](https://laravel.com/docs/13.x), passend zu `laravel/framework` v13.4 in `composer.lock`.

| § | Konzept | Spezifikationsstrategie |
|---|---------|---------------|
| [8.1](#81-domänenmodell-und-persistenz) | Domänenmodell und Persistenz | [D1](../spec/D1-datenmodell.md), [D2](../spec/D2-datentypen.md) |
| [8.2](#82-typgesteuerte-konfiguration) | Typgesteuerte Konfiguration | [N2.2](../spec/N2-querschnittskonzepte.md#n22-typgesteuerte-konfiguration) |
| [8.3](#83-validierung) | Validierung | [N2.3](../spec/N2-querschnittskonzepte.md#n23-validierung) |
| [8.3.1](#831-rezepte-je-grenze) | ↳ Rezepte je Grenze | |
| [8.4](#84-authentifizierung-und-session) | Authentifizierung und Session | [N2.4](../spec/N2-querschnittskonzepte.md#n24-authentifizierung-und-session) |
| [8.4.1](#841-rundgang--der-zwei-faktor-handshake) | ↳ Rundgang — der Zwei-Faktor-Handshake | |
| [8.5](#85-inhaltsbereinigung) | Inhaltsbereinigung | [N2.7](../spec/N2-querschnittskonzepte.md#n27-inhaltsbereinigung) |
| [8.5.1](#851-rundgang--die-schranke-im-code) | ↳ Rundgang — die Schranke im Code | |
| [8.6](#86-fehlerbehandlung) | Fehlerbehandlung | [N2.5](../spec/N2-querschnittskonzepte.md#n25-fehlerbehandlung) |
| [8.6.1](#861-rundgang--eine-wiederholbare-pipeline-aktion) | ↳ Rundgang — eine wiederholbare Pipeline-Aktion | |
| [8.7](#87-logging) | Logging | [N2.6](../spec/N2-querschnittskonzepte.md#n26-logging) |
| [8.7.1](#871-rundgang--schwärzung-die-aufrufstellen-nicht-umgehen-können) | ↳ Rundgang — Schwärzung, die Aufrufstellen nicht umgehen können | |
| [8.8](#88-umgang-mit-geheimnissen) | Umgang mit Geheimnissen | [N2.8](../spec/N2-querschnittskonzepte.md#n28-umgang-mit-geheimnissen) |
| [8.8.1](#881-rundgang--die-vier-schutzmechanismen-für-ein-geheimnis) | ↳ Rundgang — die vier Schutzmechanismen für ein Geheimnis | |
| [8.9](#89-audioaufnahme-und--speicherung) | Audioaufnahme und -speicherung | [NFR-13a-01](../spec/N1-nichtfunktional.md#13a-erwartete-physische-umgebung), [NFR-15a-03](../spec/N1-nichtfunktional.md#15a-zugriffsanforderungen), [S3.3](../spec/S3-inbetriebnahme.md#s33-persistente-zustandsbereiche) |
| [8.10](#810-ui-architektur) | UI-Architektur | [B1](../spec/B1-dialogspezifikation.md), [NFR-10a-01](../spec/N1-nichtfunktional.md#10a-anforderungen-an-das-erscheinungsbild) |
| [8.11](#811-entwicklungs--und-testkonzept) | Entwicklungs- und Testkonzept | [S3.4](../spec/S3-inbetriebnahme.md#s34-erstinbetriebnahme) Schritt 6, [S3.5](../spec/S3-inbetriebnahme.md#s35-laufende-releases) Schritt 4 (manueller Smoke-Test) |

---

## 8.1 Domänenmodell und Persistenz

Das physische Schema ist die SQLite-Umsetzung des D1-Informationsmodells:

![Herold — relationales Datenmodell (SQLite)](diagrams-png/relational-datamodel.png)

*Quelle: [`diagrams/relational-datamodel.plantuml`](diagrams/relational-datamodel.plantuml). Wird bei jeder Schemaänderung nachgezogen ([CONV-06](A02-randbedingungen.md#23-konventionen)).*

**Abbildung der Tabellen auf D1.**

| D1-Entität | Physische Umsetzung |
|-----------|----------------------|
| [`VoiceNote`](../spec/D1-datenmodell.md#voicenote) | Tabelle `voice_notes`; Model `App\Models\VoiceNote` mit [`HasUlids`](https://laravel.com/docs/13.x/eloquent#uuid-and-ulid-keys) — der ULID-Primärschlüssel liefert den zeitlich sortierbaren `Identifier` aus [D2.2](../spec/D2-datentypen.md#d22-identifier) (die Sortierung nach Aktualität in UC-09 ist `latest()` auf `created_at`). `metadata` ist eine JSON-Spalte mit Cast auf `array` und enthält den Slot-Datensatz des jeweiligen Typs in snake_case (`youtube_url`, `entry_date`, `vault`, `deadline`). `status` ist eine String-Spalte mit Cast auf das Backed Enum `App\Enums\NoteStatus`. |
| [`Operator`](../spec/D1-datenmodell.md#operator) | Tabelle `users`; Model `App\Models\User`. Herold-spezifische Spalten `api_key_hash` (SHA-256 hex), `totp_secret` (Laravel-[`encrypted`-Cast](https://laravel.com/docs/13.x/eloquent-mutators#encrypted-casting) — im Ruhezustand nur Chiffretext), `totp_confirmed_at`. Die Regel der einzigen Instanz ([CON-3a-04](../spec/P1-randbedingungen.md#con-3a-04-einzelbenutzersystem)) wird doppelt durchgesetzt: im Code über `User::sole()` und in der Datenbank über den SQLite-Trigger `enforce_users_singleton` (`BEFORE INSERT … RAISE(ABORT)`), sodass selbst rohes SQL keinen zweiten Anwender anlegen kann. |
| [`RecoveryToken`](../spec/D1-datenmodell.md#recoverytoken) | Bewusst **keine** Tabelle: die Datei `.herold-recovery` auf der Disk `local`. `token` = Dateiinhalt, `placedAt` = mtime der Datei ([§ 6.5](A06-laufzeitsicht.md#65-zugang-wiederherstellen)). |
| [`GitHubIssue` / `GitHubRepository`](../spec/D1-datenmodell.md#d12-ticket-daten) | Nicht persistiert — gehört GitHub. Herold speichert nur die Rückverweise `github_issue_number` und `github_issue_url` in `voice_notes`. Die Repository-Koordinaten stammen aus der Konfiguration, nicht aus den Daten. |

**Framework-Überbleibsel.** `users.password` (enthält den bcrypt-Hash eines zufälligen, verworfenen 64-stelligen Werts — gesetzt durch die Seed-Migration und bei älteren Installationen durch `rotate_seeded_admin_password` rotiert), `remember_token`, `email_verified_at` sowie die Standardtabellen `password_reset_tokens`, `cache*`, `jobs*` existieren als Laravel-Grundgerüst, nehmen aber an keinem Herold-Ablauf teil (technische Schuld [D-02](A11-risiken-und-technische-schulden.md#112-technische-schulden)). Sessions sind dagegen vollwertig im Einsatz: Die Tabelle `sessions` trägt den Session-Guard aus § 8.4.

**[Migrationen](https://laravel.com/docs/13.x/migrations#running-migrations)** laufen Out-of-Band (`php artisan migrate --force`) — in der Entwicklung automatisch beim Containerstart, in der Produktion manuell per SSH ([§ 7.1.2](A07-verteilungssicht.md#712-entwicklung--docker-compose), [ORG-06](A02-randbedingungen.md#22-organisatorische-randbedingungen)). Der initiale Migrationssatz *legt* außerdem die Singleton-Zeile des Anwenders aus `HEROLD_API_KEY` *an* ([S3.4](../spec/S3-inbetriebnahme.md#s34-erstinbetriebnahme) Schritt 5).

## 8.2 Typgesteuerte Konfiguration

Die zentrale Auflösungsstelle aus [N2.2](../spec/N2-querschnittskonzepte.md#n22-typgesteuerte-konfiguration) ist **`config/herold.php`**, Schlüssel `types`. Ein Eintrag je `MessageTypeDT`-Wert:

```php
'todo' => [
    'label' => '…', 'icon' => 'mdi-…',          // display attributes (browser-safe)
    'github_label' => 'type:todo',               // dispatch label
    'needs_current_date_context' => true,        // inject current date into the prompt
    'extra_fields' => [                          // D2.7 slot inventory
        ['name' => 'deadline', 'type' => 'date', 'required' => false, 'label' => '…'],
    ],
    'preprocessing_prompt' => '…',               // server-only (NFR-15b-02)
],
```

Verwender und ihre Zugriffswege:

| Verwender | Nutzt |
|----------|------|
| `MessageTypeRegistry` | Browser-sichere Projektion: `all()` entfernt `preprocessing_prompt` und `needs_current_date_context`, bevor Typen in Inertia-Props oder `GET /types` gelangen. |
| `StoreVoiceNoteRequest` / `VoiceNoteController::update` | `type` wird gegen `array_keys(config('herold.types'))` validiert; die `extra_fields` des jeweiligen Typs werden zu Validierungsregeln (`url` → `url`, `date` → `date_format:Y-m-d`, sonst `string`). |
| `PreprocessingService` | `preprocessing_prompt`, `extra_fields` (Extraktionsschema), `needs_current_date_context`. |
| `IssueContentSanitizer` | `extra_fields`-Labels für den Abschnitt `## Metadata`. |
| `VoiceNoteController::send` | `github_label` → das einzige Label des Issues. |

Kein Verwender kodiert einen Typnamen fest.

> **Rezept — neuen Nachrichtentyp hinzufügen.** Unter `types` in `config/herold.php` einen Eintrag mit den oben gezeigten Schlüsseln ergänzen — sonst nichts. Jeder Verwender aus der Tabelle löst den neuen Typ zur Laufzeit auf: Er erscheint in der Aufnahme-UI (Inertia-Props / `GET /types`), sein Schlüssel und seine Slots werden validiert ([§ 8.3](#83-validierung)), `PreprocessingService` verwendet seinen Prompt, und der Versand setzt sein `github_label`. `TypeExtensionTest::test_new_type_can_be_added_via_config` prüft genau diesen Weg mit einem Typ, der nur in der Konfiguration existiert.

**Hinweis zur Schichtung:** Die Spezifikation teilt die Typdefinition in einen Katalog auf Code-Ebene ([D2.4](../spec/D2-datentypen.md#d24-messagetypedt)) und Bindungen auf Host-Ebene ([NFR-14a-01](../spec/N1-nichtfunktional.md#14a-wartungsanforderungen)); die Implementierung legt beide Schichten in der Konfigurationsdatei zusammen — der Katalog *ist* die Menge der Konfigurationsschlüssel. Das erfüllt das Abnahmekriterium (Bindungen ohne Codeänderung änderbar), macht die „geschlossene Menge“ aber zu einer Konvention zwischen Spezifikation und Konfiguration statt zu einem PHP-Enum.

## 8.3 Validierung

Umsetzung von [N2.3](../spec/N2-querschnittskonzepte.md#n23-validierung) — streng, schemagesteuert und geschichtet entlang jeder Grenze, über die Daten in das System gelangen. **Der Server ist die einzige Instanz**: Was der Browser prüft, dient nur dem Komfort und wird serverseitig erneut durchgesetzt.

| Grenze | Validator | Regeln | Bei Fehler |
|----------|-----------|-------|------------|
| **Browser (Komfort)** | `Recording/Create.vue` | Vuetify-`:rules` markieren Pflicht-Metadaten-Slots inline; die Computed Property `canSave` hält *Save* deaktiviert, bis ein Audio-Blob existiert und jeder Pflicht-Slot gefüllt ist; Datums-Slots werden über einen Picker befüllt (schreibgeschütztes Textfeld), sodass sich kein fehlerhaftes Datum eintippen lässt; Text- und URL-Slots zeigen einen Zeichenzähler, gespeist aus den Page-Props `maxTextSlotLength` / `maxUrlSlotLength` (`MessageTypeRegistry::MAX_TEXT_SLOT_LENGTH` / `MAX_URL_SLOT_LENGTH`). | Inline-Hinweis am Feld / deaktivierter Button. Nie maßgeblich. |
| **Anwendereingabe — Aufnahme** | `StoreVoiceNoteRequest` (`POST /notes`), ein [Form Request](https://laravel.com/docs/13.x/validation#form-request-validation) | `audio`: Pflicht, `file`, `mimetypes:audio/webm,video/webm,audio/ogg,audio/mp4`, max. 25 600 KB (= die 25 MB aus [NFR-15a-03](../spec/N1-nichtfunktional.md#15a-zugriffsanforderungen)); `type`: `Rule::in` über die konfigurierten Typschlüssel; Regeln je Slot, von `MessageTypeRegistry::metadataRules` aus den `extra_fields` des Typs abgeleitet (`url` → `url` + max. 2 048, `date` → `date_format:Y-m-d`, sonst `string` + max. 255; `required`-Flag wird berücksichtigt). `validated()` schneidet `metadata` zusätzlich mit den deklarierten Slot-Namen — unbekannte Schlüssel fallen weg, sodass nichts Undeklariertes je in die JSON-Spalte gelangt. | 422-Feldfehler; `audio`/`type` in einem Alert unter dem Recorder, `metadata.<slot>` inline am Feld des Slots; nichts wird persistiert. |
| **Anwendereingabe — Bearbeitung** | `VoiceNoteController::update` (`PUT /notes/{note}`) | Freitextregeln für `transcript` (max. 500 000), `processed_title` (max. `GitHubService::MAX_TITLE_LENGTH` = 255), `processed_body` (max. `GitHubService::MAX_BODY_LENGTH` = 65 536 — die Issue-Body-Grenze von GitHub); dieselbe Ableitung über `metadataRules` / `slotNames` und derselbe Schnittmengenfilter auf die Schlüssel, ausgewertet gegen den *gebundenen* Typ der Notiz. Die Felder des Bearbeitungsformulars zeigen diese Fehler inline an. | 422, wie oben. |
| **Versand — zusammengesetzter Issue-Body** | `VoiceNoteController::send` (`POST /notes/{note}/send`) | Der bereinigte, um Metadaten ergänzte Body (`IssueContentSanitizer::sanitizeAndWrap`) wird vor jedem GitHub-Aufruf gegen `GitHubService::MAX_BODY_LENGTH` längengeprüft — das deckt auch KI-generierte Bodys ab, die nie die Bearbeitungsgrenze passiert haben. | Feldfehler an `processed_body`; kein externer Aufruf, die Notiz bleibt `processed`. |
| **Anwendereingabe — Authentifizierung** | `AuthController`, `TotpService` | Der TOTP-Code wird zuerst formal geprüft (`digits:` + `TotpService::DIGITS` = 6); API-Schlüssel, TOTP-Code und Wiederherstellungsgeheimnis werden anschließend als Zugangsdaten verifiziert (`hash_equals`; der TOTP-Code durch `TotpService::verify` innerhalb des Drift-Fensters aus RFC 6238) — siehe [§ 8.4](#84-authentifizierung-und-session). | Einheitliche Ablehnung (Fehler-Flash / 404), gedrosselt, mit Quell-IP geloggt. |
| **Maschineneingabe — KI-Antworten** | `AIService`, `PreprocessingService` | Nicht-2xx-Antworten beider OpenAI-Endpunkte lösen eine Exception aus; `chat()` validiert die zurückgegebene Nutzlast strukturell — sie muss zu einem JSON-Objekt mit `title` **und** `body` dekodieren; `PreprocessingService` weist Notizen zurück, deren `type` keinen Konfigurationseintrag hat, kürzt den generierten `title` auf `GitHubService::MAX_TITLE_LENGTH` (255) und übernimmt einen extrahierten Slot-Wert nur, wenn er die `metadataRules` des Slots besteht — ungültige Werte werden verworfen, ein vorhandener Wert des Anwenders bleibt erhalten. | `RuntimeException` → der Pfad aus [§ 8.6](#86-fehlerbehandlung) (`status = error`, Eingaben bleiben erhalten). |
| **Konfiguration** | Adapter-Konstruktoren | `AIService` / `GitHubService` scheitern früh, wenn ihr API-Schlüssel bzw. Token nicht gesetzt ist — siehe [§ 8.8](#88-umgang-mit-geheimnissen). | `RuntimeException` vor jedem externen Aufruf. |

[Ratenbegrenzungen](https://laravel.com/docs/13.x/routing#rate-limiting) ergänzen die Validierung an denselben Grenzen: `throttle:10,60` bei der Aufnahme (Abweichung von den 20/h der Spezifikation — [D-07](A11-risiken-und-technische-schulden.md#112-technische-schulden)(c)), `throttle:5,1` bei beiden Anmeldefaktoren, `throttle:5,60` bei der Wiederherstellung. Validierungsablehnungen berühren `status`/`error_message` nie ([§ 8.6](#86-fehlerbehandlung)).

### 8.3.1 Rezepte je Grenze

Jede Zeile der Tabelle oben hat genau eine kanonische Form in der Codebasis. Die folgenden Ausschnitte sind gekürzt aus den genannten Dateien übernommen und dienen als Vorlage, wenn eine Grenze dieser Art hinzukommt.

**Browser (Komfort).** Eine deklarative Vuetify-Regel für den sichtbaren Hinweis, dazu eine `canSave`-Prüfung, die dasselbe Prädikat für den Absende-Button spiegelt. Das Regel-Array wird aus der Typprojektion abgeleitet, nie je Feld fest kodiert (`resources/js/Pages/Recording/Create.vue`):

```vue
<v-text-field :rules="field.required ? [rules.required] : []" />
```

```ts
const rules = { required: (v: string) => !!v || 'This field is required' }

const canSave = computed(() => {
  if (!audioBlob.value) return false
  for (const field of currentExtraFields.value) {
    if (field.required && !extraFieldValues.value[field.name]) return false
  }
  return true
})
```

All das wird serverseitig wiederholt; eine Browser-Prüfung kann gelockert oder entfernt werden, ohne das System zu schwächen.

**Anwendereingabe — Aufnahme.** Ein [Form Request](https://laravel.com/docs/13.x/validation#form-request-validation) aus zwei Teilen: statische Regeln für die festen Felder, dynamische Regeln aus den `extra_fields` des Typs, sowie ein überschriebenes `validated()`, das undeklarierte `metadata`-Schlüssel verwirft (`app/Http/Requests/StoreVoiceNoteRequest.php`). Die Ableitung je Slot liegt an einer einzigen Stelle, `MessageTypeRegistry::metadataRules`, gemeinsam genutzt von Aufnahme und Bearbeitung:

```php
public function metadataRules(string $type): array
{
    $rules = [];

    foreach ($this->get($type)['extra_fields'] ?? [] as $field) {
        $rules["metadata.{$field['name']}"] = [
            $field['required'] ? 'required' : 'nullable',
            ...match ($field['type']) {
                'url' => ['url', 'max:'.self::MAX_URL_SLOT_LENGTH],      // 2 048
                'date' => ['date_format:Y-m-d'],
                default => ['string', 'max:'.self::MAX_TEXT_SLOT_LENGTH], // 255
            },
        ];
    }

    return $rules;
}
```

```php
public function rules(): array
{
    $rules = [
        'audio' => ['required', 'file', 'max:25600', 'mimetypes:audio/webm,video/webm,audio/ogg,audio/mp4'],
        'type' => ['required', 'string', Rule::in(array_keys(config('herold.types', [])))],
        'metadata' => ['nullable', 'array'],
    ];

    return $rules + $this->typeRegistry()->metadataRules((string) $this->input('type'));
}

public function validated($key = null, $default = null): mixed
{
    $validated = parent::validated($key, $default);
    // … intersect $validated['metadata'] with slotNames($validated['type']) (allow-list) …
    return $validated;
}
```

Zwei Invarianten machen dies zur Vorlage: Die Regeln sind *aus der Konfiguration abgeleitet*, und die Allow-List-Schnittmenge wird **nach** der Validierung angewendet, sodass ein undeklarierter Schlüssel, der zufällig seine Regeln besteht, trotzdem nie die JSON-Spalte erreicht.

**Anwendereingabe — Bearbeitung.** Dieselbe Ableitung, aber gegen den *gebundenen* Typ der Notiz statt gegen einen übermittelten — der Typ ist nach der Aufnahme unveränderlich und darf nicht erneut aus der Request-Eingabe abgeleitet werden (`VoiceNoteController::update`):

```php
$rules = [
    'transcript' => 'nullable|string|max:500000',
    'processed_title' => 'nullable|string|max:'.GitHubService::MAX_TITLE_LENGTH,
    'processed_body' => 'nullable|string|max:'.GitHubService::MAX_BODY_LENGTH,
    'metadata' => 'nullable|array',
];

$rules += $this->typeRegistry->metadataRules($note->type);
$allowedKeys = $this->typeRegistry->slotNames($note->type);

$validated = $request->validate($rules);
$validated['metadata'] = array_intersect_key($validated['metadata'] ?? [], array_flip($allowedKeys)) ?: null;
```

Der Body-Zähler des Bearbeitungsformulars bezieht sein Maximum aus der Page-Prop `maxBodyLength` (`GitHubService::MAX_BODY_LENGTH`), sodass Browser-Hinweis und Server-Grenze nicht auseinanderlaufen können.

**Anwendereingabe — Authentifizierung.** Die Formvalidierung (`required|string`) ist nur der Vorfilter; die eigentliche Prüfung ist ein Vergleich der Zugangsdaten in konstanter Zeit, und der Fehlerpfad ist *einheitlich, geloggt und nicht aussagekräftig* — dieselbe Meldung, unabhängig davon, welcher Teil falsch war (`AuthController::verifyKey`):

```php
$request->validate(['api_key' => 'required|string']);

if (! hash_equals($user->api_key_hash, hash('sha256', $request->input('api_key')))) {
    Log::warning('Failed API key verification attempt.', ['ip' => $request->ip()]);

    return back()->withErrors(['api_key' => 'Invalid API key.']);
}
```

Niemals `==`/`===` auf ein Geheimnis anwenden, in der Antwort nie zwischen „unbekannter Benutzer“ und „falscher Schlüssel“ unterscheiden und den Versuch stets mit der Quell-IP loggen ([§ 8.7](#87-logging)). Die Wiederherstellung folgt derselben Form, führt aber jede Ablehnung auf `abort(404)` zurück.

**Maschineneingabe — KI-Antworten.** Eine externe Antwort ist nicht vertrauenswürdige Eingabe: Transportstatus *und* Struktur der Nutzlast prüfen, bevor der Wert verwendet wird, und mit einer Exception scheitern statt mit einem teilweise befüllten Model (`AIService::chat`):

```php
if ($response->failed()) {
    throw new RuntimeException("Chat completion failed: {$response->status()} — {$response->body()}");
}

$parsed = json_decode($response->json('choices.0.message.content'), true);

if (! is_array($parsed) || ! isset($parsed['title'], $parsed['body'])) {
    throw new RuntimeException('Chat response did not contain expected "title" and "body" keys.');
}

return $parsed;
```

Die ausgelöste Exception wird einmal je Pipeline-Aktion abgefangen und in `status = error` mit erhaltenen Eingaben übersetzt ([§ 8.6](#86-fehlerbehandlung)) — der Validator an der Grenze schreibt selbst nie Zustand.

**Konfiguration.** Adapter validieren ihre eigene Konfiguration im Konstruktor, sodass ein fehlkonfiguriertes Deployment vor dem ersten ausgehenden Aufruf scheitert statt mitten in der Pipeline (`GitHubService::__construct`, ebenso `AIService`):

```php
$config = config('herold.github');

$this->token = $config['token'] ?? throw new RuntimeException('GitHub token is not configured.');
$this->owner = $config['owner'] ?? throw new RuntimeException('GitHub owner is not configured.');
$this->repo  = $config['repo']  ?? throw new RuntimeException('GitHub repo is not configured.');
```

Die Meldung nennt den fehlenden Schlüssel, aber nie den Wert ([§ 8.8](#88-umgang-mit-geheimnissen)).

> **Rezept — validierten Metadaten-Slot hinzufügen.** Einen Eintrag an die `extra_fields` des Typs in `config/herold.php` anhängen:
>
> ```php
> ['name' => 'deadline', 'type' => 'date', 'required' => false, 'label' => 'Deadline'],
> ```
>
> Dieser eine Eintrag steuert jede Schicht der Tabelle oben: das gerenderte Formularelement samt clientseitiger Pflichtregel (`Recording/Create.vue` baut das Formular aus der browser-sicheren Typprojektion), die Serverregeln bei Aufnahme **und** Bearbeitung, den Schnittmengenfilter auf die Schlüssel, das Extraktionsschema (`PreprocessingService` übernimmt einen von der KI extrahierten Wert gleichen Namens in `metadata`) und die beschriftete Zeile im Abschnitt `## Metadata` des Issues ([§ 8.5](#85-inhaltsbereinigung)). Keine andere Datei ändert sich.

## 8.4 Authentifizierung und Session

Umsetzung von [N2.4](../spec/N2-querschnittskonzepte.md#n24-authentifizierung-und-session): Der Ablauf ist in `AuthController` gebündelt ([§ 6.4](A06-laufzeitsicht.md#64-anmeldung-mit-integrierter-totp-einrichtung)), der TOTP-Algorithmus in `App\Services\TotpService` ([§ 5.2.3](A05-bausteinsicht.md#523-whitebox-fachdienste)):

- **Faktor 1 — API-Schlüssel.** Wird an `POST /login/key` übergeben, mit SHA-256 gehasht und per `hash_equals` mit `users.api_key_hash` verglichen. Der Erfolg wird als Session-Flag `auth.key_verified` festgehalten — noch keine Anmeldung.
- **Faktor 2 — TOTP.** Selbst implementiertes RFC 6238/4226 in `TotpService` ([ADR-010](A09-architekturentscheidungen.md#adr-010-selbst-implementiertes-totp-statt-einer-bibliothek)), ohne Bibliothek: 160-Bit-Geheimnis, eigener Base32-Codec, HMAC-SHA1 mit dynamischer Kürzung auf 6 Ziffern, 30-s-Schritte, Drift-Fenster von ±1 Schritt, Vergleich per `hash_equals`, Einmal-Codes (`users.totp_last_counter`, RFC 6238 § 5.2). Die Einrichtung erfolgt inline bei der ersten Anmeldung (Geheimnis wird nach Faktor 1 automatisch erzeugt; die `otpauth://`-Provisioning-URI wird clientseitig über das Paket `qrcode` als QR-Code dargestellt; ein bestätigter Code setzt `totp_confirmed_at`). Der Controller erhält den Service per Method Injection und enthält selbst keine TOTP-Logik; `TotpServiceTest` legt den Algorithmus auf die SHA-1-Testvektoren aus RFC 6238 Anhang B fest.
- **Session als Schranke.** Erst nach Faktor 2 läuft `Auth::login()`, gefolgt von der [Neuerzeugung der Session-ID](https://laravel.com/docs/13.x/session#regenerating-the-session-id) und dem Entfernen der Zwischen-Flags. Jede geschützte Route liegt hinter der Standard-Session-[`auth`-Middleware](https://laravel.com/docs/13.x/authentication#protecting-routes) — die einzige Schranke; Prüfungen je Anwendungsfall gibt es nicht. `POST /logout` invalidiert die Session ([UC-04](../spec/F2-anwendungsfaelle.md#uc-04--abmelden)).
- **Defence-in-Depth an der Außenkante.** Middleware `SecurityHeaders` auf der gesamten `web`-Gruppe: `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy: camera=(), microphone=(self)`.
- **Wiederherstellung** ersetzt beide Faktoren über das Out-of-Band-Datei-Token ([§ 6.5](A06-laufzeitsicht.md#65-zugang-wiederherstellen)); alle Ablehnungsgründe münden in ein einheitliches 404 ([NFR-15a-04](../spec/N1-nichtfunktional.md#15a-zugriffsanforderungen)).
- **Autorisierung ist bewusst trivial**: ein Anwender, eine Rolle, voller Zugriff ([N2.9](../spec/N2-querschnittskonzepte.md#n29-außerhalb-des-umfangs-von-n2)).

### 8.4.1 Rundgang — der Zwei-Faktor-Handshake

**Schritt 1 — ein gültiger API-Schlüssel führt den Anmeldeablauf weiter, meldet den Anwender aber nicht an.** Nach dem Vergleich des Schlüssels in konstanter Zeit ([§ 8.3.1](#831-rezepte-je-grenze)) legt `AuthController::verifyKey` zwei temporäre Werte in der Session ab:

```php
$request->session()->put('auth.key_verified', true);
$request->session()->put('auth.user_id', $user->id);
```

Diese Werte halten fest, dass Faktor 1 erfolgreich war, und identifizieren den Anwender für den nächsten Schritt. Laravel betrachtet die Session weiterhin als nicht authentifiziert, geschützte Routen bleiben also unerreichbar. Die Werte erlauben dem Anwender lediglich, mit der TOTP-Einrichtung oder -Prüfung fortzufahren.

**Schritt 2 — ein TOTP-Code wird nur nach dem API-Schlüssel akzeptiert.** Beide Endpunkte, die einen TOTP-Code entgegennehmen — `verifyTotp` für einen wiederkehrenden Anwender und `confirmTotp` für die erstmalige Einrichtung — prüfen zuerst die temporären Session-Werte aus Schritt 1:

```php
$request->validate(['totp_code' => 'required|digits:'.TotpService::DIGITS]);

if (! $request->session()->get('auth.key_verified')) {
    return redirect()->route('login');           // factor 1 not passed — no error detail
}

$user = User::findOrFail($request->session()->get('auth.user_id'));
```

Ohne `auth.key_verified` kehrt der Request zur Anmeldeseite zurück. Ein direkter Aufruf eines TOTP-Endpunkts kann den API-Schlüssel-Schritt daher nicht überspringen. Die User-ID stellt außerdem sicher, dass der Code für denselben Anwender geprüft wird, dessen API-Schlüssel akzeptiert wurde. Der Einrichtungs-Endpunkt (`confirmTotp`) kehrt zusätzlich zur Anmeldeseite zurück, sobald `totp_confirmed_at` gesetzt ist, sodass Faktor 1 allein einen bereits eingerichteten zweiten Faktor nie erneut bestätigen kann. Ein Geheimnis wird nur in `verifyKey` erzeugt, und nur solange kein TOTP bestätigt ist; es gibt keinen anderen Endpunkt, der es schreibt oder zurückgibt.

**Schritt 3 — der TOTP-Code wird gegen das aktuelle Zeitfenster geprüft.** Ein TOTP-Code wechselt alle 30 Sekunden. Um kleine Uhrabweichungen zwischen Herold und der Authenticator-App zu tolerieren, akzeptiert `TotpService::verify` den erwarteten Code für das vorherige, das aktuelle oder das nächste 30-Sekunden-Intervall. Jeder Vergleich verwendet `hash_equals`, um Timing-Lecks zu vermeiden:

```php
$key = $this->base32Decode($secret);                                // decoded once per attempt
$current = intdiv(Carbon::now()->getTimestamp(), self::PERIOD);     // the RFC 6238 time step (30 s)

for ($counter = $current - self::WINDOW; $counter <= $current + self::WINDOW; $counter++) { // ±1 step drift
    if ($lastCounter !== null && $counter <= $lastCounter) {
        continue;                                                   // already used — no replay
    }

    if (hash_equals($this->codeForCounter($key, $counter), $code)) {
        return $counter;
    }
}

return null;
```

Die Uhr wird über Carbon statt über `time()` gelesen, sodass Tests sie mit `Carbon::setTestNow()` verstellen, statt die API zu erweitern. Die öffentliche Schnittstelle besteht aus `generateSecret`, `provisioningUri` und `verify`; der Base32-Codec und `codeForCounter` sind `protected`, und die reine Test-Unterklasse `Tests\Support\TestableTotpService` macht sie zugänglich (dazu `codeAt` zum Erzeugen gültiger Codes). `codeForCounter` implementiert die zugrunde liegende Berechnung aus RFC 4226 ohne Bibliothek ([ADR-010](A09-architekturentscheidungen.md#adr-010-selbst-implementiertes-totp-statt-einer-bibliothek)): Es kodiert den Zeitzähler als acht Bytes, berechnet HMAC-SHA1 mit dem dekodierten gemeinsamen Geheimnis und leitet aus dem Ergebnis einen sechsstelligen Code ab:

```php
$hash = hash_hmac('sha1', pack('J', $counter), $key, true);     // 8-byte big-endian counter

$offset = ord($hash[19]) & 0x0F;                                // dynamic truncation
$binary = ((ord($hash[$offset]) & 0x7F) << 24)
    | ((ord($hash[$offset + 1]) & 0xFF) << 16)
    | ((ord($hash[$offset + 2]) & 0xFF) << 8)
    | (ord($hash[$offset + 3]) & 0xFF);

return str_pad((string) ($binary % 10 ** self::DIGITS), self::DIGITS, '0', STR_PAD_LEFT);
```

`verify` gibt den passenden Zeitschritt (oder `null`) zurück und überspringt jeden Schritt bis einschließlich `$lastCounter`, dem Schritt des zuletzt akzeptierten Codes. Der Controller übergibt `users.totp_last_counter` und beansprucht den zurückgegebenen Schritt anschließend atomar, sodass ein Code höchstens eine Anmeldung abschließen kann (RFC 6238 § 5.2) — selbst wenn zwei Requests mit demselben Code konkurrieren:

```php
$counter = $totp->verify($user->totp_secret, $request->input('totp_code'), $user->totp_last_counter);

if ($counter === null || ! $user->claimTotpCounter($counter)) {   // replay fails like a wrong code
    return back()->withErrors(['totp_code' => 'Invalid TOTP code.']);
}
```

`User::claimTotpCounter` ist ein bedingtes `UPDATE … WHERE totp_last_counter IS NULL OR totp_last_counter < ?` und ist nur erfolgreich, wenn es genau eine Zeile geändert hat. Die Wiederherstellung lässt die Spalte unangetastet: Zeitschritte wachsen nur, daher bleibt der Wert auch für ein neu eingerichtetes Geheimnis gültig.

Ein Prüfversuch testet daher höchstens drei Kandidaten-Codes. `POST /login/totp` (wiederkehrende Anwender) und der Einrichtungs-Endpunkt `POST /login/totp/confirm` sind jeweils auf fünf Requests pro Minute begrenzt.

**Schritt 4 — ein gültiger TOTP-Code schließt die Anmeldung ab.** Erst jetzt markiert Laravel den Anwender als authentifiziert. Der Controller ersetzt danach die Session-ID, um Session-Fixation-Angriffe zu verhindern, und entfernt die temporären Werte aus Schritt 1:

```php
Auth::login($user);
$request->session()->regenerate();
$request->session()->forget(['auth.key_verified', 'auth.user_id']);

return redirect()->intended(route('dashboard'));
```

Bei der erstmaligen Einrichtung hält `confirmTotp` zuerst `$user->update(['totp_confirmed_at' => now()])` fest; derselbe Request schließt dann die Anmeldung ab, sodass der Anwender keinen weiteren TOTP-Code eingeben muss. Die Abmeldung entfernt den Authentifizierungszustand, invalidiert alle Daten der aktuellen Session und rotiert das CSRF-Token:

```php
Auth::logout();
$request->session()->invalidate();
$request->session()->regenerateToken();
```

**Schritt 5 — die Authentifizierung wird für alle geschützten Routen zentral durchgesetzt.** Die `auth`-Middleware wird in `routes/web.php` einmal an die geschützte Routengruppe gehängt. Laravel prüft daher die Session, bevor eine Route dieser Gruppe aufgerufen wird. Controller und Anwendungsfälle wiederholen diese Prüfung nicht, sodass die Zugriffsregel leicht zu finden ist und in keinem einzelnen Controller vergessen werden kann:

```php
Route::middleware('auth')->group(function () {
    Route::post('/notes', [VoiceNoteController::class, 'store'])->middleware('throttle:10,60');
    // … every protected route …
});
```

**Schritt 6 — jede Web-Antwort erhält dieselben Browser-Sicherheits-Header.** `SecurityHeaders` ist einmal für Laravels gesamte `web`-Middleware-Gruppe registriert. Nachdem ein Controller eine Antwort erzeugt hat, ergänzt die Middleware diese Header, bevor die Antwort an den Browser geht:

```php
$response = $next($request);

$response->headers->set('X-Frame-Options', 'DENY');
$response->headers->set('X-Content-Type-Options', 'nosniff');
$response->headers->set('Referrer-Policy', 'strict-origin-when-cross-origin');
$response->headers->set('Permissions-Policy', 'camera=(), microphone=(self)');

return $response;
```

Die Header verhindern das Einbetten von Herold in einen Frame, das Raten von MIME-Typen und die unnötige Preisgabe des Referrers. Außerdem deaktivieren sie den Kamerazugriff. `microphone=(self)` erlaubt Herolds eigener Audioaufnahme-UI weiterhin die Nutzung des Mikrofons ([§ 8.9](#89-audioaufnahme-und--speicherung)).

**Nicht gesetzt: `Content-Security-Policy`.** Die obige Liste ist vollständig — es gibt keine CSP und damit keine browserseitige Rückfallebene, falls Script-Injection je möglich würde. Die aktuelle Angriffsfläche ist theoretisch (in `resources/js/` existiert kein `v-html`/`innerHTML`), die Lücke ist aber als technische Schuld [D-08](A11-risiken-und-technische-schulden.md#112-technische-schulden) erfasst, weil eine Markdown-Vorschau des rohen `processed_body` diese Einschätzung mit einem einzigen Commit ändern würde.

**Schritt 7 — die Wiederherstellung nutzt ein einmaliges Datei-Token und verrät nie, warum ein Versuch scheiterte.** Die Wiederherstellung ersetzt API-Schlüssel und TOTP-Einrichtung, muss also ohne jeden der beiden regulären Anmeldefaktoren funktionieren. `processRecovery` prüft, ob die Wiederherstellungsdatei existiert, höchstens 60 Minuten alt ist und das übermittelte Token enthält. Jeder Fehlerfall hat einen eigenen internen Log-Eintrag, der Client erhält aber stets dieselbe 404-Antwort. Ein Angreifer kann daher nicht unterscheiden, ob keine Wiederherstellung aktiv ist, das Token abgelaufen ist oder der übermittelte Wert falsch war:

```php
if (! Storage::disk('local')->exists($recoveryPath)) {
    Log::warning('Recovery attempt with no recovery file.', ['ip' => $request->ip()]);
    abort(404);
}

if (now()->timestamp - Storage::disk('local')->lastModified($recoveryPath) > 60 * 60) {
    Storage::disk('local')->delete($recoveryPath);   // expired: remove, don't just reject
    Log::warning('Recovery attempt with expired file.', ['ip' => $request->ip()]);
    abort(404);
}

if (! hash_equals(trim(Storage::disk('local')->get($recoveryPath)), trim($request->input('token')))) {
    Log::warning('Recovery attempt with invalid token.', ['ip' => $request->ip()]);
    abort(404);
}
```

Bei Erfolg wird die Token-Datei gelöscht, bevor die Zugangsdaten geändert werden; so kann das Token nicht erneut verwendet werden. Herold erzeugt einen neuen API-Schlüssel, speichert nur dessen SHA-256-Hash und löscht die TOTP-Konfiguration, sodass sie neu eingerichtet werden muss:

```php
Storage::disk('local')->delete($recoveryPath);

$newApiKey = Str::random(64);

$user->update([
    'api_key_hash' => hash('sha256', $newApiKey),
    'totp_secret' => null,                    // both factors reset: re-enrolment on next sign-in
    'totp_confirmed_at' => null,
]);

return Inertia::render('Auth/RecoverySuccess', ['apiKey' => $newApiKey]);
```

Der API-Schlüssel im Klartext wird nur in dieser Erfolgsantwort angezeigt. Die Wiederherstellung erzeugt keine authentifizierte Session; der Anwender meldet sich mit dem neuen Schlüssel erneut an und richtet TOTP während dieser Anmeldung ein.

## 8.5 Inhaltsbereinigung

Die Bereinigung ist bewusst eine **einzige, späte Schranke** im Lebenszyklus der Notiz: Auf dem Weg *hinein* wird nichts gefiltert; alles Relevante wird an dem einen Punkt gefiltert, an dem Inhalt Herold in Richtung einer Oberfläche verlässt, die andere lesen. Stufe für Stufe, wo nicht vertrauenswürdiger Inhalt eine Grenze überschreitet:

| Lebenszyklus-Stufe | Inhalt, der eine Grenze überschreitet | Beteiligung der Bereinigung |
|-----------------|-----------------------------|--------------------------|
| **Aufnahme** (→ `recorded`) | Audio-Bytes und eingegebene Metadaten-Slots kommen herein. | Keine — Eingaben werden validiert und nach Schlüsseln gefiltert ([§ 8.3](#83-validierung)), aber nicht inhaltlich gefiltert; ein Freitext-Slot darf zulässigerweise Markup enthalten. Audio ist opakes Binärmaterial: wird nie als Markup gerendert, sondern nur über die authentifizierte Streaming-Route abgespielt ([§ 8.9](#89-audioaufnahme-und--speicherung)). |
| **Verarbeitung — Transkription** | Audio geht an die Transcription API (NB-02); ein Klartext-Transkript kommt zurück. | Keine — das Transkript wird wortgetreu persistiert. Es ist Ausgangsmaterial, das der Anwender durchsehen und korrigieren können muss; Treue geht hier vor Filterung. |
| **Verarbeitung — Generierung** (→ `processed`) | Transkript, Metadaten und (je nach Typ) das aktuelle Datum gehen an die Chat Completion API (NB-03); `title`, `body` und extrahierte Slot-Werte kommen zurück. | Keine, in keiner Richtung. Die ausgehenden Schutzmaßnahmen an dieser Grenze sind anderer Art: Der System-Prompt stammt ausschließlich aus der serverseitigen Konfiguration, und die Antwort wird in den JSON-Modus gezwungen und strukturell validiert ([§ 8.3](#83-validierung)). Der zurückgegebene Inhalt ist längenbegrenzt, und seine extrahierten Slot-Werte werden gegen Regeln geprüft ([§ 8.3](#83-validierung)), ansonsten aber **roh** persistiert — siehe die Abweichung unten. |
| **Durchsicht & Bearbeitung** (`processed`) | Der Anwender bearbeitet Transkript, Titel, Body, Metadaten. | Keine — Bearbeitungen werden validiert ([§ 8.3](#83-validierung)) und roh persistiert. Der Anwender sieht bewusst das wortgetreue Zwischenergebnis durch und bearbeitet es, nicht eine gefilterte Fassung davon. |
| **Versand** (→ `sent`) | Titel, Body und Metadaten gehen an GitHub (NB-04). | **Die Schranke.** `IssueContentSanitizer::sanitizeAndWrap` bereinigt `processed_body` und jeden Metadatenwert einzeln; `processed_title` passiert unverändert (GitHub rendert Titel als literalen Text, sodass sich die unten aufgeführten Träger versteckter Anweisungen dort nicht verbergen können). |

Diese Platzierung ist sowohl sicher als auch ausreichend: Vor dem Versand verlässt Inhalt nie die authentifizierte Einzelanwender-Grenze, und Herolds eigene UI rendert ihn ausschließlich über Vue-Textinterpolation — in der Codebasis existiert kein `v-html` —, sodass Markup in einem Transkript oder generierten Body *angezeigt*, nie *ausgeführt* wird. Der Versand ist die erste Grenze, an der Inhalt Leser erreicht, die Herold nicht kontrolliert: das Markdown-Rendering von GitHub und vor allem die lokalen KI-Agenten (NB-05), die Issues als Arbeitsaufträge verarbeiten. Und weil `send` zum Versandzeitpunkt den *aktuell* persistierten Zustand der Notiz bereinigt, können Bearbeitungen die Schranke nie umgehen — was versendet wird, hat sie unmittelbar zuvor passiert.

Der algorithmische Kern der Schranke ([AF-03](../spec/F3-anwendungsfunktionen.md#af-03--markdown-bereinigung)) liegt in `IssueContentSanitizer`:

1. **Neutralisieren** — entfernt HTML-Kommentare (`<!-- … -->`, der klassische Träger versteckter Anweisungen), `<script>`-/`<style>`-Blöcke samt Inhalt, alle übrigen HTML-Tags (`strip_tags`), `javascript:`-URIs und `data:text/html`-Nutzlasten. Markdown-Struktur (Überschriften, Listen, Links, Code-Fences) bleibt unberührt.
2. **Abgrenzen** — setzt den ausgehenden Body aus dem bereinigten `processed_body` zusammen, gefolgt von einem generierten Abschnitt `## Metadata` (beschriftete, einzeln bereinigte Werte aus den `extra_fields` des Typs), die Abschnitte getrennt durch `---`-Linien — die visuelle Grenze zwischen vom Anwender stammendem Inhalt und von der Anwendung erzeugter Struktur, wie sie [NFR-15b-04](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen) fordert.
3. **Ausschließen** — weder das Transkript noch irgendwelches Prompt-Material wird je Teil des Issue-Bodys (geprüft durch `IssueSanitizationTest`, einschließlich des Falls einer injizierten Agenten-Direktive).

### 8.5.1 Rundgang — die Schranke im Code

**Schritt 1 — der Einstiegspunkt setzt zusammen, er filtert nicht.** `sanitizeAndWrap` ist die einzige öffentliche Methode; alles darunter ist privat, sodass kein Aufrufer halb bereinigte Ausgabe erhalten oder den rohen Filter mit der falschen Eingabe erreichen kann:

```php
public function sanitizeAndWrap(VoiceNote $note): string
{
    $sections = [$this->sanitize($note->processed_body ?? '')];

    if ($metadataSection = $this->buildMetadataSection($note)) {
        $sections[] = $metadataSection;
    }

    return implode("\n\n---\n\n", $sections);   // the NFR-15b-04 visual boundary
}
```

Der Trenner `---` ist nicht kosmetisch: Er ist das geforderte Begrenzungszeichen zwischen vom Anwender stammendem Inhalt und von der Anwendung erzeugter Struktur — genau das, was einem lesenden Agenten erlaubt, beides auseinanderzuhalten.

**Schritt 2 — neutralisieren, in dieser Reihenfolge.** Jeder Schritt entfernt eine Klasse von Trägern; die Reihenfolge ist wichtig, weil `strip_tags` allein einen `<script>`-Block nur *auspacken* und seinen Inhalt als Text stehen lassen würde:

```php
private function sanitize(string $content): string
{
    $content = preg_replace('/<!--.*?-->/s', '', $content);                     // 1. hidden-instruction carrier
    $content = preg_replace('/<script\b[^>]*>.*?<\/script>/is', '', $content);  // 2. tag *and* content
    $content = preg_replace('/<style\b[^>]*>.*?<\/style>/is', '', $content);    // 3. tag *and* content
    $content = strip_tags($content);                                            // 4. every remaining tag
    $content = preg_replace('/javascript\s*:/i', '', $content);                 // 5. active URI schemes
    $content = preg_replace('/data\s*:\s*text\/html/i', '', $content);

    return trim($content);
}
```

Bemerkenswert ist, was *nicht* angetastet wird: Überschriften, Listen, Links und Code-Fences sind Markdown, nicht HTML, und passieren unverändert — die Schranke darf die Lesbarkeit des Issues für die menschlichen Leser und die Agenten, für die es geschrieben ist, nicht verschlechtern.

**Schritt 3 — Metadaten werden je Wert bereinigt, nie als Block.** Die Labels stammen aus den `extra_fields` des Typs ([§ 8.2](#82-typgesteuerte-konfiguration)), und jeder Wert wird einzeln gefiltert, sodass eine in einen einzelnen Slot injizierte Direktive nicht in die umgebende Markdown-Struktur ausbrechen kann:

```php
foreach ($note->metadata as $key => $value) {
    $label = /* … lookup $field['label'] for $key in extra_fields, fall back to $key … */;

    $lines[] = "- **{$label}:** {$this->sanitize((string) $value)}";
}

return "## Metadata\n\n".implode("\n", $lines);
```

**Schritt 4 — der Aufrufer übergibt die Notiz, keinen String.** `send` reicht die *persistierte* Notiz unmittelbar vor dem externen Aufruf an den Sanitizer weiter; genau das macht die Schranke durch Bearbeitung unumgehbar (`VoiceNoteController::send`):

```php
$body = $sanitizer->sanitizeAndWrap($note);      // current persisted state, sanitised here and only here

$result = $gitHubService->createIssue($note->processed_title ?? 'Untitled Voice Note', $body, $labels);
```

Zwei Auslassungen runden das Bild ab: `$note->transcript` kommt in diesem Pfad nirgends vor (Schritt 3 des Algorithmus — *Ausschließen*), und `processed_title` wird bewusst ungefiltert durchgereicht, weil GitHub Issue-Titel als literalen Text rendert.

**Abweichung von N2.7:** Die Spezifikation sieht die Bereinigung an *jeder* Persistenz- und Versandgrenze vor; die Implementierung bereinigt nur das versendete Artefakt — `processed_body` wird nach der Generierung ([UC-06](../spec/F2-anwendungsfaelle.md#uc-06--sprachnotiz-verarbeiten)) und nach Bearbeitungen ([UC-07](../spec/F2-anwendungsfaelle.md#uc-07--generierten-inhalt-bearbeiten)) roh persistiert. Das versendete Issue ist damit vollständig abgedeckt, das persistierte Zwischenergebnis nicht ([D-07](A11-risiken-und-technische-schulden.md#112-technische-schulden)(b)).

## 8.6 Fehlerbehandlung

Umsetzung von [N2.5](../spec/N2-querschnittskonzepte.md#n25-fehlerbehandlung) — synchron, verlustfrei, vom Anwender wiederholt:

- **Ein Catch je Pipeline-Aktion.** `process` und `send` kapseln ihre Arbeit jeweils in einem einzigen `try/catch (\Throwable)`. Der Handler loggt den Fehler (Notiz-ID + Meldung, über den schwärzenden Kanal) und schreibt `status = NoteStatus::ERROR` sowie `error_message`; die UI zeigt die Meldung in der Detailansicht an.
- **Nichts geht verloren.** Audiodatei, Transkript und jeglicher generierte Inhalt überstehen einen Fehler; `process` leert `error_message` beim Eintritt und überspringt die Transkription, wenn bereits ein Transkript existiert, sodass Wiederholungen nur den fehlgeschlagenen Rest erneut ausführen.
- **Asymmetrische Wiederholung.** `process` hat keine Statusprüfung — es ist Erstlauf und Wiederholung zugleich. `send` lässt nur `status = processed` zu; nach einem fehlgeschlagenen Versand (Status `error`) führt der Anwender erneut *Process* aus (was `processed` wiederherstellt) und dann *Send*. Bei einem Fehler mitten im Aufruf wird nie eine spekulative Issue-Referenz gespeichert ([§ 6.3](A06-laufzeitsicht.md#63-versand-an-github)).
- **Hinweis zur Umsetzung.** Die Spezifikation modelliert einen Fehler als orthogonales Flag `errorMessage` bei unverändertem dreiwertigem Status ([D2.5](../spec/D2-datentypen.md#d25-notestatusdt)); die Implementierung ergänzt `error` als vierten `NoteStatus`-Fall, der dieselbe Information trägt (als eigener Zähler im Dashboard sichtbar). Für Wiederholungen semantisch gleichwertig, strukturell verschieden — [D-07](A11-risiken-und-technische-schulden.md#112-technische-schulden)(a).
- **Validierungsablehnungen sind keine Fehler**: Sie erscheinen als 422-Feldfehler und berühren `status`/`error_message` nie ([§ 8.3](#83-validierung)).

### 8.6.1 Rundgang — eine wiederholbare Pipeline-Aktion

**Schritt 1 — den vorherigen Fehler löschen, dann inkrementell arbeiten.** `process` beginnt mit dem Zurücksetzen von `error_message` und überspringt jede Stufe, deren Ergebnis bereits existiert; dadurch dient *dieselbe* Methode als Erstlauf und als Wiederholung (`VoiceNoteController::process`):

```php
try {
    $note->update(['error_message' => null]);

    if ($note->audio_path && ! $note->transcript) {     // skip what a previous run already produced
        $transcript = $aiService->transcribe(Storage::disk('local')->path($note->audio_path));
        $note->update(['transcript' => $transcript]);
    }

    $preprocessingService->process($note);
```

Ein Fehler in der Generierung kostet daher einen Whisper-Aufruf, nicht zwei: Das vom früheren Lauf persistierte Transkript bleibt erhalten und wird wiederverwendet.

**Schritt 2 — ein Catch, an der Grenze der Aktion.** Nirgends in der Pipeline gibt es ein inneres `try`; jede `RuntimeException` aus der Validierung ([§ 8.3](#83-validierung)) oder aus einem Adapter landet hier:

```php
} catch (\Throwable $e) {
    Log::error('Voice note processing failed.', [
        'note_id' => $note->id,          // reference, never content — § 8.7
        'error' => $e->getMessage(),
    ]);

    $note->update([
        'status' => NoteStatus::ERROR,
        'error_message' => $e->getMessage(),
    ]);
}

return redirect()->route('notes.show', $note);   // same destination as success: the operator sees the state
```

`\Throwable`, nicht `\Exception`: Ein PHP-`Error` darf nicht als 500 durchschlagen, weil die Notiz sonst in einem veralteten Status ohne Meldung für den Anwender zurückbliebe.

**Schritt 3 — den Übergang absichern, nicht die Wiederholung.** `send` unterscheidet sich von `process` nur in einem Punkt, und das ist eine Vorbedingungsprüfung *vor* dem `try`:

```php
if ($note->status !== NoteStatus::PROCESSED) {
    return redirect()->route('notes.show', $note)
        ->withErrors(['status' => 'Note must be processed before sending.']);
}
```

Daher sind die Wiederholungspfade asymmetrisch: Eine Notiz im Status `error` muss erneut verarbeitet werden (was `processed` wiederherstellt), bevor sie erneut versendet werden kann — bewusst so, denn ein fehlgeschlagener Versand kann durch den Inhalt selbst verursacht worden sein.

**Schritt 4 — die externe Referenz erst schreiben, nachdem der Aufruf zurückgekehrt ist.** Das `update` steht *nach* `createIssue`, innerhalb des `try`, sodass ein Fehler mitten im Aufruf eine Notiz nie mit einem Issue zurücklassen kann, das gar nicht existiert:

```php
$result = $gitHubService->createIssue(/* … */);

$note->update([
    'status' => NoteStatus::SENT,
    'github_issue_number' => $result['number'],
    'github_issue_url' => $result['html_url'],
]);
```

Das Restrisiko — Issue angelegt, Antwort verloren — ist akzeptiert und dokumentiert ([§ 6.3](A06-laufzeitsicht.md#63-versand-an-github)): Ein doppeltes Issue lässt sich bereinigen, eine verwaiste Referenz nicht.

> **Rezept — Fehlerbehandlung für eine neue Pipeline-Aktion.** Dem Muster von `process`/`send` folgen: die gesamte Aktion in ein einziges `try/catch (\Throwable)` kapseln; im Handler `Log::error` nur mit `note_id` und der Exception-Meldung aufrufen (den Rest deckt der schwärzende Kanal ab — [§ 8.7](#87-logging)), `status = NoteStatus::ERROR` sowie `error_message` schreiben und zur Detailansicht zurückleiten. Jede Eingabe (Audio, Transkript, generierter Inhalt) unangetastet lassen, damit die Aktion wiederholbar bleibt, und nie eine spekulative externe Referenz persistieren, bevor der externe Aufruf erfolgreich war.

## 8.7 Logging

Umsetzung von [N2.6](../spec/N2-querschnittskonzepte.md#n26-logging):

- **Kanäle.** Standard-Laravel-[Monolog-Kanal-Stack](https://laravel.com/docs/13.x/logging#building-log-stacks) (`single`/`daily`/`stderr` gemäß `config/logging.php`); die Log-Datei liegt auf der persistenten Fläche `storage/logs/` ([S3.3](../spec/S3-inbetriebnahme.md#s33-persistente-zustandsbereiche)).
- **Schwärzung ist strukturell, nicht eine Frage der Disziplin.** Jeder dieser Kanäle trägt den [Tap](https://laravel.com/docs/13.x/logging#customizing-monolog-for-channels) `App\Logging\RedactSecrets`, der `SecretRedactionProcessor` in Monolog einhängt. Der Processor maskiert (a) die konkreten Werte von `app.key`, `herold.api_key`, `herold.github.token`, `herold.openai.api_key`, wo immer sie in Meldung oder Kontext auftauchen, (b) `Bearer`-/`Authorization`-/Session-Token-Muster und (c) jeden Kontextschlüssel, der auf `token|api_key|secret|password|authorization|bearer|session_id|session_token|cookie` passt. Aufrufstellen können sich nicht entziehen — der Durchsetzungspunkt von [NFR-15b-03](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen), verifiziert durch `LogRedactionTest`.
- **Verweisen, nie einbetten.** Pipeline-Ereignisse loggen nur `note_id` und einen Fehlergrund — nie Transkript, generierten Inhalt oder Metadatenwerte (`Log::error('Voice note processing failed.', ['note_id' => …, 'error' => …])`).
- **Sicherheitsereignisse tragen die Quell-IP.** Fehlgeschlagene Schlüssel-/TOTP-Prüfungen, alle drei Ablehnungsgründe der Wiederherstellung und die erfolgreiche Wiederherstellung werden mit `$request->ip()` geloggt — der unterscheidende Wiederherstellungsgrund existiert *nur* hier, während der Anwender das einheitliche 404 sieht.

### 8.7.1 Rundgang — Schwärzung, die Aufrufstellen nicht umgehen können

**Schritt 1 — den Tap an jeden Kanal hängen.** Die Schwärzung ist in der Konfiguration verdrahtet, nicht in einem Logger-Wrapper, sodass `Log::` überall in der Codebasis bereits abgedeckt ist (`config/logging.php`):

```php
'single' => [ /* … */ 'tap' => [RedactSecrets::class] ],
'daily'  => [ /* … */ 'tap' => [RedactSecrets::class] ],
'stderr' => [ /* … */ 'tap' => [RedactSecrets::class] ],
```

Ein [Tap](https://laravel.com/docs/13.x/logging#customizing-monolog-for-channels) erhält den fertig gebauten Kanal und darf dessen Monolog-Instanz verändern:

```php
class RedactSecrets
{
    public function __invoke(Logger $logger): void
    {
        $logger->pushProcessor(new SecretRedactionProcessor);
    }
}
```

Einen Kanal hinzuzufügen heißt, diese eine `tap`-Zeile mitzukopieren — das Einzige, woran bei Änderungen an `config/logging.php` zu denken ist.

**Schritt 2 — der Processor schreibt den gesamten Datensatz neu.** Ein Monolog-Processor sieht jeden Datensatz, bevor er formatiert wird; Meldung, Kontext und Extra laufen alle durch den Filter, weil ein Geheimnis ebenso leicht aus einer Exception-Meldung wie aus einem Kontext-Array entweichen kann:

```php
public function __invoke(LogRecord $record): LogRecord
{
    return new LogRecord(
        datetime: $record->datetime,
        channel: $record->channel,
        level: $record->level,
        message: $this->redact($record->message),
        context: $this->redactArray($record->context),
        extra: $this->redactArray($record->extra),
    );
}
```

**Schritt 3 — Wertmuster werden aus der aktuellen Konfiguration gebaut.** Der Processor rät keine *Formen* von Geheimnissen; er nimmt die tatsächlich konfigurierten Werte und maskiert sie wörtlich, wo immer sie auftreten, dazu einige generische Träger:

```php
foreach (['app.key', 'herold.api_key', 'herold.github.token', 'herold.openai.api_key'] as $key) {
    $value = config($key);
    if ($value && strlen($value) >= 8) {          // length guard: never mask a short/empty value
        $patterns[] = preg_quote($value, '/');
    }
}

$patterns[] = '(Bearer\s+)[A-Za-z0-9\-._~+\/]+=*';
$patterns[] = '(Authorization:\s*)\S+';
$patterns[] = '(session[_\-]?(id|token)\s*[=:]\s*)\S+';
```

Deshalb ist das Konzept *strukturell*: Ein Adapter, der einen Upstream-Fehler samt seinem eigenen Bearer-Token wiedergibt, wird geschwärzt, ohne dass die Aufrufstelle davon weiß.

**Schritt 4 — Kontextschlüssel werden nach Namen maskiert, rekursiv.** Unabhängig von den Wertmustern wird jeder Schlüssel, der sensibel *aussieht*, vollständig ersetzt — verschachtelte Arrays eingeschlossen:

```php
private const SENSITIVE_CONTEXT_KEYS = [
    'authorization', 'bearer', 'token', 'api_key', 'apikey',
    'secret', 'password', 'session_id', 'session_token', 'cookie',
];

foreach ($data as $key => $value) {
    if (is_string($key) && $this->isSensitiveKey($key)) {
        $result[$key] = '[REDACTED]';                  // substring match, case-insensitive
    } elseif (is_string($value)) {
        $result[$key] = $this->redact($value);
    } elseif (is_array($value)) {
        $result[$key] = $this->redactArray($value);    // recurse
    } else {
        $result[$key] = $value;
    }
}
```

**Schritt 5 — wofür Aufrufstellen weiterhin verantwortlich sind.** Die Schwärzung deckt *Geheimnisse* ab; sie deckt keinen *Notizinhalt* ab, der zwar nicht geheim, aber privat ist. Diese Disziplin bleibt bei der Aufrufstelle — den Verweis loggen, nie die Nutzlast:

```php
Log::error('Voice note processing failed.', ['note_id' => $note->id, 'error' => $e->getMessage()]);
Log::warning('Failed TOTP verification attempt.', ['ip' => $request->ip(), 'user_id' => $user->id]);
```

`LogRedactionTest` prüft die mechanische Hälfte ([NFR-15b-03](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen)); die inhaltliche Hälfte — Verweis statt Nutzlast — ist eine Regel für Aufrufstellen, durchgesetzt durch Review statt durch den Processor.

## 8.8 Umgang mit Geheimnissen

Umsetzung von [N2.8](../spec/N2-querschnittskonzepte.md#n28-umgang-mit-geheimnissen) / [D2.6](../spec/D2-datentypen.md#d26-opaquesecret) `OpaqueSecret`:

| Geheimnis | Im Ruhezustand | Bei Übertragung / Nutzung |
|--------|---------|------------------|
| API-Schlüssel des Anwenders | Nie gespeichert — nur `users.api_key_hash` (SHA-256). | Einmal je Anmeldung übergeben; Hash-Vergleich in konstanter Zeit; bei der Wiederherstellung neu erzeugt (nicht offengelegt). |
| TOTP-Geheimnis | `users.totp_secret` unter Laravels [`encrypted`-Cast](https://laravel.com/docs/13.x/eloquent-mutators#encrypted-casting) ([mit APP_KEY verschlüsselter](https://laravel.com/docs/13.x/encryption) Chiffretext in SQLite). | Beim Attributzugriff in `AuthController` entschlüsselt und an `TotpService` übergeben, zur Code-Prüfung und — bis die Einrichtung bestätigt ist — zum Aufbau der Provisioning-URI ([§ 8.4](#84-authentifizierung-und-session)). Die URI erreicht den Browser bei jedem Laden der Anmeldeseite, solange die Einrichtung aussteht — nicht nur einmal —, und nie mehr, sobald `totp_confirmed_at` gesetzt ist. |
| Wiederherstellungs-Token | Vom Anwender gewählter Dateiinhalt, gelöscht bei Einlösung oder Ablauf. | `hash_equals` gegen die getrimmte Eingabe. |
| OpenAI-Schlüssel, GitHub-PAT | `.env` → `config('herold.openai.api_key')` / `config('herold.github.token')`; `.env` wird nie deployt und nie überschrieben ([§ 7.2](A07-verteilungssicht.md#72-infrastruktur-ebene-2--release-pipeline)). | Von den Adaptern serverseitig als Bearer-Token angehängt; Konstruktoren scheitern früh, wenn nicht gesetzt. |

Schutzmaßnahmen, die Geheimnisse (und Beinahe-Geheimnisse) vom Browser-Kanal fernhalten ([NFR-15b-01](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen)/[-02](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen)): Das Model `User` verbirgt `password`, `remember_token`, `api_key_hash`, `totp_secret` vor der [Serialisierung](https://laravel.com/docs/13.x/eloquent-serialization#hiding-attributes-from-json); `MessageTypeRegistry` entfernt `preprocessing_prompt` aus jeder für den Browser bestimmten Typprojektion; `SettingsController` gibt nur GitHub-Owner/-Repo und den booleschen TOTP-Zustand preis. `ApiSecurityTest` prüft all das. Logs deckt § 8.7 ab.

### 8.8.1 Rundgang — die vier Schutzmechanismen für ein Geheimnis

**Schutzmechanismus 1 — nie speichern, was man nur vergleichen muss.** Der API-Schlüssel des Anwenders existiert als Hash und sonst nichts; die einzige Operation, die je darauf ausgeführt wird, ist der Gleichheitsvergleich, also gibt es keinen Grund, den Klartext aufzubewahren:

```php
$user->update(['api_key_hash' => hash('sha256', $newApiKey)]);   // AuthController::processRecovery
```

Die Ausgabe von `Str::random(64)` hat hohe Entropie, daher genügt hier SHA-256 ohne Salt — es handelt sich um einen *Token*-Vergleich, nicht um ein Passwort. `password` in derselben Tabelle ist ein Framework-Überbleibsel und hat aus genau dem umgekehrten Grund einen `hashed`-Cast.

**Schutzmechanismus 2 — verschlüsseln, was man zurücklesen muss.** Ein TOTP-Geheimnis lässt sich nicht hashen, da der Server daraus Codes neu berechnen muss. Es liegt daher unter Laravels [`encrypted`-Cast](https://laravel.com/docs/13.x/eloquent-mutators#encrypted-casting), der aus `APP_KEY` abgeleiteten Chiffretext in SQLite hält und nur beim Attributzugriff entschlüsselt (`app/Models/User.php`):

```php
protected function casts(): array
{
    return [
        'totp_secret' => 'encrypted',        // ciphertext at rest, plaintext only in memory
        'password' => 'hashed',
        'totp_confirmed_at' => 'datetime',
    ];
}
```

Zu beachtende Konsequenz: Der Verlust von `APP_KEY` macht das eingerichtete Geheimnis unbrauchbar — genau dafür gibt es den Wiederherstellungspfad ([§ 8.4.1](#841-rundgang--der-zwei-faktor-handshake)).

**Schutzmechanismus 3 — deklarieren, was nie serialisiert werden darf.** Das Verbergen ist am Model deklariert, nicht an der Render-Stelle, sodass kein Controller versehentlich eine Spalte preisgeben kann, indem er das ganze Model an Inertia übergibt:

```php
#[Hidden(['password', 'remember_token', 'api_key_hash', 'totp_secret'])]
class User extends Authenticatable
```

Dasselbe Prinzip gilt eine Ebene höher für Beinahe-Geheimnisse. Der Prompt ist keine Zugangsinformation, darf aber den Browser nicht erreichen ([NFR-15b-02](../spec/N1-nichtfunktional.md#15b-integritätsanforderungen)), daher projiziert die Registry, statt durchzureichen (`MessageTypeRegistry::all`):

```php
return array_map(
    fn (array $type) => collect($type)->except(['preprocessing_prompt', 'needs_current_date_context'])->all(),
    config('herold.types', []),
);
```

Und die Einstellungsseite baut ihre Nutzlast explizit auf: Sie listet auf, was sie preisgibt, statt herauszufiltern, was sie nicht preisgeben darf (`SettingsController::index`):

```php
return Inertia::render('Settings/Index', [
    'github' => ['owner' => config('herold.github.owner'), 'repo' => config('herold.github.repo')],
    'totp' => ['confirmed' => $user->hasTotpEnabled()],   // boolean state, never the secret
]);
```

**Schutzmechanismus 4 — Host-Geheimnisse an der Adapterkante auflösen und früh scheitern.** `.env`-Werte werden einmal im Konstruktor gelesen und von Aufrufern nie angefasst ([§ 8.3.1](#831-rezepte-je-grenze)); der Adapter hängt sie selbst an:

```php
$this->token = $config['token'] ?? throw new RuntimeException('GitHub token is not configured.');

// … and every outbound call:
Http::withToken($this->token)->post(/* … */);
```

Das Token taucht daher an genau zwei Stellen auf — im Konfigurations-Array und im Request-Header — und von keiner der beiden kann es in eine Antwort, eine View oder (dank § 8.7) eine Log-Zeile gelangen.

## 8.9 Audioaufnahme und -speicherung

Für Audio gibt es kein N2-Konzept; die verbindlichen Anforderungen sind die Browserabdeckung ([NFR-13a-01](../spec/N1-nichtfunktional.md#13a-erwartete-physische-umgebung)), die Upload-Grenzen ([NFR-15a-03](../spec/N1-nichtfunktional.md#15a-zugriffsanforderungen)) und die Audioablage als persistente Fläche ([S3.3](../spec/S3-inbetriebnahme.md#s33-persistente-zustandsbereiche)). Der Aufnahmeablauf selbst ist in [§ 6.1](A06-laufzeitsicht.md#61-sprachnotiz-aufnehmen) nachgezeichnet; das Konzept ist die Kette vom Mikrofon bis zur Wiedergabe:

| Stufe | Umsetzung |
|-------|-------------|
| **Aufnahme** (Browser) | `Composables/useAudioRecorder.ts` ist der einzige Code, der die Audio-APIs des Browsers berührt. `start()` ruft `getUserMedia({ audio: true })` auf und wählt den ersten Container, den `MediaRecorder.isTypeSupported` akzeptiert — `audio/webm;codecs=opus` → `audio/webm` → `audio/ogg;codecs=opus` —, sonst den Browser-Standard (es gibt keinen expliziten Eintrag `audio/mp4`; ein Browser ohne WebM-/Ogg-Aufnahme fällt auf seinen Standard zurück). Chunks treffen alle 250 ms ein; `pause()`/`resume()` bilden direkt auf den Recorder ab und halten den Dauer-Timer an; `stop()` setzt einen `Blob` zusammen und gibt die Mikrofon-Tracks frei. Verweigerter Zugriff oder ein fehlschlagender Recorder-Konstruktor erscheinen als Inline-Fehler (Ausnahme in [UC-05](../spec/F2-anwendungsfaelle.md#uc-05--sprachnotiz-aufnehmen)). Die Wellenform in `Components/AudioRecorder.vue` ist eine CSS-Animation, keine Signalanalyse; die lokale Vorschau spielt den Blob über eine Object-URL ab. |
| **Upload** | `Recording/Create.vue` entfernt das Codec-Suffix vom Blob-Typ, verpackt den Blob unabhängig vom Container als `File` mit dem Namen `recording.webm` und sendet ihn mit `type` und `metadata` als `multipart/form-data` (`forceFormData`). Es gibt keine clientseitige Größen- oder Dauerbegrenzung; nach einem abgelehnten Upload bleibt der Blob für einen weiteren Versuch auf der Seite. |
| **Validierung** | `StoreVoiceNoteRequest` — Größe, MIME-Allow-List, Drosselung — siehe [§ 8.3](#83-validierung). Die Regel `mimetypes` prüft den *per Content-Sniffing ermittelten* Typ, sodass der vom Client deklarierte Typ und der Dateiname keinen Einfluss auf die Annahme haben. |
| **Speicherung** | `VoiceNoteController::store` speichert zuerst die `voice_notes`-Zeile, dann `storeAs('audio', "{$note->id}.{$ext}", 'local')` — physisch `storage/app/private/audio/<ULID>.<ext>`, die Endung aus dem ermittelten Typ abgeleitet (`audio/ogg` → `ogg`, `audio/mp4` → `m4a`, sonst `webm`) — und verknüpft den relativen Pfad zurück in `audio_path`. Das Disk-Root liegt außerhalb von `public/`, sodass der Webserver Audio nie statisch ausliefert; `storage/app/private/` ist von jedem Release-Upload ausgenommen ([§ 7.2](A07-verteilungssicht.md#72-infrastruktur-ebene-2--release-pipeline)). |
| **Wiedergabe** | `GET /notes/{note}/audio` (`VoiceNoteController::audio`, innerhalb der `auth`-Gruppe) gibt `response()->file(…)` mit dem ermittelten `Content-Type` zurück (Rückfall `audio/webm`) — eine `BinaryFileResponse`, die HTTP-Range-Requests beantwortet, sodass das `<audio>`-Element in `Notes/Show.vue` spulen kann. Eine fehlende Datei ergibt 404. Das Session-Cookie ist die einzige Zugangsinformation; es gibt keine öffentlichen oder signierten Audio-URLs. |
| **Lebenszyklus** | Die Datei wird von der Transkription gelesen, nie verändert ([§ 8.6.1](#861-rundgang--eine-wiederholbare-pipeline-aktion)), und lebt genau so lange wie ihre Notiz: keine Aufbewahrungsregel, keine Bereinigung verwaister Dateien. `destroy` löscht die Datei, dann die Zeile. |

**Abhängigkeit vom sicheren Ursprung.** `getUserMedia` existiert nur in einem sicheren Kontext. Die Produktion stützt sich auf das vom Anbieter terminierte HTTPS aus [S3.2](../spec/S3-inbetriebnahme.md#s32-voraussetzungen-auf-dem-host); in der Entwicklung gilt `http://localhost:8080` nach Browserregel als sicher, derselbe Container über eine LAN-Adresse erreicht (z. B. vom Smartphone) dagegen nicht — `navigator.mediaDevices` ist dann undefiniert, und der Recorder meldet *"Microphone access denied"*, was die Ursache falsch benennt. Auf der Antwortseite lässt `Permissions-Policy: microphone=(self)` ([§ 8.4](#84-authentifizierung-und-session)) das Mikrofon für Herolds eigenen Top-Level-Ursprung zu und für keinen eingebetteten Frame.

**Hintertür des Frameworks.** Die Standard-Disk `local` behält Laravels `'serve' => true`, das `GET`/`PUT /storage/{path}` außerhalb der `auth`-Gruppe registriert. Beide beantworten nur Requests mit einer gültigen `APP_KEY`-Signatur, und Herold erzeugt nie eine, sodass die Routen wirkungslos sind — `'serve' => false` würde sie entfernen.

**Abweichungen.** Das Löschen ist nicht atomar ([D-07](A11-risiken-und-technische-schulden.md#112-technische-schulden)(d)). Die Aufnahme hat die spiegelbildliche Lücke ([D-07](A11-risiken-und-technische-schulden.md#112-technische-schulden)(f)): Die Zeile wird vor der Datei geschrieben, und die Disk ist mit `'throw' => false` konfiguriert, sodass ein fehlgeschlagener Dateischreibvorgang eine `recorded`-Notiz ohne nutzbares Audio hinterlässt — entgegen [D1.1](../spec/D1-datenmodell.md#voicenote) (`audioPath` bei der Aufnahme gesetzt). Welchen Container ein bestimmter Browser tatsächlich erzeugt und ob dieser beim Sniffing als einer der vier akzeptierten Typen erkannt wird, ist nur manuell verifiziert (offener Punkt in [§ 5.1.1](A05-bausteinsicht.md#511-blackbox-browser-oberfläche), [§ 8.11](#811-entwicklungs--und-testkonzept)).

## 8.10 UI-Architektur

Die Browser-UI setzt die Dialoge aus [B1](../spec/B1-dialogspezifikation.md) auf dem Stack aus [ADR-001](A09-architekturentscheidungen.md#adr-001-inertiajs-als-frontend-brücke-keine-separate-api-schicht-für-die-browser-oberfläche) (Inertia) und [ADR-009](A09-architekturentscheidungen.md#adr-009-vue-3--vuetify--typescript-als-ui-stack-der-browser-oberfläche) (Vue 3, Vuetify, TypeScript) um; ihre Bausteine sind in [§ 5.2.1](A05-bausteinsicht.md#521-whitebox-browser-oberfläche) aufgeführt. Die Regeln, die alle Seiten übergreifen:

- **Zustand ist Serverzustand.** Ein Controller wählt Seite und Props mit `Inertia::render('<Name>', […])`; `app.ts` löst den Namen gegen `import.meta.glob('./Pages/**/*.vue', { eager: true })` auf, sodass alle Seiten in einem Bundle ausgeliefert werden. Seiten lesen `defineProps` plus Inertias eingebaute `errors` — es gibt keine `HandleInertiaRequests`-Unterklasse (die Standard-`Inertia\Middleware` wird in `bootstrap/app.php` angehängt) und daher keine Shared Props. Kein Pinia/Vuex, kein `localStorage`/`sessionStorage`: Lokale `ref`s halten nur flüchtigen Formular- und Recorder-Zustand, und jede Änderung ist ein Inertia-Visit (`useForm().post/put`, `router.post/delete`), beantwortet durch einen Redirect, der die Seite mit frischen Props neu rendert. `Notes/Show.vue` beobachtet `props.note`, um sein Bearbeitungsformular nach *Process*/*Send* neu zu befüllen.
- **Komposition.** Die fünf authentifizierten Seiten umschließen sich in ihrem Template selbst mit `Layouts/AppLayout.vue` (kein persistentes Inertia-Layout, daher wird der Anwendungsrahmen bei jedem Visit neu gemountet); die Authentifizierungsseiten rendern ohne es. `AppLayout` wählt anhand von Vuetifys `useDisplay().mobile` zwischen Navigation Drawer und Bottom Navigation — die einzige Stelle, an der über den responsiven Anwendungsrahmen aus [NFR-10a-01](../spec/N1-nichtfunktional.md#10a-anforderungen-an-das-erscheinungsbild) / [B1.4.1](../spec/B1-dialogspezifikation.md#b141-anwendungsrahmen) entschieden wird. Die Infrastruktur für Browser-APIs und Pipeline-Aktionen liegt in `Composables/` (`useAudioRecorder`, `useProcessing`); `Components/` arbeiten nach dem Prinzip Props hinein, Events heraus. Der einzige genutzte Serverkontakt außerhalb von Props ist das Audio-`<audio src>` ([§ 8.9](#89-audioaufnahme-und--speicherung)); `GET /types` existiert, wird aber von keiner Seite genutzt — Typen kommen als Props an.
- **Vuetify-Setup.** `app.ts` erzeugt eine einzige Vuetify-Instanz mit *allen* Komponenten und Direktiven global registriert (`import * as components from 'vuetify/components'`), sodass Templates keine Imports benötigen — um den Preis, die ganze Bibliothek ohne Tree-Shaking auszuliefern. Icons stammen aus `@mdi/font` (`mdi-*`-Namen, auch vom `icon` des Typkatalogs verwendet). Zwei Themes sind definiert, `heroldDark` (Standard) und `heroldLight`; nichts ruft `useTheme` auf, daher ist das helle Theme aus der UI derzeit nicht erreichbar.
- **Design-Quelle.** [`DESIGN.md`](../../DESIGN.md) („Neon Tokyo“) ist die visuelle Spezifikation, auf die B1 verweist. Sie ist doppelt umgesetzt — als Vuetify-Theme-Farben in `app.ts` und als CSS Custom Properties samt Glow- und Typografieregeln in `resources/css/app.css` — und wird von Hand mit `DESIGN.md` synchron gehalten. Schriften werden in `app.blade.php` von Google Fonts geladen und zusätzlich per `@import` in `app.css`.
- **Typen an der Inertia-Grenze.** `Types/index.ts` deklariert die Prop-Formen (`VoiceNote`, `MessageType`, `ExtraField`, `DashboardStats`, `PaginatedData<T>`), von Hand aus den PHP-Models und der `MessageTypeRegistry`-Projektion gespiegelt; Seiten typisieren `defineProps<…>()` dagegen. Vite entfernt die Annotationen, ohne sie zu prüfen — kein `tsconfig.json`, kein `vue-tsc` —, sodass Abweichungen zwischen PHP und TS Build und CI unbemerkt passieren (technische Schuld [D-09](A11-risiken-und-technische-schulden.md#112-technische-schulden)).
- **Rendering.** Ausschließlich Textinterpolation; es existiert kein `v-html` ([§ 8.5](#85-inhaltsbereinigung)).

## 8.11 Entwicklungs- und Testkonzept

Die Spezifikation legt über den manuellen Smoke-Test hinaus keine Teststrategie fest ([S3.4](../spec/S3-inbetriebnahme.md#s34-erstinbetriebnahme) Schritt 6, [S3.5](../spec/S3-inbetriebnahme.md#s35-laufende-releases) Schritt 4); alles Weitere ist Architekturebene:

- **Lokale Entwicklung** läuft in Docker Compose ([§ 7.1.2](A07-verteilungssicht.md#712-entwicklung--docker-compose)): `app` (Apache + PHP 8.5, Migrationen beim Containerstart) und `node` (Vite-Dev-Server mit HMR). PHP-Tests laufen über `docker compose exec app php artisan test`, die Komponenten-Specs über `npm test` (Vitest) im Container `node`.
- **Teststufen.**

  | Stufe | Ort | Umfang |
  |-------|----------|-------|
  | Akzeptanz | `tests/Acceptance/` (11 Klassen, PHPUnit) | HTTP-Roundtrips durch den gesamten Laravel-Stack — Routing, Middleware, Form Requests, Controller, Models, der echte Migrationssatz: Authentifizierung und Wiederherstellung, Upload-Validierung, Sicherheits-Header, Pipeline inkl. Wiederholung, Versand, Bereinigung inkl. Injection-Fällen, Erweiterbarkeit der Typen, Nicht-Preisgabe von Geheimnissen, Log-Schwärzung, der Singleton-Trigger. Die primäre Stufe. |
  | Unit / Feature | `tests/Unit/`, `tests/Feature/` (PHPUnit) | Laravels Standard-Beispieltest, je einer; auf diesen Stufen wird keine Herold-Logik getestet. |
  | Komponente | `resources/js/**/__tests__/*.test.ts` (Vitest, `vitest.config.ts`, jsdom) | Drei Specs — `AppLayout`, `Auth/Login`, `Recording/Create` — mounten je eine SFC mit einer echten Vuetify-Instanz, `@inertiajs/vue3` durch `vi.mock` ersetzt, und prüfen das Rendering (Marken-Icon, Platzierung der Slot-Fehler). |

- **Gefakte Grenzen.** Beide Nahtstellen werden über den Container ersetzt: `Mockery::mock(AIService::class)` / `Mockery::mock(GitHubService::class)`, gebunden mit `$this->app->instance(…)`, erreichen die Controller-Aktionen per Method Injection — das Test-Double tritt an der Signatur der Nahtstelle ein, was zugleich der Austauschbarkeitsnachweis aus [§ 5.1.4](A05-bausteinsicht.md#514-blackbox-integrationsadapter) ist. Kein Test verwendet `Http::fake()` (auch nicht `Http::preventStrayRequests()`), sodass der eigene Request-Aufbau und das Response-Parsing der Adapter in keinem automatisierten Test laufen. Die Dateiablage ist `Storage::fake('local')`; Fake-Uploads melden ihren deklarierten MIME-Typ, sodass das Content-Sniffing ([§ 8.9](#89-audioaufnahme-und--speicherung)) nicht durchlaufen wird. Kein Test ruft die Audio-Streaming-Route auf.
- **Testdatenbank.** `phpunit.xml` setzt `DB_CONNECTION=sqlite`, `DB_DATABASE=:memory:`; `tests/bootstrap.php` erzwingt dieselben Werte vor dem Autoloading in `$_ENV`/`$_SERVER`/`putenv`, weil sonst das Docker-`env_file` gewinnen würde. `RefreshDatabase` migriert die In-Memory-Datenbank, sodass jeder Test gegen das Produktionsschema einschließlich des Triggers `enforce_users_singleton` läuft. Sessions und Cache verwenden `array`-Treiber; Zugangsdaten sind Dummy-Werte in `phpunit.xml`, die die Fail-fast-Konstruktoren der Adapter zufriedenstellen ([§ 8.3](#83-validierung)). `TestCase::setUp` ruft `withoutVite()` auf, sodass PHP-Tests keine gebauten Assets benötigen.
- **CI-Gates** (`.github/workflows/ci.yml`; Push auf `main`/`claude/**`, Pull Requests gegen `main`):

  | Job | Führt aus |
  |-----|------|
  | `tests` | PHP 8.5 + Node 24; `composer install`, `npm ci`, `.env` aus `.env.example`, `key:generate`, `npm run build`, `migrate --force` (mit `:memory:` belegt das nur, dass die Migrationen auf einem frischen SQLite laufen), dann die PHPUnit-Suites `Unit`, `Feature`, `Acceptance`. |
  | `lint` | `vendor/bin/pint --test` — PHP-Codestil. |
  | `build` | `npm ci`, `npm run build`, prüft, dass `public/build` existiert. |

  Nicht abgesichert: die Vitest-Specs (kein Job führt `npm test` aus, sie laufen also nur lokal), TypeScript-Typen ([D-09](A11-risiken-und-technische-schulden.md#112-technische-schulden)) und Frontend-Linting (keines konfiguriert). `deploy.yml` baut bei einem `v*`-Tag neu und lädt hoch, ohne die Tests erneut auszuführen; es verlässt sich darauf, dass der Tag von einem `main` gesetzt wird, das die CI bestanden hat.
- **Manueller Smoke-Test.** Ein F1-Durchlauf — Aufnehmen → Verarbeiten → Durchsehen → Versenden — nach der Erstinbetriebnahme und nach jedem Release ist die einzige Prüfung gegen die echten OpenAI- und GitHub-APIs und echte Browser und damit die einzige Verifikation der Codec-Kette ([D-03](A11-risiken-und-technische-schulden.md#112-technische-schulden)).
