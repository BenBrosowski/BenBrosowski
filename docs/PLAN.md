# Prost – Projektplan (Entwurf v1)

Stand: 2026-12-15. Arbeitstitel "Prost" ist ein Platzhalter.

Dieser Plan ist noch nicht freigegeben. Abschnitt 1 listet die Annahmen, die ich ohne deine Antwort getroffen habe.

---

## 1. Entscheidungen und Annahmen

| # | Thema | Stand |
|---|-------|-------|
| 1 | Testgeräte, Apple-Developer- und Play-Console-Konto | **offen**, wird für Meilenstein a gebraucht |
| 2 | Domain für Universal Links / App Links | **offen**, wird für Meilenstein c gebraucht |
| 3 | Einladung über die Installation hinweg | Annahme: Android über Play Install Referrer, iOS über Einladungscode und Zwischenablage, ohne Drittanbieter |
| 4 | Sichtbarkeit | Annahme: pro Eintrag "alle Freunde" oder "nur ich"; Feed und Karte |
| 5 | Ortsname | Annahme: Freitext plus eigene gespeicherte Orte, kein Places-Dienst |
| 6 | Getränke | Annahme: Freitext plus Kategorie, Schnellauswahl aus eigenem Verlauf, kein gemeinsamer Katalog |
| 7 | Push | Annahme: direkt an APNs/FCM aus einer Supabase Edge Function, kein Expo-Push-Dienst |
| 8 | Alter und Sprache | Annahme: 18+-Selbstauskunft, gespeichert wird nur der Zeitpunkt der Bestätigung; App auf Deutsch, für weitere Sprachen vorbereitet |
| 9 | Dual-Kamera | **entschieden**: gleichzeitige Aufnahme, wo das Gerät es kann; sonst direkt nacheinander (erst hinten, dann automatisch vorne) |
| 10 | Karte | **entschieden**: OpenStreetMap-Daten, angezeigt mit MapLibre (statt react-native-maps), siehe Abschnitt 2a |
| 11 | Dienste-Standort | **entschieden**: Dienste in Europa, wo möglich, siehe Abschnitt 2a |

---

## 2. Architektur

```
┌──────────────────────────────┐        ┌─────────────────────────────────────┐
│  App (iOS + Android)          │        │  Supabase (Region EU / Frankfurt)    │
│  Expo + Expo Router + TS      │ HTTPS  │  Auth      E-Mail, Apple, Google     │
│  TanStack Query (Server-Cache)├───────►│  Postgres  Tabellen + RLS            │
│  supabase-js                  │        │  Storage   privater Bucket "photos"  │
│  VisionCamera, MapLibre (OSM) │◄───────┤  Realtime  Feed-Updates              │
│  expo-notifications           │        │  Edge Fn   send-push, delete-account │
└──────────────┬───────────────┘        └───────────────┬─────────────────────┘
               │                                        │
               │ Universal Link / App Link              │ APNs (Apple), FCM (Google)
┌──────────────▼───────────────┐                        ▼
│  Statische Seite (eigene      │                   Push an Freunde
│  Domain): Landingpage, AASA,  │
│  assetlinks.json              │
└──────────────────────────────┘
```

**Begriffe, die neu sein könnten:**

- **Expo Router:** Navigation über Dateien. Jede Datei unter `app/` ist ein Screen, der Ordnerpfad ist die Route, ähnlich wie bei einer Website.
- **Development Build:** eine eigene Test-App, die du einmal über EAS baust und auf dem Handy installierst. Danach lädt sie den Code live von deinem Rechner. Nötig, weil Expo Go keine Kamera-Bibliotheken wie VisionCamera enthält.
- **RLS (Row Level Security):** Regeln direkt in der Datenbank, die pro Zeile festlegen, wer sie lesen oder schreiben darf. Auch bei einem Fehler in der App kommen so keine fremden Daten heraus.
- **Edge Function:** ein kleines Serverprogramm bei Supabase, das Dinge tut, die die App nicht selbst tun darf, etwa Push senden mit geheimen Schlüsseln.

**Bibliotheken** (Versionen lege ich beim Setup auf den aktuellen Expo-SDK-Stand fest):

| Zweck | Bibliothek |
|-------|-----------|
| Navigation | expo-router |
| Server-Daten, Cache | @tanstack/react-query |
| Formulare, Validierung | react-hook-form, zod |
| Backend-Client | @supabase/supabase-js |
| Apple-Login | expo-apple-authentication |
| Google-Login | @react-native-google-signin/google-signin (native, Token an Supabase `signInWithIdToken`) |
| Sichere Token-Ablage | expo-secure-store |
| Standort | expo-location |
| Karte | @maplibre/maplibre-react-native (Vektorkarten mit OpenStreetMap-Daten) |
| Kamera | react-native-vision-camera v5 |
| Bildkompression | expo-image-manipulator |
| Push | expo-notifications (natives Geräte-Token) |
| Teilen | Share-API von React Native |
| Tests | Jest + React Native Testing Library; pgTAP für RLS-Tests |


## 2a. Karte und Dienste in Europa

### Karte: MapLibre + OpenStreetMap
- **MapLibre React Native** ist eine quelloffene Kartenbibliothek. Sie stellt Vektorkarten dar und kann jede beliebige Kartenquelle nutzen. react-native-maps zeigt dagegen auf iOS immer Apple Maps und auf Android Google Maps. OSM ginge dort nur als darübergelegte Bildkacheln. Nebenbei entfällt der Google-Maps-API-Schlüssel für Android.
- **Vektorkacheln:** Die Karte wird nicht aus fertigen Bildern zusammengesetzt. Das Gerät bekommt Geometrie-Daten (Straßen, Gebäude) und zeichnet sie selbst. Das braucht weniger Datenvolumen, und das Aussehen (Farben) lässt sich frei an das eigene Design anpassen.
- **Kachelquelle:** Die offiziellen OSM-Server (tile.openstreetmap.org) scheiden aus. Ihre Nutzungsrichtlinie verbietet Apps mit vielen Nutzern ohne vorherige Erlaubnis.
  - Start: **VersaTiles** (tiles.versatiles.org). Kostenlos, kein API-Schlüssel, nach eigener Aussage ohne Tracking, OSM-Daten im Shortbread-Schema. **Wo die Server stehen, habe ich noch nicht geprüft.** Das kläre ich vor Meilenstein d.
  - Später bei Bedarf: einen Deutschland- oder Europa-Ausschnitt als eine Datei bei einem EU-Hoster selbst hosten (Hetzner, Bunny.net). Dann sind wir von keinem Kachel-Dienst mehr abhängig.
  - Die Kachel-URL kommt aus der Konfiguration (`.env`), ein Wechsel braucht also keinen Code-Umbau.
- **Pflicht:** Quellenangabe "© OpenStreetMap-Mitwirkende" sichtbar auf der Karte (Lizenz ODbL).

### Dienste und ihr Standort

| Dienst | Zweck | Anbieter / Standort | Bewertung |
|--------|-------|---------------------|-----------|
| Supabase | Auth, Datenbank, Storage, Edge Functions | Supabase Inc. (USA), Daten in der Region Frankfurt | Daten liegen in der EU, die Firma sitzt in den USA. Ein Umzug in Selbst-Hosting ist möglich. |
| E-Mail-Versand (Bestätigung, Passwort) | SMTP für Supabase Auth | **Brevo** (Frankreich) oder **Scaleway Transactional Email** (Frankreich) | EU. Nötig, weil der eingebaute Supabase-Mailversand nur für Tests gedacht ist. |
| Landingpage + `.well-known` | Einladungslinks | **Bunny.net** (Slowenien) oder **Hetzner** (Deutschland) | EU, statt Cloudflare oder Netlify |
| Kartenkacheln | Karte | VersaTiles, später selbst gehostet | siehe oben |
| Push | Zustellung | Apple APNs, Google FCM | Lässt sich nicht vermeiden: Push auf iOS und Android läuft immer über Apple bzw. Google. Möglich für später: Inhalt verschlüsselt senden und erst auf dem Gerät entschlüsseln. |
| Google-Login | Anmeldung | Google | nur, wenn der Nutzer ihn selbst wählt |
| EAS Build | App bauen | Expo (USA) | verarbeitet nur Quellcode, keine Nutzerdaten |
| EAS Update (Over-the-Air-Updates) | App-Code ohne Store aktualisieren | Expo (USA) | **vorerst nicht genutzt**: Dabei würden die Geräte der Nutzer Expo-Server kontaktieren (IP-Adressen). Updates laufen über die Stores. |
| Fehlerberichte (später) | Absturzanalyse | z. B. Sentry mit EU-Datenregion oder GlitchTip selbst gehostet | Entscheidung in Meilenstein g |
| Geocoding | – | – | wird nicht gebraucht: Ortsnamen gibt der Nutzer selbst ein, bei `approx` steht kein Ort im Push |

---

## 3. Datenmodell

Alle Tabellen liegen im Schema `public` und haben RLS aktiviert. `auth.users` verwaltet Supabase selbst.

```
auth.users 1──1 profiles
profiles   1──n checkins
profiles   n──n profiles   über friendships (bestätigt)
profiles   n──n profiles   über friend_requests (offen)
profiles   1──n invites
profiles   1──n push_tokens
profiles   1──n saved_places
profiles   n──n profiles   über friend_mutes (Push-Stummschaltung)
```

### profiles
| Spalte | Typ | Hinweis |
|--------|-----|---------|
| id | uuid PK, FK auth.users on delete cascade | |
| display_name | text, 1–40 Zeichen | |
| avatar_path | text null | Pfad im Storage |
| age_confirmed_at | timestamptz | Pflicht vor Nutzung; kein Geburtsdatum |
| push_enabled | bool default true | globaler Schalter |
| quiet_start, quiet_end | time null | Ruhezeiten, lokale Zeit |
| timezone | text | z. B. `Europe/Berlin`, für die Ruhezeiten |
| created_at | timestamptz | |

### friendships
| Spalte | Typ | Hinweis |
|--------|-----|---------|
| user_a, user_b | uuid FK profiles, PK (user_a, user_b) | Check `user_a < user_b`, damit jedes Paar nur einmal vorkommt |
| created_at | timestamptz | |

Hilfsfunktion `is_friend(other uuid)` (security definer) wird in den RLS-Regeln verwendet.

### friend_requests
| Spalte | Typ | Hinweis |
|--------|-----|---------|
| id | uuid PK | |
| from_user, to_user | uuid FK profiles | unique (from_user, to_user) |
| via_invite | uuid null FK invites | |
| created_at | timestamptz | |

Annehmen läuft über die RPC-Funktion `accept_friend_request(id)`: Sie legt die Freundschaft an und löscht die Anfrage in einer Transaktion. Ablehnen löscht die Anfrage nur.

### invites
| Spalte | Typ | Hinweis |
|--------|-----|---------|
| id | uuid PK | |
| created_by | uuid FK profiles | |
| code | text unique | 8 Zeichen, gut lesbar (ohne 0/O, 1/l), kryptografisch zufällig |
| expires_at | timestamptz | Standard 7 Tage |
| revoked_at | timestamptz null | widerrufen |
| created_at | timestamptz | |

Ein Code kann mehrfach benutzt werden, bis er abläuft oder widerrufen wird. Eingelöst wird er über die RPC `redeem_invite(code)`: Sie prüft Gültigkeit und Selbst-Einladung und legt eine Freundesanfrage an, die der Empfänger bestätigt. Gegen Durchprobieren von Codes gibt es eine Rate-Limit-Tabelle.

### checkins
| Spalte | Typ | Hinweis |
|--------|-----|---------|
| id | uuid PK | |
| user_id | uuid FK profiles on delete cascade | |
| category | enum `drink_category` | beer, wine, sparkling, cocktail, spirit, cider, non_alcoholic, other |
| drink_name | text 1–80 | |
| amount_ml | int null | optional |
| rating | smallint null, 1–5 | |
| note | text null, ≤ 280 | |
| visibility | enum `friends`, `private` | |
| location_mode | enum `exact`, `approx`, `off` | |
| lat, lng | double null | bei `approx` auf ein Raster von ca. 500 m gerundet, bei `off` null |
| place_name | text null | nur bei `exact` erlaubt |
| photo_back_path, photo_front_path | text null | |
| created_at | timestamptz | |

Ein **Datenbank-Trigger** rundet den Standort bei `approx` vor dem Speichern und leert `place_name`. Der genaue Standort wird damit nie gespeichert, auch nicht bei einer manipulierten App.

Die Schnellauswahl kommt ohne eigene Tabelle aus: Es sind die letzten 10 unterschiedlichen Kombinationen aus Kategorie und Name aus den eigenen Check-ins.

### saved_places
`id, user_id, name, lat, lng, created_at`. Nur für den Besitzer sichtbar, als Schnellauswahl für Ortsnamen.

### friend_mutes
`user_id, muted_user_id`, PK über beide. "Ich bekomme keinen Push mehr, wenn diese Person eincheckt."

### push_tokens
`id, user_id, token, platform (ios|android), updated_at`, unique (token).

### RLS-Regeln (Kurzfassung)
| Tabelle | Lesen | Schreiben |
|---------|-------|-----------|
| profiles | ich selbst, meine Freunde, Personen mit offener Anfrage | nur ich selbst |
| checkins | eigene; die von Freunden mit `visibility = friends` | nur eigene |
| friendships | Zeilen, an denen ich beteiligt bin | nur über RPC |
| friend_requests | an mich oder von mir | anlegen als from_user; löschen als Beteiligter |
| invites | eigene | eigene (anlegen, widerrufen) |
| saved_places, friend_mutes, push_tokens | eigene | eigene |
| storage `photos` | Pfad `{user_id}/…`; lesen eigene + Freunde, deren Check-in sichtbar ist | nur eigener Ordner |

Jede Regel bekommt einen automatisierten Test (pgTAP): "Fremder sieht nichts", "Freund sieht nur `friends`", "Freund sieht keinen genauen Ort bei `approx`".

---

## 4. Wichtige Abläufe

**Einladung**
1. Du tippst auf "Freunde einladen". Die App erzeugt einen Code und öffnet das Share-Sheet mit `https://<domain>/i/<code>`.
2. Ist die App beim Empfänger installiert, öffnet sie sich über den Universal Link bzw. App Link direkt auf dem Screen "Freundesanfrage von Ben – annehmen / ablehnen".
3. Ohne App öffnet sich die Landingpage mit dem Code und einem Store-Button.
   - Android: Der Code wird als Install-Referrer an den Play Store übergeben, und die App liest ihn beim ersten Start automatisch aus.
   - iOS: Der Klick auf den Button kopiert den Code in die Zwischenablage. Die App bietet beim Onboarding "Einladung einfügen" an. Den Code manuell eintippen geht auf beiden Plattformen.

**Check-in mit Push**
1. Die App speichert den Check-in; der Trigger rundet den Standort.
2. Ein Datenbank-Webhook ruft die Edge Function `send-push` auf.
3. Die Funktion ermittelt die Freunde und filtert aus:
   - private Einträge,
   - Freunde mit globalem Push-Aus,
   - Freunde, die dich stummgeschaltet haben,
   - Freunde in ihrer Ruhezeit.
4. Sie sendet an APNs und FCM. Der Text lautet "Ben trinkt gerade ein Helles im Biergarten X". Den Ortsnamen enthält er nur bei `exact`. Bei `approx` und `off` steht dort kein Ort ("Ben trinkt gerade ein Helles"), dafür braucht es auch keinen Geocoding-Dienst.

**Account löschen**
Einstellungen → "Account löschen" → Bestätigung. Die Edge Function `delete-account` löscht die Storage-Dateien und danach den Auth-User. Alles Weitere entfernen die Kaskaden in der Datenbank.

---

## 5. Ordnerstruktur

```
/
├─ app/                      Expo Router (Screens = Dateien)
│  ├─ _layout.tsx            Root: Provider, Auth-Weiche
│  ├─ (auth)/                Anmelden, Registrieren, Altersabfrage, Profil anlegen
│  ├─ (tabs)/                Feed, Karte, Freunde, Profil
│  ├─ checkin/               Eintrag-Flow (Modal), Kamera
│  ├─ i/[code].tsx           Einladungslink-Ziel
│  └─ settings/              Benachrichtigungen, Datenschutz, Account löschen
├─ src/
│  ├─ features/              auth, checkins, friends, invites, map, notifications, camera
│  │                         (je: api.ts, hooks.ts, components/, *.test.ts)
│  ├─ components/            gemeinsame UI-Bausteine
│  ├─ lib/                   supabase.ts, env.ts, location.ts, image.ts
│  ├─ theme/                 Farben, Typografie (eigenes Design)
│  └─ i18n/                  de.json
├─ supabase/
│  ├─ migrations/            SQL: Tabellen, RLS, Trigger, RPCs
│  ├─ functions/             send-push, delete-account
│  ├─ tests/                 pgTAP-Tests für RLS
│  └─ seed.sql               Testdaten für lokale Entwicklung
├─ web/                      Landingpage + .well-known/ (AASA, assetlinks.json)
├─ docs/                     PLAN.md, Entscheidungen, Datenschutzhinweis-Entwurf
├─ app.config.ts             Expo-Konfiguration, liest .env
├─ eas.json                  Build-Profile (development, preview, production)
├─ .env.example
└─ README.md
```

---

## 6. Meilensteine

Jeder Meilenstein ist lauffähig und getestet. Danach bekommst du eine Zusammenfassung mit Testanleitung für dein Handy.

| | Inhalt | Fertig, wenn |
|---|--------|--------------|
| **a** | Projekt-Setup, Supabase-Projekt (EU), Migrations-Grundgerüst, Auth (E-Mail, Apple, Google), Altersabfrage, Profil (Name, Avatar), Account löschen, Development Build über EAS, README | Du kannst dich auf deinem Handy registrieren, anmelden, das Profil bearbeiten und den Account löschen. Die RLS-Tests für `profiles` laufen grün. |
| **b** | Check-in-Formular (Kategorie, Name, Menge, Bewertung, Notiz, Sichtbarkeit), Schnellauswahl, eigener Verlauf, Feed (zunächst nur eigene Einträge) | Ein Eintrag lässt sich in unter 10 Sekunden anlegen und erscheint im Verlauf. |
| **c** | Freundesliste, Anfragen, Entfernen, Einladungscodes, Universal Links und App Links, Landingpage, Install Referrer (Android), Zwischenablage (iOS); Feed mit Einträgen der Freunde | Zwei Testgeräte werden über einen geteilten Link befreundet, mit und ohne installierte App. |
| **d** | Standort-Opt-in, Auswahl pro Eintrag (genau / ungefähr / aus), gespeicherte Orte, Karte mit eigenen und Freundes-Einträgen | Auf der Karte erscheinen die Einträge der Freunde. Ein `approx`-Eintrag ist nachweislich gerundet (Test). |
| **e** | Push-Tokens, Edge Function `send-push`, APNs- und FCM-Anbindung, globale und Pro-Freund-Stummschaltung, Ruhezeiten | Freund B bekommt einen Push, wenn A eincheckt, außer in der Ruhezeit oder wenn B stummgeschaltet hat. |
| **f** | Dual-Kamera (Multi-Cam, wo unterstützt, sonst nacheinander), Kompression, privater Upload, Anzeige groß/klein mit Tippen zum Tauschen | Ein Foto wird aufgenommen, komprimiert (Ziel unter 500 KB pro Bild) und von Freunden gesehen. Die Entscheidung ist in `docs/decisions/` dokumentiert. |
| **g** *(Vorschlag)* | Vorbereitung für den Store-Release: Datenschutzerklärung, App-Privacy-Angaben (iOS) und Data Safety (Android), Icons und Branding, Store-Texte | Bereit für TestFlight und den internen Play-Test. |

---

## 7. Datenschutz und Verantwortung (gilt für alle Meilensteine)

- Supabase-Projekt in der EU-Region; AVV mit Supabase abschließen (macht der Projektinhaber im Dashboard).
- Datensparsamkeit:
  - kein Geburtsdatum,
  - keine Telefonnummer,
  - kein Adressbuch-Upload,
  - Standort nur pro Eintrag und nur nach Opt-in,
  - EXIF-Daten (inklusive GPS) werden vor dem Upload entfernt; das prüfe ich mit einem Test.
- Fotos liegen in einem privaten Bucket und werden nur über zeitlich begrenzte Links ausgeliefert.
- Account- und Datenlöschung direkt in der App; Datenexport (Art. 20 DSGVO) als JSON ist ein Kandidat für Meilenstein g.
- Kein Anreiz zu viel Alkohol:
  - keine Zähler, Streaks, Ranglisten, Abzeichen oder Mengenstatistiken,
  - keine Trinkspiele,
  - die Kategorie "Alkoholfrei" ist gleichwertig,
  - in den Einstellungen ein Hinweis auf Hilfsangebote (z. B. die BZgA-Seite "Kenn dein Limit").
- Keine Secrets im Repo: `.env` steht in `.gitignore`, `.env.example` enthält nur Platzhalter. Server-Secrets (APNs-Key, FCM-Service-Account) liegen nur als Supabase-Secrets vor.

---

## 8. Risiken und offene technische Prüfungen

| Risiko | Umgang |
|--------|--------|
| VisionCamera v5 Multi-Cam ist auf Android geräteabhängig | Prüfung zur Laufzeit, Rückfall auf nacheinander (entschieden) |
| iOS-Einladung ohne installierte App hängt an der Zwischenablage oder manueller Eingabe | Code ist kurz und gut lesbar; manuelle Eingabe immer möglich |
| Der kostenlose Kachel-Dienst (VersaTiles) läuft ohne SLA und finanziert sich über Spenden | Die Kachel-URL ist konfigurierbar; bei Bedarf hosten wir selbst einen Deutschland- bzw. Europa-Ausschnitt (Abschnitt 2a) |
| Supabase Inc. ist ein US-Unternehmen, auch wenn die Daten in Frankfurt liegen | Supabase ist Open Source und lässt sich später selbst hosten (z. B. bei Hetzner), ohne die App umzubauen |
| Ob expo-image-manipulator EXIF zuverlässig entfernt | Test in Meilenstein f; falls nicht, Alternative |
| Lokale Supabase-Umgebung braucht Docker | README beschreibt beide Wege: lokal mit Docker oder direkt gegen ein Supabase-Entwicklungsprojekt |
