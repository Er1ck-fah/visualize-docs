<div align="center">

# Visualize

**Online-Druckerei mit mehreren Werkstätten — Ultranet Print SUARL, Kamerun**

Kunden konfigurieren ein Produkt, sehen den genauen Preis, gestalten es im Browser und bestellen bei einer oder mehreren Druckereien in einem einzigen Warenkorb.<br>
Jede Druckerei steuert Katalog und Bestellungen im Back-Office; die Plattform prüft die Werkstätten, behält eine Provision ein und zahlt sie aus.

[English](README.md) · [Français](README.fr.md) · **Deutsch**

![Next.js 16](https://img.shields.io/badge/Next.js-16-000?logo=nextdotjs)
![React 19](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white)
![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL-17-336791?logo=postgresql&logoColor=white)
![Prisma 7](https://img.shields.io/badge/Prisma-7-2d3748?logo=prisma&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ed?logo=docker&logoColor=white)
![CI](https://img.shields.io/badge/CI-lint%20%C2%B7%20types%20%C2%B7%20tests%20%C2%B7%20e2e-2ea44f?logo=githubactions&logoColor=white)

</div>

---

> **Dieses Repository enthält nur die Projektdokumentation.** Der Quellcode liegt in einem privaten Repository; die unten genannten Dateipfade beziehen sich darauf.

> **Stand — Dezember 2026.** Shop, Design-Editor, Back-Office und Marktplatz (Werkstätten, geteilte Bestellungen, Hauptbuch, Auszahlungen, Reklamationen, Statistiken) sind fertig und durch Tests abgedeckt. **Noch nicht in Betrieb:** Online-Zahlung per Mobile Money (Notch Pay, Händlerschlüssel stehen aus) und der Produktivbetrieb (Paket 8: Reverse Proxy, HTTPS, Sicherheits-Header). Siehe [Stand und Roadmap](#stand-und-roadmap).

## Auf einen Blick

| | |
|---|---|
| **Nutzer** | Kunden (Shop, FR · EN · DE), Teams der Druckereien (Back-Office, FR), Plattformbetreiber |
| **Geschäftsmodell** | Marktplatz: Die Plattform kassiert, behält eine bei der Bestellung festgeschriebene Provision und zahlt jede Werkstatt aus einem unveränderlichen Hauptbuch aus |
| **Technik** | Next.js 16 (App Router) · React 19 · TypeScript 6 strict · Tailwind 4 · Prisma 7 · PostgreSQL 17 · SeaweedFS (S3) · NextAuth 4 · zod 4 |
| **Betrieb** | Docker Compose, eine `.env` im Wurzelverzeichnis, kein Dienst auf seinem Standardport |
| **Qualität** | ESLint, `tsc` für jeden Workspace, 421 Unit-Tests (Vitest), 23 End-to-End-Abläufe (Playwright), alles in der CI |
| **Beträge** | Ganze CFA-Franc (XAF), Preise ohne MwSt., Sätze in Basispunkten |

## Inhalt

- [Umfang](#umfang)
- [Screenshots](#screenshots)
- [Architektur](#architektur)
- [Datenmodell](#datenmodell)
- [Sicherheit](#sicherheit)
- [Erste Schritte](#erste-schritte)
- [Konfiguration](#konfiguration)
- [Zugang zum Back-Office](#zugang-zum-back-office)
- [Entwicklung](#entwicklung)
- [Tests und CI](#tests-und-ci)
- [Betrieb](#betrieb)
- [Stand und Roadmap](#stand-und-roadmap)
- [Fehlerbehebung](#fehlerbehebung)
- [Projektaufbau](#projektaufbau)

## Umfang

- **Shop** — Katalog mit Filtern nach Kategorie, Druckerei, Stadt und Preis; Live-Preisrechner; kostenloser Design-Editor im Browser mit druckfertigem PDF (3 mm Beschnitt); ein Warenkorb für alle Druckereien; Kundenkonto mit Google- oder Facebook-Anmeldung; nichts, was ein Gast gestaltet hat, geht bei der Anmeldung verloren.
- **Back-Office** — Bestellwarteschlangen mit nur erlaubten Schritten, nummerierte Rechnungen, Erstattungen; Katalogverwaltung (Sammelaktionen und Massenpreise, Zeitplanung, Margensimulator, Verlauf mit Wiederherstellung, Prüfung, Mediathek); CMS des Shops (Slider, Seiten, Einstellungen, E-Mails); Team mit fünf Rollen, Zwei-Faktor-Pflicht für Administratoren.
- **Marktplatz** — Registrierung der Werkstätten mit Rechtsdokumenten und Steuerfristen, Datentrennung pro Werkstatt, geteilter Checkout, Provision, Hauptbuch und Auszahlungsläufe, Reklamationen mit Zahlungsrückhalt, Vertrauensabzeichen, Statistiken.

<details>
<summary><strong>Vollständige Funktionsliste</strong></summary>

**Shop (`apps/vitrine`)**

| | |
|---|---|
| **Katalog** | Kategorien und Typen, internationale Standardformate, Fotogalerien, Bücher in allen Formen; vertikaler Filter für alle Artikel (Kategorie, Druckerei, Stadt, Preis, Angebot, Express), entfernbare aktive Filter, Sortierung, „Mehr laden“, Schnellansicht, Suche nach Artikeln, Kategorien und Druckereien, zuletzt angesehen, „Oft zusammen bestellt“, verifizierte Kundenbewertungen, häufige Fragen, strukturierte Daten für Suchmaschinen, Partner, Animationen beim Scrollen |
| **Druckereien** | Seite „Unsere Druckereien“ mit Stadtfilter, eine Seite pro Druckerei (Titelbild, Logo, Vorstellung, Spezialgebiete, Artikel), „Gedruckt von“ bei jedem Artikel, Filter und Sortierung nach Druckerei in den Kategorien, Online-Anmeldung einer Werkstatt, „Meine Werkstatt“ im Back-Office, Erinnerungen und Sperrung bei steuerlichen Fristen |
| **Live-Preis** | Jede Option, Mengenstaffel oder Seitenzahl aktualisiert den Preis sofort; Nettopreise in CFA-Franc |
| **Aktionen** | Durchgestrichene Preise mit Start- und Enddatum, Gutscheincodes an der Kasse |
| **Express und Einrichtung** | Optionale Expressproduktion mit früherem Fertigstellungstermin; feste Einrichtungskosten pro Position |
| **Design-Editor** | Kostenlos und ohne Konto: Texte, Bilder, Formen, QR-Codes, Vorlagen; kursiv, unterstrichen, Abstände, Zeilenabstand, Kontur, Schatten, Deckkraft, Drehung, Ausrichtung auf der Seite, Spiegeln und Bildkorrekturen; Live-Vorschau des gedruckten Stücks; RGB-Druck-PDF mit 3 mm Beschnitt |
| **Bestellung** | Ein Warenkorb für alle Druckereien, eine Bestellung pro Druckerei; eigene Lieferzonen jeder Druckerei (ab einem Betrag kostenlos) oder Abholung dort; Barzahlung oder Mobile Money außerhalb der Website, von der Druckerei erfasst (Online-Mobile-Money über Notch Pay: Händlerschlüssel stehen noch aus) |
| **Kundenkonto** | E-Mail und Passwort, Google oder Facebook (Registrierung mit einem Klick, Schaltflächen nur bei gesetzten Schlüsseln); Zurücksetzen per E-Mail; Bestellungen, Designs, Profil, Adressen, angemeldete Geräte; Löschen deaktiviert das Konto nur, eine erneute Registrierung mit derselben Adresse stellt es samt Daten wieder her |
| **Nichts geht verloren** | Design und Warenkorb eines Gastes bleiben bei der Anmeldung erhalten, auch wenn das Konto auf einem anderen Gerät aktiviert wird |
| **Sprachen** | Französisch, Englisch und Deutsch, einschließlich Produktdaten und E-Mails |

**Back-Office (`apps/back-office`)**

| | |
|---|---|
| **Dashboard** | Umsatz, offene Bestellungen, Bestseller; Seitenleiste mit Live-Zähler „zu bearbeiten“, Bestellsuche |
| **Bestellungen** | Arbeitslisten, nur erlaubte Schritte, Dateien zum Download, EXPRESS-Kennzeichnung, Zahlungen am Schalter, lückenlos nummerierte PDF-Rechnungen, Erstattungen, interne Notizen |
| **Katalog** | Produkte, Optionen, Aufpreise, Mengenrabatte, Mindest-/Höchst-/Schrittmengen, Produktionszeit, Fotogalerie, Aktionspreis, häufige Fragen pro Artikel in drei Sprachen; Artikelliste mit Suche, Filtern (Kategorie, Status, ohne Foto, fehlende Übersetzung oder Produktionszeit) und Sortierung (Umsatz und Aufrufe der letzten 30 Tage, Vollständigkeit), Sammelaktionen (online oder offline stellen, Kategorie ändern, Aktion anwenden oder entfernen), Vollständigkeitsanzeige mit Checkliste auf jeder Artikelseite, Duplizieren mit einem Klick (Optionen, Mengenrabatte und Fotos inklusive, offline), Massenpreise per Prozentsatz mit Rundung oder per CSV-Datei (Export, Bearbeitung, Re-Import), Aufpreise der Optionen inklusive, immer mit Vorschau vor dem Anwenden und protokolliert; Vorschau eines Offline-Artikels im Shop per signiertem Link, geplante Veröffentlichung, Selbstkosten und Preis- und Margensimulator (inklusive Provision), Änderungsverlauf pro Artikel mit Wiederherstellung einer Version; Prüfung neuer Marktplatz-Artikel durch die Plattform, vorübergehende Pause mit Hinweis im Shop, Mediathek (Ordner, Alternativtext, „verwendet in…", überall ersetzen) und Reihenfolge von Artikeln und Kategorien per Drag-and-drop |
| **Bewertungen** | Prüfung der Kundenbewertungen (veröffentlichen, ablehnen, öffentliche Antwort), je Druckerei |
| **Geschwindigkeit** | Core Web Vitals echter Besucher (75. Perzentil, Telefon und Computer, langsamste Seiten) |
| **Aktionen** | Gutscheincodes (% oder Betrag, Zeitraum, Mindestwert, Nutzungsgrenzen, Kategorien) mit Nutzung und Umsatz pro Code |
| **Startseite** | Slider oben: Reihenfolge, Sichtbarkeit, Kategorien, freie Angebote mit Foto und Übersetzungen, Laufzeit |
| **Shop-Einstellungen** | Kontaktdaten, Öffnungszeiten, Texte in drei Sprachen, Lieferzonen, Firmenangaben und MwSt., soziale Medien, Kunden-E-Mails mit Testversand |
| **Team** | Fünf Rollen (Administrator, Operator, Grafiker, Kassierer, Katalogverwalter), Zwei-Faktor-Authentifizierung für Administratoren verpflichtend, Einladungen per E-Mail, persönliche Benachrichtigungen (neue Bestellung, Zahlung, Stornierung) |
| **Werkstätten** | Marktplatz: Partnerdruckereien anlegen, freigeben, begründet ablehnen, sperren und reaktivieren (E-Mail bei jeder Entscheidung), Pflichtunterlagen schon bei der Anlage (Handelsregister, Steuerkarte, steuerliche Unbedenklichkeitsbescheinigung, letzte Steuerquittung, Ausweis des Geschäftsführers), einzeln geprüft, mit Gültigkeitsdatum der Steuerbelege – ohne vollständige Unterlagen keine Freigabe –, Provision, Auszahlungskonto, Mitglieder und Inhaber; jede Werkstatt sieht nur ihre eigenen Artikel, Bestellungen, Zahlungen und Gutscheine, mit Umschalter für Personen mit mehreren Werkstätten |
| **Auszahlungen** | Unveränderliches Hauptbuch je Werkstatt (Verkauf, Provision, Erstattung, Auszahlung, begründete Korrektur); ein Verkauf wird 7 Tage nach der Lieferung auszahlbar, ab 5 000 XAF; die Plattform stellt einen Auszahlungslauf zusammen (CSV-Datei für Mobile-Money- oder Banksammelzahlungen), erfasst je Transaktion die Referenz oder das Scheitern (der Betrag fließt zurück ins Guthaben), die Werkstatt erhält eine E-Mail; monatlicher PDF-Kontoauszug; monatlicher Abgleich zwischen Eingängen und Hauptbuch; ein vor weniger als 7 Tagen geändertes Auszahlungskonto wird vor dem Versand markiert |
| **Vertrauen** | Jede Bestellung speichert ihr zugesagtes Datum (Werktage Montag bis Samstag, Express inklusive) und den Zeitpunkt der Fertigstellung; der Kunde meldet ein Problem mit einer bezahlten Bestellung bis 14 Tage nach der Lieferung, tauscht sich auf der Bestellseite mit Druckerei und Plattform aus (E-Mail bei jeder Antwort), und die Plattform entscheidet (Erstattung im Hauptbuch, gütliche Einigung, Ablehnung) – solange die Reklamation offen ist, wird der Verkauf nicht ausgezahlt; Bewertung der Druckerei aus veröffentlichten Bewertungen, Termintreue, Abzeichen „Empfohlen“ und Rangfolge auf der Druckereiseite; Vertrauenskarte in „Meine Werkstatt“ mit den fehlenden Voraussetzungen |
| **Statistiken** | Seite „Statistiken“ jeder Druckerei über 30 Tage, 3 Monate oder 12 Monate, verglichen mit dem Vorzeitraum: Umsatz, netto nach Provision, bezahlte Bestellungen, durchschnittlicher Warenkorb, Umsatzkurve nach Tag, Woche oder Monat, Verkäufe nach Kategorie, neue und wiederkehrende Kunden, Lieferung oder Abholung, Termintreue, durchschnittliche Fertigungszeit und aktuell verspätete Bestellungen, Bewertung, Erstattungen und Reklamationen; Tabelle pro Artikel mit Aufrufen der Produktseite (ein anonymer Tageszähler) und Konversion, CSV-Export. Gesamtübersicht für die Plattform: Volumen, Provision, aktive, neue und wartende Druckereien, Volumen nach Stadt und Vergleichstabelle aller Druckereien, jede mit eigenen Statistiken |
| **Änderungsprotokoll** | Wer hat was wann geändert, mit Vorher- und Nachher-Werten |

</details>

## Screenshots

<table>
<tr><td width="50%" valign="top"><img src="docs/captures/vitrine-accueil.png" alt="Shop — Startseite"><br><sub>Shop — Startseite</sub></td><td width="50%" valign="top"><img src="docs/captures/vitrine-produit.png" alt="Produktseite mit Live-Preis"><br><sub>Produktseite mit Live-Preis</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/captures/vitrine-editeur.png" alt="Design-Editor mit Druckvorschau"><br><sub>Design-Editor mit Druckvorschau</sub></td><td width="50%" valign="top" align="center"><img src="docs/captures/vitrine-mobile.png" alt="Produktseite auf dem Handy" width="230"><br><sub>Produktseite auf dem Handy</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/captures/bo-tableau-de-bord.png" alt="Back-Office — Dashboard"><br><sub>Back-Office — Dashboard</sub></td><td width="50%" valign="top"><img src="docs/captures/bo-commandes.png" alt="Bestellwarteschlangen"><br><sub>Bestellwarteschlangen</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/captures/bo-statistiques.png" alt="Statistik der Werkstatt"><br><sub>Statistik der Werkstatt</sub></td><td width="50%" valign="top"><img src="docs/captures/bo-prix-en-masse.png" alt="Massenpreise: Vorschau mit Options-Aufpreisen"><br><sub>Massenpreise: Vorschau mit Options-Aufpreisen</sub></td></tr>
</table>

<sub>Aufgenommen in der lokalen Umgebung mit den Demo-Daten.</sub>

## Architektur

```mermaid
flowchart LR
  C[Browser des Kunden] -->|HTTPS| V[Shop<br>Next.js]
  S[Team der Druckerei] -->|HTTPS| B[Back-Office<br>Next.js]
  V --> K[packages/backend<br>Geschäftsregeln]
  B --> K
  B -. geplante Aufgaben<br>jede Minute .-> B
  K --> P[(PostgreSQL 17)]
  K --> F[(SeaweedFS<br>S3-Dateien)]
  K --> M[SMTP<br>E-Mails]
  X[Backup-Dienst] -. täglich .-> P
  X -. täglich .-> F
```

### Zentrale Entscheidungen

| Entscheidung | Warum |
|---|---|
| **Geschäftsregeln liegen nur in `packages/backend`** (`server/` nur serverseitig, `shared/` rein und browsertauglich) | Shop und Back-Office können nicht auseinanderlaufen; die beiden Apps importieren sich nie gegenseitig |
| **Der Server rechnet jeden Betrag neu** unter Zeilensperre (`SELECT … FOR UPDATE`), bevor Bestellung oder Warenkorb gespeichert werden | Der Browser zeigt nur an; manipulierte Anfragen ändern nicht, was berechnet wird |
| **Ganzzahlige Beträge, Sätze in Basispunkten** | Keine Gleitkomma-Rundung bei Preisen, Provisionen oder MwSt. |
| **Unveränderliches Hauptbuch, durch einen Datenbank-Trigger erzwungen** | Auszahlungen sind prüfbar; Korrekturen sind neue, begründete Buchungen, nie Änderungen |
| **Provision wird auf der Bestellung festgeschrieben** | Ein geänderter Satz schreibt vergangene Verkäufe nie um |
| **Inhalts-Cache mit einer Version, die Datenbank-Trigger erhöhen** | Shopseiten kommen aus dem Cache und aktualisieren sich, sobald sich Katalog oder Einstellungen ändern, ohne manuelles Leeren |
| **Geplante Aufgaben laufen im Back-Office** (`instrumentation.ts` ruft HMAC-geschützte Routen auf) | Kein zusätzlicher Cron-Container; geplante Veröffentlichungen jede Minute, Steuerfristen alle sechs Stunden |
| **Eine `.env`, keine Standardports** | Ein Ort für alle Einstellungen; keine Konflikte mit anderen lokalen Umgebungen |
| **Konten werden deaktiviert, nie gelöscht** | Bestellungen, Rechnungen und Hauptbuch behalten ihre Historie; eine erneute Registrierung reaktiviert das Konto |

## Datenmodell

| Bereich | Wichtigste Entitäten |
|---|---|
| Identität | `User`, `Account`, `Session`, `PasswordToken`, `LoginFailure` |
| Marktplatz | `Workshop`, `WorkshopMember`, `WorkshopDocument` |
| Katalog | `Category`, `Subcategory`, `Product`, `ProductOption`, `PriceTier`, `File` (Medien), `Review`, `ProductView` |
| Gestaltung | `Design` (Editor-Dokument, bleibt bei der Anmeldung erhalten) |
| Verkauf | `Cart`, `CartItem`, `Checkout` (eine Zahlung) → eine `Order` pro Werkstatt → `OrderItem`, `OrderStatusHistory`, `Payment`, `PromoCode` |
| Geld | `LedgerEntry` (unveränderlich), `PayoutBatch`, `Payout` |
| Vertrauen | `Dispute`, `DisputeMessage` |
| Plattform | `SiteSettings`, `Page`, `ContentVersion`, `AuditLog`, `OutboundMessage`, `WebhookEvent`, `WebVital` |

Das Schema steht in `packages/backend/prisma/schema.prisma`; jede Änderung wird als geprüfte SQL-Migration ausgeliefert.

## Sicherheit

- **Passwörter** mit scrypt (N = 2¹⁵) abgeleitet und in konstanter Zeit verglichen; 5 Fehlversuche in 15 Minuten sperren die Adresse.
- **Zwei-Faktor-Authentifizierung** (TOTP) für Administratoren Pflicht, mit zehn Einmal-Wiederherstellungscodes.
- **Berechtigungen auf dem Server**: Jede Seite und Aktion im Back-Office läuft durch eine Berechtigungsprüfung; jede Abfrage ist auf die aktuelle Werkstatt beschränkt; Plattformrechte gelten nur aus der Betreiber-Werkstatt.
- **Signierte Links und Aufgabenaufrufe** mit HMAC-SHA-256 und Vergleich in konstanter Zeit (Produktvorschau, geplante Aufgaben).
- **Geheimnisse** (Datenbank, Speicher, Anmeldung, Zahlungsschlüssel) nur in `.env`, nie in der Datenbank oder im Repository; Logs maskieren sensible Felder.
- **Uploads** sind größenbegrenzt und liegen in S3-kompatiblem Speicher; Kundendateien sind privat, öffentliche Bilder werden als skalierte Varianten ausgeliefert.
- **Offen für den Produktivbetrieb (Paket 8):** Reverse Proxy mit HTTPS, Sicherheits-Header, Ratenbegrenzung, Prüfung nach OWASP ASVS L2.

## Erste Schritte

Voraussetzungen: Docker mit Compose; Node.js ≥ 22.12 für Tests und Werkzeuge.

```bash
cp .env.example .env     # POSTGRES_PASSWORD, STORAGE_SECRET_KEY, NEXTAUTH_SECRET setzen (mind. 32 Zeichen)
docker compose up --build --watch
```

| Dienst | Adresse | Variable |
|---|---|---|
| Shop | http://localhost:4310 | `VITRINE_PORT` |
| Back-Office | http://localhost:4318 | `BACKOFFICE_PORT` |
| Test-Postfach (Mailpit) | http://localhost:4314 | `MAILPIT_UI_PORT` |
| PostgreSQL | 127.0.0.1:4311 | `POSTGRES_PORT` |
| S3-Speicher | http://localhost:4312 | `STORAGE_PORT` |

`compose.override.yml` (wird automatisch geladen) startet beide Apps im Entwicklungsmodus mit Dateisynchronisation und öffnet Ports nur auf `127.0.0.1`. Beim ersten Start wird ein Startkatalog mit Produkten von Ultranet Print geladen. `docker compose -f compose.yml up --build` startet die Produktions-Images.

## Konfiguration

Alles steht in einer `.env` im Wurzelverzeichnis (Vorlage: `.env.example`). Im Back-Office geänderte Shop-Einstellungen (Name, Telefon, Öffnungszeiten, Lieferung, MwSt., Texte) überschreiben die `.env` ohne neues Deployment; ein leeres Feld übernimmt den Wert aus der `.env`.

| Gruppe | Variablen |
|---|---|
| Adressen, Ports, Laufzeit | `VITRINE_URL`, `BACKOFFICE_URL`, `*_PORT`, `BUSINESS_TIMEZONE`, `LOG_LEVEL` |
| Datenbank und Speicher | `POSTGRES_*`, `STORAGE_*`, `UPLOAD_MAX_MB`, `EXPORT_MAX_MB`, `DOCUMENT_MAX_MB` |
| Verkaufsvorgaben | `CURRENCY`, `TAX_RATE_BPS`, `DELIVERY_FEE`, `PICKUP_ADDRESS`, `CONTACT_PHONE`, `OPENING_HOURS` |
| Anmeldung und Nachrichten | `NEXTAUTH_SECRET`, `GOOGLE_CLIENT_*`, `FACEBOOK_CLIENT_*`, `SMTP_*`, `EMAIL_FROM`, `MESSAGING_PROVIDER` |
| Zahlung | `NOTCHPAY_*`, `STRIPE_*` |
| Sicherungen | `BACKUP_HOUR`, `BACKUP_KEEP_DAYS` |

Die Google- und Facebook-Schaltflächen erscheinen nur, wenn ihre Schlüssel gesetzt sind.

## Zugang zum Back-Office

1. `config/equipe.example.json` nach `config/equipe.json` kopieren (von git ignoriert) und das Team mit `ADMIN`, `OPERATOR`, `DESIGNER`, `CASHIER` oder `CATALOG_MANAGER` eintragen.
2. `docker compose run --rm migrate npm run staff -- --fichier` ausführen.
3. Jedes neue Mitglied erhält eine Einladung per E-Mail, um sein Passwort zu wählen.

| Rolle | Umfang |
|---|---|
| Operator | Dashboard; Bestellungen: Dateien, Produktion und Zahlungen |
| Grafiker | Bestellungen: Dateien und Produktion, keine Zahlungen |
| Kassierer | Bestellungen: Zahlungen und Umsatz, keine Produktionsänderungen |
| Katalogverwaltung | Produkte, Preise und Aktionen, keine Bestellungen |
| Administrator | Die gesamte Werkstatt, einschließlich Team und Protokoll |

Telefon verloren und kein Wiederherstellungscode mehr: `docker compose run --rm migrate npm run staff -- --sans-2fa name@example.com`.

## Entwicklung

| Befehl | Zweck |
|---|---|
| `npm run lint` · `npm run typecheck` · `npm test` | Statische Prüfungen und Unit-Tests (im Wurzelverzeichnis ausführen) |
| `npm run e2e` | Playwright-Abläufe gegen die laufende Umgebung |
| `npm run db:migrate` | Migration aus einer Schemaänderung erzeugen (Entwicklung) |
| `npm run db:deploy` · `npm run db:generate` | Migrationen anwenden · Prisma-Client neu erzeugen |
| `docker compose exec back-office npm run db:demo` | Demo-Bestellungen für das Dashboard |

Konventionen:

- Eine Geschäftsregel gehört nach `packages/backend`, mit Unit-Test; die Apps zeigen sie nur an und rufen sie auf.
- Shop-Texte sind über ihre französische Fassung verschlüsselt; eine fehlende Übersetzung ist ein Typfehler, eine ungenutzte lässt die Tests scheitern.
- Back-Office-Formulare liefern einen typisierten Zustand; eine Aktion, die ihre eigene Zeile entfernt, leitet mit einem kurzen Statuscode um, der als Banner erscheint.
- Schemaänderungen: Migration schreiben, dann Abweichungen prüfen mit `npx prisma migrate diff --from-config-datasource --to-schema prisma/schema.prisma --script` (leere Migration erwartet).
- Details: [Entwicklerhandbuch](docs/DEVELOPPEMENT.md) (auf Französisch).

## Tests und CI

| Ebene | Werkzeug | Abdeckung |
|---|---|---|
| Unit | Vitest — 26 Dateien, 421 Tests | Preise, Aktionen, Lieferung, Hauptbuch, Berechtigungen, Passwörter, CSV-Import, Katalogregeln, Übersetzungen |
| End-to-End | Playwright — 23 Szenarien | Echte Abläufe: Registrierung, Gestaltung, Checkout über mehrere Werkstätten, Bestellbearbeitung, Auszahlungen, Reklamationen, Katalogprüfung, Rollen, Shop-Geschwindigkeit |
| CI | GitHub Actions (`ci.yml`) | `check` (Lint, Typen, Unit), `production-images` (baut und startet die Produktions-Images), `e2e` (komplette Umgebung) |

End-to-End-Tests mit einem Worker ausführen (`npx playwright test --workers=1`): Sie teilen sich eine Datenbank.

## Betrieb

| Aufgabe | Befehl |
|---|---|
| Jetzt sichern | `docker compose run --rm --no-deps backup maintenant` |
| Wiederherstellen (überschreibt alles, fragt nach) | `./scripts/backup/restore.sh backups/<date>` |
| Zustand | `GET /api/health` in jeder App (prüft die Datenbank; dient dem Container-Healthcheck) |
| Logs | `docker compose logs -f vitrine back-office` (strukturiert, sensible Felder maskiert) |

Der Dienst `backup` sichert Datenbank und Dateien täglich nach `./backups/<date>/` mit SHA-256-Prüfsummen und behält 14 Tage — diesen Ordner außerhalb des Servers aufbewahren. Geplante Aufgaben laufen im Back-Office: geplante Veröffentlichungen und Pausenende jede Minute, Steuerfristen der Werkstätten alle sechs Stunden.

## Stand und Roadmap

| Bereich | Stand |
|---|---|
| Shop, Editor, Warenkorb, Kundenkonto | Fertig |
| Back-Office, CMS, Team, Protokoll | Fertig |
| Marktplatz: Werkstätten, geteilte Bestellungen, Hauptbuch, Auszahlungen, Reklamationen, Statistiken | Fertig (Auszahlungen manuell aus einem CSV-Lauf) |
| Katalogwerkzeuge: Massenpreise mit Options-Aufpreisen, Zeitplanung, Verlauf, Prüfung, Mediathek | Fertig |
| Online-Zahlung — Mobile Money über Notch Pay (Paket 6) | Händlerschlüssel stehen aus; bis dahin erfasst jede Werkstatt Bar- oder externe Zahlungen |
| Produktivbetrieb (Paket 8): Proxy, HTTPS, Header, Ratenbegrenzung, Deployment aus der CI mit Rollback | Offen |
| Mediathek: manueller Zuschnitt, Bilder der Seiten | Offen |

Vollständiger Plan und Entscheidungsprotokoll: [`docs/PLAN.md`](docs/PLAN.md) (auf Französisch).

## Fehlerbehebung

| Symptom | Ursache und Lösung |
|---|---|
| Langsame Seiten oder E2E-Timeouts in der Entwicklung | Die Apps laufen im Entwicklungsmodus in der Docker-VM; fehlt der VM Speicher (Swap prüfen), WSL/Docker mehr Speicher zuweisen. Der Datenbank-Pool übersteht kurze Hänger bereits. |
| `Cannot read properties of undefined (reading 'config')` in Vitest | Modul-Cache von Vitest auf der Festplatte, in `vitest.config.ts` deaktiviert — neueste Version holen |
| Ein Port ist belegt | Den passenden `*_PORT` in `.env` ändern; kein Dienst nutzt Standardports |
| Keine E-Mail kommt an | In der Entwicklung landen alle Nachrichten in Mailpit (http://localhost:4314) |

## Projektaufbau

| Ordner | Inhalt |
|---|---|
| `apps/vitrine` | Öffentlicher Shop |
| `apps/back-office` | Verwaltung der Werkstätten und der Plattform |
| `packages/backend` | Prisma-Schema und Migrationen, Geschäftsregeln, Anmeldung, E-Mails, Dateien, Druck-PDFs |
| `packages/ui` | Gemeinsames Theme und Komponenten |
| `e2e` | Playwright-Abläufe |
| `scripts/backup` | Sicherung und Wiederherstellung |
| `docs` | [Plan](docs/PLAN.md), [Entwicklerhandbuch](docs/DEVELOPPEMENT.md), [Fotorichtlinien](docs/PHOTOS.md) |

---

<sub>Dokumentation zur Ansicht veröffentlicht; der Quellcode ist privat. © Ultranet Print SUARL — alle Rechte vorbehalten.</sub>
