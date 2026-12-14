# Product Requirements Document — Abgerechnet

> Ausführliches Briefing mit Fachkonzept und Rechenbeispiel: [`docs/PROJECT_BRIEF.md`](PROJECT_BRIEF.md)

## Vision
Abgerechnet ersetzt Zettel und Excel bei der Schichtabrechnung von Volksfest-Kellnern. Die App rechnet die Schicht für das ganze Team fehlerfrei auf den Cent ab, zeigt den echten Stundenlohn und am Jahresende, was man verdient und gearbeitet hat. Ziel ist der Praxistest mit dem eigenen Team in der Saison 2027.

## Target Users
- **Volksfest-Kellner:** Sie sind nur am Umsatz beteiligt (meist 8–9 %). Nach einer langen Schicht wollen sie schnell und korrekt wissen, was ihnen zusteht. Pain Points: Zettelwirtschaft, Rechenfehler, unbekannter Stundenlohn, kein Jahresüberblick.
- **Team-Verantwortliche:** Sie rechnen die Schicht für das ganze Team ab und teilen gleichmäßig oder nach Stunden auf. Pain Points: viele Einzelbeträge, Aufteilung, Nachvollziehbarkeit.
- **Gelegenheits-Kellner:** Sie wollen einen einfachen Überblick über wenige Einsätze, ohne eigenes Excel.

## Core Features (Roadmap)

| Priority | Feature | Status |
|----------|---------|--------|
| P0 (MVP) | PROJ-1 Supabase-Grundsetup | Roadmap |
| P0 (MVP) | PROJ-2 Abrechnungslogik (Rechenmodul) | Architected |
| P0 (MVP) | PROJ-3 Konto & Anmeldung | Roadmap |
| P0 (MVP) | PROJ-4 Fest anlegen | Roadmap |
| P0 (MVP) | PROJ-5 Team verwalten | Roadmap |
| P0 (MVP) | PROJ-6 Schicht abrechnen | Roadmap |
| P0 (MVP) | PROJ-7 Abrechnungsverlauf | Roadmap |
| P0 (MVP) | PROJ-8 Team-Einladung | Roadmap |
| P0 (MVP) | PROJ-9 Jahresübersicht | Roadmap |
| P0 (MVP) | PROJ-10 PWA (Home-Bildschirm) | Roadmap |
| P1 | PROJ-11 Offline-Eingabe | Roadmap |
| P1 | PROJ-12 Rechtliches & Datenschutz | Roadmap |
| P1 | PROJ-13 Export (PDF/CSV) | Roadmap |
| P2 | PROJ-14 Spende erfassen | Roadmap |
| P2 | PROJ-15 Einmalkauf | Roadmap |

Details, Abhängigkeiten und Reihenfolge: [`features/INDEX.md`](../features/INDEX.md)

## Success Metrics
- Die App wird in der Saison 2027 im eigenen Team für alle Schichten eingesetzt.
- 0 Rechenfehler: Alle Testabrechnungen stimmen mit den alten Zetteln überein (Probe vor der Saison).
- Eine Team-Abrechnung dauert unter 5 Minuten.
- Die Jahresübersicht 2027 ist am Saisonende vollständig, ohne Nacharbeit.

## Constraints
- **Zeitplan:** Saisonstart etwa Mitte April 2027. Meilensteine siehe Briefing, Abschnitt 10.
- **Team:** eine Person (Gründer, selbst Kellner) mit Claude Code. Das eigene Kellner-Team testet.
- **Budget:** nur kostenlose Stufen in der Testphase (Vercel Hobby, Supabase Free, Sentry Free).
- **Backend:** Supabase in der EU-Region (Postgres, Auth mit Magic Link, Row-Level-Security).
- **Plattform:** Web-App als PWA, Mobile First, vor allem iPhone/Safari. Deutsch, Euro, Zeitzone Europe/Berlin; Schichten über Mitternacht müssen korrekt zählen.
- **Abrechnungslogik:** reines TypeScript-Modul ohne DB- oder UI-Abhängigkeit, vollständig mit Unit-Tests abgesichert.
- **Geldbeträge:** immer in Cent als Ganzzahl speichern und rechnen.
- **Rundung:** Anteile werden auf den Cent abgerundet, der Rest geht in die **Spendenkasse** des Teams. Anteile + Spendenkasse = Gewinn.
- **Steuer:** Pro Fest wird nur die Lohnsteuer-Variante gespeichert („Pauschal durch Arbeitgeber, 25 %“ oder „Individuell nach Lohnsteuerklasse“). Sie hat keinen Einfluss auf die Berechnung.
- **Team-Modell:** Ein Team gehört zu einem Fest und ist der Personen-Pool. Pro Schicht wird ausgewählt, wer dabei war. Mitglieder können ohne Konto (nur Name) geführt werden. Eine Person ist pro Fest in höchstens einem Team.
- **Datenschutz:** Es sind Einkommensdaten. Teammitglieder sehen sie nur für das gemeinsame Fest; die Datenbank liegt in der EU.
- **Design-System:** siehe [`docs/design-system.md`](design-system.md).

## Non-Goals
Im MVP ausdrücklich **nicht** enthalten:
- Lohnsteuerberechnung (nur die Variante wird gespeichert)
- Lohnabrechnung oder Abrechnung für Festwirt bzw. Arbeitgeber
- Kassensystem, Bonierung, Bestellaufnahme
- Schichtplanung
- Bezahlung bzw. Einmalkauf (MVP und Testsaison sind kostenlos)
- Export als PDF oder CSV (P1, nach der Saison)
- Native App im App Store oder bei Google Play
- Mehrsprachigkeit
- Erfassen, ob die Spendenkasse gespendet wurde (P2)
