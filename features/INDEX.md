# Feature Index

> Central tracking for all features. Updated by skills automatically.

## Status Legend
- **Roadmap** - `/init` done, feature identified in feature map, no spec file yet
- **Planned** - `/write-spec` done, full spec written, architecture not yet designed
- **Architected** - `/architecture` done, tech design approved, ready to build
- **In Progress** - `/frontend` or `/backend` active or completed, not yet in QA
- **In Review** - `/qa` active, testing in progress
- **Approved** - `/qa` passed, no critical/high bugs, ready to deploy
- **Deployed** - `/deploy` done, live in production

## Features

| ID | Feature | Description | Priority | Dependencies | Status | Spec | Created |
|----|---------|-------------|----------|--------------|--------|------|---------|
| PROJ-1 | Supabase-Grundsetup | Projekt in der EU-Region, Umgebungsvariablen, Datenbankschema in Grundzügen, Auth-Konfiguration | P0 | None | Roadmap | – | 2026-12-14 |
| PROJ-2 | Abrechnungslogik | Rechenmodul (reines TS): Gewinn aus Bargeld, EC-Belegen, Gutscheinen und Zahlung an den Wirt bzw. Schlüsselguthaben, Aufteilung gleichmäßig/nach Stunden, Spendenkasse, Beteiligung vs. Trinkgeld, Stundenlohn; Unit-Tests | P0 | None | Architected | [PROJ-2](PROJ-2-abrechnungslogik.md) | 2026-12-14 |
| PROJ-3 | Konto & Anmeldung | Registrierung und Login per Magic Link, Abmelden | P0 | PROJ-1 | Roadmap | – | 2026-12-14 |
| PROJ-4 | Fest anlegen | Fest mit Einstellungen (Beteiligung %, Abrechnungsart, Steuervariante, Standard-Aufteilung) und Speisekarte (Verkaufspreise, Beteiligung in % oder €, Einkaufspreis), Gutscheinarten mit Stückwert | P0 | PROJ-1, PROJ-3 | Roadmap | – | 2026-12-14 |
| PROJ-5 | Team verwalten | Team pro Fest als Personen-Pool; Mitglieder auch nur mit Namen, ohne Konto | P0 | PROJ-4 | Roadmap | – | 2026-12-14 |
| PROJ-6 | Schicht abrechnen | Schicht erfassen, Teilnehmer auswählen, Zahlen eingeben, Ergebnis sehen, speichern | P0 | PROJ-2, PROJ-5 | Roadmap | – | 2026-12-14 |
| PROJ-7 | Abrechnungsverlauf | Gespeicherte Schichten ansehen, korrigieren, löschen; Stand der Spendenkasse pro Fest | P0 | PROJ-6 | Roadmap | – | 2026-12-14 |
| PROJ-8 | Team-Einladung | Einladungslink; beim Beitritt werden bisherige Anteile dem Konto zugeordnet | P0 | PROJ-3, PROJ-5 | Roadmap | – | 2026-12-14 |
| PROJ-9 | Jahresübersicht | Verdienst, Stunden, Ø-Stundenlohn pro Jahr; Beteiligung und Trinkgeld getrennt | P0 | PROJ-6, PROJ-8 | Roadmap | – | 2026-12-14 |
| PROJ-10 | PWA | App auf dem Home-Bildschirm, App-Icon, Vollbild | P0 | None | Roadmap | – | 2026-12-14 |
| PROJ-11 | Offline-Eingabe | Abrechnen ohne Netz, Synchronisieren, sobald wieder Netz da ist | P1 | PROJ-6, PROJ-10 | Roadmap | – | 2026-12-14 |
| PROJ-12 | Rechtliches & Datenschutz | Impressum, Datenschutzerklärung, Konto löschen | P1 | PROJ-3 | Roadmap | – | 2026-12-14 |
| PROJ-13 | Export | Jahresübersicht bzw. Abrechnungen als PDF oder CSV | P1 | PROJ-9 | Roadmap | – | 2026-12-14 |
| PROJ-14 | Spende erfassen | Festhalten, wann die Spendenkasse gespendet wurde | P2 | PROJ-7 | Roadmap | – | 2026-12-14 |
| PROJ-15 | Einmalkauf | Bezahlte Freischaltung | P2 | PROJ-3 | Roadmap | – | 2026-12-14 |

## Recommended Build Order
1. **PROJ-2** Abrechnungslogik (parallel zu PROJ-1): Herzstück und größtes Risiko, braucht keine Datenbank
2. **PROJ-1 → PROJ-3 → PROJ-4 → PROJ-5 → PROJ-6 → PROJ-7**: Einzelabrechnung funktioniert (M2, Ende Januar 2027)
3. **PROJ-8 → PROJ-9**: Team und Jahresübersicht (M3/M4)
4. **PROJ-10 → PROJ-11**: PWA und Offline (M4/M5, März 2027)
5. **PROJ-12** vor der Testsaison (Einkommensdaten anderer Personen)
6. Danach: PROJ-13, PROJ-14, PROJ-15

## Next Available ID: PROJ-16
