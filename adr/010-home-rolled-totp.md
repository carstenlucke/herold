# Selbst implementiertes TOTP statt einer Bibliothek -- Variantenvergleich

**Status:** Akzeptiert — in Kraft seit 2026-04-09 (erste Implementierung), rückwirkend dokumentiert am 2026-10-30.

## Kontext

Der zweite Authentifizierungsfaktor (NFR-15a-01) ist ein zeitbasiertes Einmalpasswort nach RFC 6238. Er ist in Herolds eigenen Anmeldeablauf eingebettet: Zuerst wird der API-Schlüssel geprüft, danach TOTP; die Einrichtung erfolgt integriert bei der ersten Anmeldung; der Verlust eines der beiden Faktoren wird über die dateibasierte Wiederherstellung aus UC-03 behandelt, die beide Faktoren ersetzt. Das Geheimnis wird verschlüsselt in `users.totp_secret` gespeichert, die Bestätigung in `users.totp_confirmed_at`.

Zu klären ist, ob Geheimniserzeugung, Provisionierung und Codeprüfung aus einem Paket oder aus Anwendungscode stammen. Entscheidendes Kriterium ist der Umfang der Lieferkette: Jedes Fremdpaket und jedes Paket, das es nach sich zieht, ist ein Einfallstor für ein kompromittiertes Release oder ein gekapertes Maintainer-Konto und muss auf Sicherheitshinweise beobachtet werden. Herold hält seine Abhängigkeiten aus diesem Grund gering.

---

## Option 1: Laravel Fortify

**Konzept:** Offizielles Authentifizierungs-Backend einschließlich Zwei-Faktor-Authentifizierung.

**Vorteile:**
- Vom Hersteller des Frameworks gepflegt
- Vollständiger 2FA-Ablauf einschließlich Einrichtung und Wiederherstellungscodes

**Nachteile:**
- Bringt eigene Routen, Controller und Wiederherstellungscodes mit, die auf eine Anmeldung mit Benutzername und Passwort ausgerichtet sind
- Konkurriert mit Herolds erstem Faktor (API-Schlüssel) und der dateibasierten Wiederherstellung, statt sie zu unterstützen
- Der größte Teil des Pakets würde deaktiviert oder überschrieben, gelangt aber vollständig in die Lieferkette

---

## Option 2: TOTP-Bibliothek (z. B. `pragmarx/google2fa`)

**Konzept:** Eine Bibliothek für Geheimniserzeugung und Codeprüfung nutzen; der Ablauf bleibt in Herold.

**Vorteile:**
- Implementierung des Algorithmus von einer breiten Nutzerbasis geprüft und eingesetzt
- Kleine Integrationsfläche
- Pro Aufruf konfigurierbar: Toleranzfenster (`verifyKey(…, $window)`); der Vergleich in konstanter Zeit ist eingebaut

**Nachteile:**
- Fügt der Lieferkette die Bibliothek und ihre transitive Abhängigkeit (`paragonie/constant_time_encoding`) hinzu — für etwa hundert Zeilen Algorithmus
- Ihre Releases müssen wie bei jeder anderen Abhängigkeit beobachtet und übernommen werden

---

## Option 3: Selbst implementiert nach RFC 6238/4226

**Konzept:** Geheimniserzeugung (`random_bytes`, 160 Bit), Base32-Codec, HOTP-Berechnung (`hash_hmac` mit SHA-1, dynamische Kürzung auf sechs Stellen) und TOTP-Prüfung (30-s-Schritte, Toleranzfenster von ±1 Schritt, `hash_equals`) in einer eigenen Klasse, `App\Services\TotpService`, ausschließlich auf Basis der PHP-Bordmittel.

**Vorteile:**
- Kein zusätzliches Paket; die Lieferkette wächst nicht
- Der Algorithmus ist klein, liegt in einer Klasse und ist in § 8.4 dokumentiert
- Isoliert per Unit-Test mit festem Zeitstempel gegen die Testvektoren aus RFC 6238 prüfbar

**Nachteile:**
- Sicherheitsrelevanter Code liegt allein in der Verantwortung des Projekts und wird allein von ihm verifiziert
- Randfälle, die eine Bibliothek bereits abdeckt, muss das Projekt kennen und testen (z. B. wird der Zähler als 32-Bit-Wert gepackt, der Base32-Decoder überspringt fremde Zeichen)

---

## Entscheidung: Option 3 -- Selbst implementiert nach RFC 6238/4226

## Begründung

1. RFC 6238/4226 sind kurz, standardisiert und stabil; PHPs `random_bytes`, `hash_hmac` und `hash_equals` liefern jedes benötigte Primitiv. Das Implementierungsrisiko ist gering und durch die veröffentlichten Testvektoren vollständig abgedeckt.
2. Eine Bibliothek würde die Lieferkette vergrößern, ohne Herold irgendeine Ablauflogik abzunehmen. Bei einem so kleinen Algorithmus wiegt die Vermeidung dieser Abhängigkeit schwerer als die breitere Prüfung der Bibliothek.
3. Fortify würde Herolds Anmeldung per API-Schlüssel und die dateibasierte Wiederherstellung ersetzen statt sie zu unterstützen und weit mehr Code mitbringen, als es tatsächlich nutzt.

## Konsequenzen

- Der TOTP-Code liegt in `TotpService` und wird in `AuthController` injiziert; § 8.4 / § 8.4.1 beschreiben ihn.
- Ein Unit-Test prüft die Implementierung gegen die SHA-1-Testvektoren aus RFC 6238 und das Toleranzfenster; Akzeptanztests decken sowohl die Ablehnungspfade als auch eine erfolgreiche Anmeldung mit einem frisch erzeugten Code ab.
- Der QR-Code für die Provisionierung wird clientseitig vom Paket `qrcode` gerendert; nur die `otpauth://`-URI überquert die Inertia-Grenze.
- Ein späterer Austausch der Implementierung gegen eine Bibliothek bleibt lokal auf `TotpService` beschränkt und ändert das gespeicherte Geheimnisformat nicht (Base32, SHA-1, 6 Stellen, 30 s).
