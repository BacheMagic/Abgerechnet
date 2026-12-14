# Design-System — Abgerechnet

> Schlanker Startpunkt, kein festes Branding. Kann später angepasst werden.
> Basis: Tailwind CSS + shadcn/ui (Standard-Komponenten, keine Eigenbauten).

## Grundsätze
- **Mobile First:** vor allem iPhone (Safari, als PWA). Desktop nur für Übersichten.
- **Festzelt-tauglich:** große Bedienelemente, gut lesbar bei schlechtem Licht und spät nachts.
- **Tonalität:** Du, locker, aus Kellnersicht.

## Farben
- **Dark Mode als Standard**, heller Modus umschaltbar.
- **Akzentfarbe:** Grün `#16A34A` (Tailwind `green-600`) für „abgerechnet / Geld“, primäre Buttons und positive Beträge.
- Sonst die shadcn/ui-Standardfarben (neutral).

## Typografie
- **Schrift:** Inter oder die Systemschrift.
- **Beträge:** groß und fett, mit Ziffern gleicher Breite (`tabular-nums`), damit sie sauber untereinanderstehen.

## Bedienelemente
- Eingabefelder und Buttons mindestens **48 px** hoch.
- Betragsfelder öffnen die Ziffern-Tastatur (`inputMode="decimal"`).

## Formate
- Deutsch: `1.234,56 €`, Datum `14.12.2026`, Uhrzeit `23:30`.
- Zeitzone Europe/Berlin.
