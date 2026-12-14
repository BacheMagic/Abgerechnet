# Projekt-Briefing: Abgerechnet

> **Status:** Entwurf
> **Version:** 0.1 · **Datum:** 2026-12-14 · **Verantwortlich:** <Name>
>
> Hinweis: Felder in `<…>` ausfüllen. Abschnitte, die (noch) nicht zutreffen, mit „n/a“ markieren statt löschen – so bleibt sichtbar, was bewusst ausgeklammert wurde.

---

## 1. Überblick

| Feld | Inhalt |
|---|---|
| **Projektname** | Abgerechnet |
| **Elevator Pitch (1 Satz)** | Für Kellner auf Volksfesten, die ihre Schichten heute auf Zetteln oder in Excel abrechnen, ist Abgerechnet eine App, die die Schichtabrechnung für das ganze Team übernimmt, den echten Stundenlohn ausrechnet und am Jahresende zeigt, wie viel man verdient und gearbeitet hat. |
| **Projekttyp** | Neues Produkt, MVP |
| **Geplanter Start / Launch** | Start: offen / Test-Ziel: kommende Bediensaison (Termin offen) |
| **Stakeholder** | Gründer, selbst als Kellner tätig (Product Owner und erster Nutzer) |

## 2. Problem & Ziel

### 2.1 Problemstellung
Kellner auf Volksfesten werden meist ausschließlich über eine Umsatzbeteiligung bezahlt. Nach jeder Schicht muss abgerechnet werden, oft für ein ganzes Team. Das passiert heute von Hand auf Zetteln oder in Excel. Das ist fehleranfällig und kostet Zeit nach einer langen Schicht. Außerdem weiß kaum jemand, wie hoch sein tatsächlicher Stundenlohn ist und was er übers Jahr verdient und gearbeitet hat, denn die Zettel gehen verloren oder liegen verstreut.

### 2.2 Ziele
- **Geschäftsziel:** Die App in der kommenden Bediensaison selbst und im eigenen Team im Echtbetrieb testen. Langfristige Ziele sind noch offen.
- **Nutzerziel:** Die Schichtabrechnung für das ganze Team ist schnell und fehlerfrei erledigt. Der eigene Stundenlohn und der Jahresüberblick sind jederzeit sichtbar.
- **Technisches Ziel:** Ein stabiles MVP, das auch unter Festzelt-Bedingungen funktioniert (Handy, schlechtes Netz, spät nachts). *(Annahme, bitte prüfen)*

### 2.3 Erfolgskriterien (KPIs)
| KPI | Zielwert | Messmethode |
|---|---|---|
| Testbetrieb in der Saison | App wird in der kommenden Saison im eigenen Team eingesetzt | Eigene Nutzung |
| Abgerechnete Schichten im Test | offen | Anzahl gespeicherter Abrechnungen |
| Zeit pro Abrechnung | offen (z. B. schneller als heute mit Zettel/Excel) | Selbst messen |

### 2.4 Nicht-Ziele (Out of Scope)
- Lohnsteuerberechnung (nur die Variante wird gespeichert)
- Lohnabrechnung oder Abrechnung für Festwirt bzw. Arbeitgeber
- Kassensystem, Bonierung, Bestellaufnahme
- Schichtplanung
- Bezahlung bzw. Einmalkauf (MVP und Testsaison kostenlos)
- Export als PDF oder CSV (P1, nach der Saison)
- Native App im App Store oder bei Google Play
- Mehrsprachigkeit
- Erfassen, ob die Spendenkasse gespendet wurde (P2)

## 3. Zielgruppe & Nutzer

### 3.1 Zielmarkt
- **Segment:** B2C (einzelne Kellner und Kellner-Teams)
- **Branche / Nische:** Gastronomie. Hauptzielgruppe sind Kellner auf Volksfesten, danach Kellner allgemein und kurzfristig Beschäftigte.
- **Unternehmensgröße / Region / Sprache(n):** Einzelpersonen und kleine Teams; Region und Sprache offen (vermutlich Deutschland, Deutsch)

### 3.2 Personas
| Persona | Rolle | Hauptbedürfnis | Pain Points |
|---|---|---|---|
| Volksfest-Kellner | Bedienung mit Umsatzbeteiligung | Schnelle, korrekte Abrechnung nach der Schicht; wissen, was am Ende hängen bleibt | Zettelwirtschaft, Rechenfehler, unbekannter Stundenlohn, kein Jahresüberblick |
| Team-Verantwortlicher | Kellner, der für das Team abrechnet | Die Abrechnung für mehrere Personen auf einmal erledigen | Viele Einzelbeträge, Aufteilung im Team, Nachvollziehbarkeit |
| Gelegenheits-Kellner | Kurzfristig beschäftigt | Einfacher Überblick über die wenigen Einsätze | Lohnt sich kein eigenes Excel |

### 3.3 Rollen & Berechtigungen
| Rolle | Darf … | Darf nicht … |
|---|---|---|
| Team-Verantwortlicher | Fest und Team anlegen, Mitglieder hinzufügen, die Schichten für das ganze Team abrechnen | – |
| Teammitglied | Alle Zahlen des Teams **für dieses Fest** sehen, eigene Jahresübersicht sehen | Daten anderer Feste oder die Jahresübersicht anderer sehen; Abrechnungen bearbeiten *(Annahme)* |

> Im Team gibt **eine Person** die Abrechnung für alle ein. Wer seine Jahresübersicht sehen will, braucht ein **eigenes Konto**. Mitglieder ohne Konto können als Name eingetragen werden. Sobald sie ein Konto anlegen und dem Team beitreten, werden ihnen ihre bisherigen Schichtanteile zugeordnet *(Vorschlag)*.

## 4. Produkt-Scope

### 4.1 Kern-Features (MVP) – priorisiert nach MoSCoW
| # | Feature | Beschreibung / User Story | Priorität |
|---|---|---|---|
| 1 | Schichtabrechnung | Als Kellner möchte ich nach der Schicht meine Zahlen eingeben und sofort sehen, was mir zusteht, statt auf Zetteln zu rechnen. | Must |
| 2 | Stundenlohn-Berechnung | Als umsatzbeteiligter Kellner möchte ich sehen, welcher Stundenlohn sich aus Verdienst und Arbeitszeit ergibt. | Must |
| 3 | Team-Abrechnung | Als Team-Verantwortlicher möchte ich die Schicht für das ganze Team auf einmal abrechnen. | Must |
| 4 | Abrechnungen speichern | Als Kellner möchte ich, dass alle Abrechnungen gespeichert werden und ich sie später wiederfinde. | Must |
| 5 | Jahresübersicht | Als Kellner möchte ich am Jahresende sehen, wie viel ich verdient und wie viele Stunden ich gearbeitet habe. | Must |
| 6 | Konto / Anmeldung | Als Kellner möchte ich ein Konto, damit meine Daten sicher sind und meine Schichten in meiner Jahresübersicht landen. | Must |
| 7 | Team-Einladung | Als Team-Verantwortlicher möchte ich Mitglieder per Link einladen, damit ihre Anteile mit ihrem Konto verknüpft werden. | Must |
| 8 | Trinkgeld getrennt anzeigen | Als Kellner möchte ich sehen, wie viel meines Verdiensts Umsatzbeteiligung und wie viel Trinkgeld ist. | Must |
| 9 | Offline-Eingabe | Als Kellner möchte ich auch ohne Netz im Zelt abrechnen können. Die Daten werden später synchronisiert. | Should |

### 4.2 Spätere Features (Roadmap / Backlog)
- Offen. Mögliche Ideen: Export (PDF/CSV) für Steuer oder Arbeitgeber, Auswertung pro Fest oder Saison, Einsatz außerhalb von Volksfesten.

### 4.3 Zentrale User Flows
1. **Onboarding:** App öffnen → Konto anlegen → Team anlegen oder einem Team beitreten → erste Schicht abrechnen
2. **Kernaktion – Schichtabrechnung:** Schicht anlegen (Datum, Fest, Arbeitszeit) → Zahlen pro Person eingeben → App berechnet Anteil und Stundenlohn → Abrechnung speichern
3. **Jahresübersicht:** Übersicht öffnen → Jahr wählen → Verdienst, Stunden und Durchschnitts-Stundenlohn sehen
4. **Upgrade:** Im MVP gibt es keins. Später ein Einmalkauf zum Freischalten (Details offen).

### 4.4 Abrechnungslogik (Fachkonzept)

> Das ist das Herzstück der App. Alle Beträge sind Beispiele.

**Grundprinzip:** Kellner auf Volksfesten sind nur am Umsatz beteiligt, meist mit **8 oder 9 %**. Sie kaufen beim Festwirt zum Einkaufswert und verkaufen zum Gastpreis.
*Beispiel:* Einkaufswert 14,36 € → Verkaufswert 15,80 € (Differenz ≈ 9 %).

**Einstellungen pro Fest** (gelten für alle Schichten dieses Fests):
| Einstellung | Varianten |
|---|---|
| Umsatzbeteiligung | z. B. 8 % oder 9 % |
| Abrechnungsart beim Festwirt | **A) Stock selbst bezahlt** (z. B. 2.000 € auf dem Kellnerschlüssel): Der Stock gehört zum eigenen Bestand, es gibt am Ende keine Schulden beim Festwirt · **B) Stock vom Festwirt vorgestreckt:** Der Stock ist eine Schuld, die am Ende beglichen wird (auf das Startkapital auffüllen) · **C) Ohne Kassensystem:** Biermarken in 100er-Päckchen plus Speisen über die Kasse, beides am Ende bezahlt |
| Lohnsteuer | **pauschal** (Arbeitgeber übernimmt 25 % und führt sie ab) **oder individuell** nach Lohnsteuerklasse. Die App speichert nur die Variante und rechnet keine Steuer |
| Aufteilung im Team | **gleichmäßig** (Standard) **oder nach Stunden** |

**Ablauf einer Schicht** (abgerechnet wird meist am Ende jeder Schicht):
1. **Schichtstart:** Wechselgeld erfassen (z. B. 500 €) und je nach Abrechnungsart den Stock (z. B. 2.000 €) oder die ausgegebenen Marken.
2. **Schichtende:** Bargeld zählen. Endbestand − Wechselgeld = **Umsatz (Bargeld)**.
3. **Festwirt bezahlen:** Kosten zum Einkaufswert begleichen, also Marken, Speisen aus der Kasse oder den Stock wieder auffüllen.
4. **Gewinn** = Umsatz (Bargeld) − Kosten beim Festwirt. Darin stecken die Umsatzbeteiligung und das Trinkgeld.
5. **Aufteilung im Team** (siehe unten) und **Stundenlohn** = Anteil ÷ gearbeitete Stunden.

**Rechenbeispiel (Team mit 3 Personen, Abrechnungsart C, 9 %):**
| Schritt | Betrag |
|---|---|
| Bargeld am Ende (inkl. Trinkgeld) | 2.760,00 € |
| − Wechselgeld | 500,00 € |
| = Umsatz (Bargeld) | 2.260,00 € |
| − Kosten beim Festwirt (Einkaufswert, entspricht 2.000 € Verkaufswert) | 1.820,00 € |
| = **Gewinn Team** | **440,00 €** |
| davon Umsatzbeteiligung (9 % von 2.000 €) | 180,00 € |
| davon Trinkgeld (Rest) | 260,00 € |

| Person | Stunden | Anteil gleichmäßig | Anteil nach Stunden | Stundenlohn (nach Stunden) |
|---|---|---|---|---|
| Person 1 | 8 | 146,66 € | 160,00 € | 20,00 €/h |
| Person 2 | 8 | 146,66 € | 160,00 € | 20,00 €/h |
| Person 3 | 6 | 146,66 € | 120,00 € | 20,00 €/h |
| Spendenkasse | – | 0,02 € | 0,00 € | |
| **Summe** | **22** | **440,00 €** | **440,00 €** | |

*Formel nach Stunden:* Anteil = Gewinn × (eigene Stunden ÷ Gesamtstunden).
*Bei gleichmäßiger Aufteilung* hat jede Person einen eigenen Stundenlohn (im Beispiel 18,33 €/h bzw. 24,44 €/h).

**Rundungsregel „Spendenkasse“:** Jeder Anteil wird auf den Cent **abgerundet**. Was dabei übrig bleibt, geht in die **Spendenkasse** des Teams. So bekommt niemand einen Cent mehr als die anderen, und die Summe geht immer genau auf: Anteile + Spendenkasse = Gewinn.
*Im Beispiel:* 440,00 € ÷ 3 = 146,666… → 146,66 € pro Person, 0,02 € gehen in die Spendenkasse.
Die App zeigt den Stand der Spendenkasse pro Team und Fest an. Der Betrag wird in der Regel für einen guten Zweck gespendet.

**Einzelperson:** Die Rechnung ist dieselbe, nur ohne Aufteilung.

## 5. Geschäftsmodell

| Feld | Inhalt |
|---|---|
| **Monetarisierung** | MVP und Testsaison kostenlos. Später **Einmalkauf** |
| **Pläne & Preise** | offen (Preis für den Einmalkauf noch nicht festgelegt) |
| **Trial** | offen. Denkbar: kostenlose Grundversion, Einmalkauf schaltet z. B. Team-Funktion oder Jahresübersicht frei |
| **Payment-Provider** | offen. Hängt von der App-Art ab: In-App-Kauf über App Store / Google Play oder Web-Zahlung (z. B. Stripe) |
| **Steuern / Rechnungen** | offen. Bei App-Store-Verkauf übernehmen die Stores die Umsatzsteuer |
| **Limits pro Plan** | offen |

## 6. Technische Rahmenbedingungen

### 6.1 Tech-Stack
| Bereich | Wahl | Begründung |
|---|---|---|
> *Vorschlag.* Gewählt für: eine Person entwickelt mit Claude Code, Web-App für das iPhone, wenig Betriebsaufwand, kostenlose Stufen in der Testphase.

| Bereich | Wahl | Begründung |
|---|---|---|
| App-Art | **Web-App als PWA** (auf dem iPhone über „Zum Home-Bildschirm“) | Kein App Store nötig, schnell testbar, läuft auf iPhone und Android. Eine native App bleibt später möglich |
| Frontend | Next.js + TypeScript + Tailwind CSS + shadcn/ui | Sehr verbreitet, Claude Code kennt den Stack gut, fertige Bausteine für Formulare |
| Backend / API | Next.js (Server Actions / Route Handlers) | Kein separater Server nötig |
| Datenbank | Postgres über **Supabase** (EU-Region) | Datenbank, Anmeldung und Zugriffsrechte aus einer Hand; EU-Hosting für die DSGVO |
| ORM | Supabase-Client oder Drizzle | offen, Entscheidung beim Setup |
| Auth | Supabase Auth (E-Mail + Magic Link, optional „Mit Apple anmelden“) | Passt zur Datenbank. Mit Magic Link muss sich niemand ein Passwort merken |
| Offline | Service Worker + lokaler Speicher (IndexedDB), Sync bei Netz | Erfüllt „ohne Netz im Zelt“ (Should) |
| Payments | später: Stripe oder Lemon Squeezy (Einmalkauf im Web) | Erst nach der Testsaison relevant |
| E-Mail | Supabase Auth-Mails, später z. B. Resend | Für Anmelde- und Einladungslinks |
| Datei-Storage | n/a | Im MVP werden keine Dateien gespeichert |
| Hosting | Vercel | Läuft direkt mit Next.js, Vorschau-Links für jede Änderung |
| Background Jobs | n/a | Im MVP nicht nötig |
| Analytics | später: Plausible oder PostHog (EU) | Im Testbetrieb nicht nötig |
| Monitoring / Logging | Sentry (kostenlose Stufe) | Fehler im Festzelt-Einsatz sehen |

### 6.2 Architektur
- **Mandantenfähigkeit (Multi-Tenancy):** Eine gemeinsame Datenbank. Zugriff über **Row-Level-Security**: Ein Nutzer sieht nur seine eigenen Daten und die Team-Daten der Feste, in denen er Mitglied ist
- **Architekturstil:** Monolith (eine Next.js-App)
- **Abrechnungslogik:** als eigenes, reines TypeScript-Modul ohne Datenbank- oder UI-Abhängigkeit. So lässt sie sich mit Unit-Tests absichern und offline im Browser ausführen
- **Geldbeträge:** immer in **Cent als Ganzzahl** speichern und rechnen, nie als Kommazahl. Sonst entstehen Rundungsfehler
- **API:** intern über Server Actions · keine öffentliche API geplant
- **Externe Integrationen:** keine im MVP

### 6.3 Datenmodell (grobe Kernentitäten)
- `Nutzer`: Konto eines Kellners
- `Fest`: Name, Ort, Zeitraum, Einstellungen (Umsatzbeteiligung %, Abrechnungsart, Steuer-Variante, Aufteilungsart)
- `Team`: gehört zu genau einem Fest und hat einen Team-Verantwortlichen
- `Teammitglied`: Person im Team (mit oder ohne eigenes Konto, offen)
- `Schicht`: Datum, Fest, Wechselgeld, Stock/Marken, Bargeld am Ende, Kosten beim Festwirt, Gewinn, Rest für die Spendenkasse
- `Spendenkasse`: Summe der Rundungsreste aller Schichten eines Teams. Wird aus den Schichten berechnet
- `Schichtanteil`: Person, Stunden, Anteil, Stundenlohn (pro Schicht und Person)
- `Jahresübersicht`: wird aus den Schichtanteilen eines Nutzers berechnet, nicht gespeichert

### 6.4 Nicht-funktionale Anforderungen
| Anforderung | Zielwert |
|---|---|
| Performance | Schnell auf dem Handy auch bei schwachem Netz; eine Abrechnung ist in wenigen Minuten erledigt |
| Verfügbarkeit | Vor allem abends und nachts zum Schichtende. Mit Offline-Eingabe ist ein kurzer Ausfall unkritisch |
| Skalierung | Testsaison: eigenes Team (ca. 2–10 Personen) |
| Browser / Geräte | **Mobile first**, vor allem iPhone (Safari, als PWA). Desktop nur für die Übersicht |
| Barrierefreiheit | Große Eingabefelder und Buttons, gut lesbar bei schlechtem Licht |
| Internationalisierung | Deutsch, Euro, Zeitzone Europe/Berlin. Schichten über Mitternacht müssen korrekt zählen |

## 7. Sicherheit, Datenschutz & Compliance

- **DSGVO:** Datenverarbeitung in der EU? AV-Verträge (AVV) mit Dienstleistern? Löschkonzept?
- **Rechtliches:** Impressum, Datenschutzerklärung, AGB, Cookie-Consent
- **Sensible Daten:** Name, E-Mail, Verdienst und Arbeitszeiten, also Einkommensdaten. Diese Daten sind vertraulich: Teammitglieder sehen sie nur für das gemeinsame Fest. Die Datenbank liegt in der EU
- **Auth-Sicherheit:** 2FA, SSO (SAML/OIDC) für Enterprise?, Passwort-Policy
- **Zugriffskontrolle:** Row-Level-Security / Mandantentrennung geprüft
- **Secrets-Management:** <z. B. Env-Variablen über Hosting-Plattform, kein Commit von `.env`>
- **Backups & Recovery:** <Intervall, RPO/RTO>
- **Audit-Log:** <ja/nein, welche Ereignisse>
- **Weitere Standards:** <ISO 27001, SOC 2, HIPAA – falls relevant>

## 8. Design & UX

- **Branding:** offen (Name: Abgerechnet)
- **Design-System / UI-Library:** shadcn/ui
- **Designs / Wireframes:** keine. Die ersten Bildschirme entstehen direkt im Code
- **Tonalität:** Du, locker, aus Kellnersicht *(Vorschlag)*
- **Dark Mode:** ja *(Vorschlag: angenehm nachts im Zelt)*

## 9. Entwicklungsprozess & Konventionen

| Bereich | Festlegung |
|---|---|
| Entwicklung | Eine Person mit **Claude Code + VS Code** |
| Repository | Ein Repo auf GitHub (privat) |
| Branching | `main` + kurze Feature-Branches, ein Pull Request pro Feature |
| Commit-Konvention | Conventional Commits (`feat:`, `fix:`, …) |
| Code-Stil | TypeScript strict, ESLint, Prettier |
| Tests | **Unit-Tests (Vitest) für die gesamte Abrechnungslogik.** Das Rechenbeispiel aus 4.4 ist der erste Testfall. Später einzelne E2E-Tests (Playwright) für den Abrechnungs-Ablauf |
| CI/CD | GitHub Actions (Lint + Tests), Vercel-Vorschau pro Pull Request, `main` geht automatisch live |
| Environments | Lokal / Preview (Vercel) / Production |
| Code Review | Claude Code prüft jeden PR, automatische Checks müssen grün sein |
| Dokumentation | Dieses Briefing liegt als `docs/PROJECT_BRIEF.md` im Repo. In der `CLAUDE.md` steht ein Verweis darauf, dazu die wichtigsten Regeln (Cent-Beträge, Tests für Rechenlogik) |
| Projektmanagement | GitHub Issues / Projects |

### 9.1 Definition of Done
- [ ] Code reviewed & gemergt
- [ ] Tests geschrieben und grün
- [ ] Auf Preview-Umgebung geprüft
- [ ] Dokumentation aktualisiert
- [ ] Monitoring/Analytics-Events ergänzt

## 10. Zeitplan & Meilensteine

| Meilenstein | Inhalt | Zieldatum |
|---|---|---|
> Saisonstart in ca. 4 Monaten, also etwa **Mitte April 2027**. Die Termine sind Vorschläge und rechnen eine Woche Puffer ein.

| Meilenstein | Inhalt | Zieldatum |
|---|---|---|
| M0 – Setup | Repo, Next.js-Projekt, Supabase, Vercel, CI, CLAUDE.md, Anmeldung | Ende Dezember 2026 |
| M1 – Abrechnungslogik | Rechenmodul für alle drei Abrechnungsarten und beide Aufteilungen, mit Unit-Tests | Mitte Januar 2027 |
| M2 – Einzelabrechnung | Fest anlegen, Schicht abrechnen und speichern, Stundenlohn (für eine Person) | Ende Januar 2027 |
| M3 – Team | Team anlegen, Einladungslink, Team-Abrechnung, Sichtbarkeit pro Fest | Ende Februar 2027 |
| M4 – Jahresübersicht + PWA | Jahresübersicht, App auf dem Home-Bildschirm, Trinkgeld getrennt (Should) | Mitte März 2027 |
| M5 – Offline + Feinschliff | Offline-Eingabe mit Sync (Should), Fehlerbehebung, Probe-Abrechnungen mit alten Zetteln | Anfang April 2027 |
| M6 – Testsaison | Echter Einsatz mit dem eigenen Team | ab Mitte April 2027 |
| später | Einmalkauf, öffentlicher Launch | nach der Saison |

## 11. Ressourcen & Budget

- **Team:** eine Person (Gründer, selbst Kellner) mit Claude Code. Das eigene Kellner-Team testet
- **Budget Entwicklung:** offen (Eigenleistung)
- **Laufende Kosten (monatlich, geschätzt):** In der Testphase reichen kostenlose Stufen (Vercel Hobby, Supabase Free, Sentry Free). Dazu ggf. eine Domain und das Claude-Abo. Vor einem kommerziellen Start gelten die Bedingungen der kostenpflichtigen Stufen, z. B. ist Vercel Hobby nur für nicht-kommerzielle Nutzung gedacht

## 12. Risiken & Annahmen

| Risiko / Annahme | Wahrscheinlichkeit | Auswirkung | Gegenmaßnahme |
|---|---|---|---|
| Rechenfehler in der Abrechnung (es geht um echtes Geld) | Mittel | Hoch | Unit-Tests mit echten Beispielen, Cent-Beträge, vor der Saison mit alten Zetteln gegenrechnen |
| Kein Netz im Festzelt | Hoch | Mittel | Offline-Eingabe (M5). Bis dahin: Notiz-Fallback |
| Zeitplan zu knapp für die Saison | Mittel | Mittel | Offline und Trinkgeld-Anzeige sind Should und können wegfallen. Zuerst die Einzelabrechnung fertigstellen |
| PWA-Einschränkungen auf dem iPhone (z. B. Speicher wird bei längerer Nichtnutzung gelöscht) | Mittel | Mittel | Daten immer zeitnah zum Server synchronisieren, nicht nur lokal halten |
| Abrechnungsarten anderer Feste weichen ab | Mittel | Mittel | Logik flexibel halten, Feedback aus dem Team sammeln |
| Zahlungsbereitschaft für den Einmalkauf unklar | Mittel | Niedrig (MVP kostenlos) | Nach der Saison andere Kellner fragen |

## 13. Go-to-Market (Kurzfassung)

- **Kanäle:** <SEO, Content, Ads, Partner, Outbound, Product Hunt>
- **Launch-Strategie:** <Warteliste, Beta, Early-Bird-Preise>
- **Support:** <E-Mail, Chat-Widget, Help Center>

## 14. Offene Fragen & Entscheidungen

| # | Frage / Entscheidung | Verantwortlich | Status | Ergebnis |
|---|---|---|---|---|
| 1 | Wie wird eine Schicht abgerechnet? | Gründer | geklärt | Siehe 4.4 |
| 2 | Wie wird im Team aufgeteilt? | Gründer | geklärt | Gemeinsamer Topf, gleichmäßig oder nach Stunden (4.4) |
| 3 | Wer im Team sieht welche Daten? | Gründer | geklärt | Alle sehen alles, aber nur für das jeweilige Fest |
| 4 | Wann beginnt die kommende Bediensaison? | Gründer | geklärt | In ca. 4 Monaten (etwa Mitte April 2027) |
| 5 | Was gehört ausdrücklich nicht zum MVP? | Gründer | geklärt | Siehe 2.4 |
| 6 | Stock: selbst bezahlt oder vorgestreckt? | Gründer | geklärt | Beides kommt vor (Abrechnungsart A und B in 4.4) |
| 7 | Brauchen Teammitglieder ein eigenes Konto? | Gründer | geklärt | Ja, für die eigene Jahresübersicht |
| 8 | Wird pro Schicht oder pro Fest abgerechnet? | Gründer | geklärt | Meist am Ende jeder Schicht |
| 9 | Trinkgeld getrennt anzeigen? | Gründer | vorläufig | Ja (Should), nach der Testsaison bewerten |
| 10 | Muss die App bei der Steuer etwas rechnen oder nur die Variante speichern? | Gründer | geklärt | Nur die Variante speichern (pauschal 25 % durch Arbeitgeber oder individuell nach Lohnsteuerklasse). Trinkgeld und Beteiligung werden getrennt angezeigt (jetzt Must) |
| 11 | App-Art und Plattform? | Gründer | geklärt | Web-App (PWA), vor allem iPhone |
| 12 | Wie wird gerundet, wenn sich ein Betrag nicht glatt aufteilen lässt? | Gründer | geklärt | Anteile auf den Cent abrunden, der Rest geht in die Spendenkasse (4.4) |
| 14 | Was passiert mit der Spendenkasse am Ende des Fests? Soll die App ihre Verwendung erfassen (ausgezahlt, ausgegeben)? | Gründer | geklärt | Die App zeigt nur den Stand. Das Geld wird in der Regel gespendet. Erfassen der Spende: P2 |
| 13 | Kann ein Kellner während eines Fests das Team wechseln oder in mehreren Teams sein? | Gründer | geklärt | Team = Personen-Pool pro Fest, pro Schicht wird ausgewählt, wer dabei war. Aushilfen werden ins Team aufgenommen. Pro Fest höchstens ein Team pro Person |

## 15. Anhänge & Links

- Figma: <…>
- Repository: <…>
- Wettbewerbsanalyse: <…>
- Architecture Decision Records (ADRs): <…>

---

### Checkliste vor dem Projektstart
- [ ] Problem, Zielgruppe und Nicht-Ziele sind klar formuliert
- [ ] MVP-Scope ist priorisiert und abgestimmt
- [ ] Tech-Stack und Multi-Tenancy-Ansatz sind entschieden
- [ ] Preismodell und Payment-Provider sind festgelegt
- [ ] DSGVO / Rechtstexte sind eingeplant
- [ ] Repo, Environments und CI/CD-Konventionen stehen
- [ ] Meilensteine und Verantwortlichkeiten sind vergeben
- [ ] Offene Fragen sind dokumentiert
