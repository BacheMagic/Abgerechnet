# PROJ-2: Abrechnungslogik (Rechenmodul)

## Status: Architected
**Created:** 2026-12-14
**Last Updated:** 2026-12-14

## Dependencies
- None. Reines Rechenmodul ohne Datenbank, Anmeldung oder Oberfläche.
- Wird genutzt von: PROJ-6 (Schicht abrechnen), PROJ-7 (Abrechnungsverlauf, Spendenkasse), PROJ-9 (Jahresübersicht), PROJ-11 (Offline-Eingabe).

## Überblick
Das Rechenmodul nimmt die Zahlen einer Schicht entgegen und berechnet daraus Gewinn, Umsatzbeteiligung, Trinkgeld, die Anteile pro Person, den Stundenlohn und den Rest für die Spendenkasse. Alle Beträge werden auf den Cent genau berechnet, ohne Rundungsfehler.

### Eingaben pro Schicht
| Eingabe | Beschreibung |
|---|---|
| Bargeld | Bargeld am Ende, nach Abzug des Wechselgelds |
| EC-Belege | Summe der Kartenzahlungen der Gäste; zählen wie Bargeld |
| Gutscheine | Liste von Gutscheinposten; jeder Posten ist entweder **Anzahl × Stückwert** (z. B. 10 Biergutscheine à 14,38 €) oder ein **freier Betrag** (z. B. Wertgutscheine, Sonstiges). Alle zählen wie Bargeld |
| Art der Kosten beim Wirt | **a) eigener Schlüssel** (Guthaben selbst eingezahlt) oder **b) direkte Zahlung** (vom Wirt ausgelegter Schlüssel, Marken, Speisen von der Kasse) |
| Schlüssel (nur bei a) | Pro Schlüssel: Startguthaben (alles, was in der Schicht eingezahlt wurde) und Restguthaben am Ende |
| An den Wirt gezahlt (nur bei b) | Gesamtbetrag, der dem Wirt gezahlt wurde |
| Zeitpunkt des Bargelds (nur bei b) | „vor der Zahlung an den Wirt“ oder „nach der Zahlung an den Wirt“ |
| Beteiligungssatz | Umsatzbeteiligung des Fests in %, zum Beispiel 9 % (gilt für Getränke und Speisen gleich) |
| Aufteilungsart | „gleichmäßig“ oder „nach Stunden“ (Standard aus dem Fest, pro Schicht änderbar) |
| Personen | Pro Person: Name bzw. Kennung und gearbeitete Stunden in halben Stunden |

### Rechenweg
0. **Einnahmen** = Bargeld + EC-Belege + Summe aller Gutscheinposten
   **Kosten beim Wirt**
   - a) eigener Schlüssel: an den Wirt gezahlt = Summe (Startguthaben − Restguthaben) über alle Schlüssel
   - b) direkte Zahlung: an den Wirt gezahlt = eingegebener Betrag
1. **Gewinn**
   - a) eigener Schlüssel: Gewinn = Einnahmen − an den Wirt gezahlt (das Restguthaben gehört dem Team)
   - b) Bargeld *vor* der Zahlung an den Wirt: Gewinn = Einnahmen − an den Wirt gezahlt
   - b) Bargeld *nach* der Zahlung an den Wirt: Gewinn = Einnahmen
2. **Verkaufswert** = an den Wirt gezahlt ÷ (100 % − Beteiligungssatz)
3. **Beteiligung** = Verkaufswert − an den Wirt gezahlt, auf den Cent kaufmännisch gerundet
4. **Trinkgeld** = Gewinn − Beteiligung
5. **Aufteilung** auf alle Personen mit mehr als 0 Stunden:
   - gleichmäßig: Gewinn ÷ Anzahl Personen
   - nach Stunden: Gewinn × eigene Stunden ÷ Gesamtstunden
6. **Rundung:** Jeder Anteil wird auf den Cent in Richtung 0 gerundet. Der Rest geht in die **Spendenkasse**. Es gilt immer: Summe der Anteile + Spendenkasse = Gewinn.
7. **Beteiligung und Trinkgeld pro Person:** Der Anteil jeder Person wird im Verhältnis Beteiligung : Trinkgeld des Teams aufgeteilt. Der Beteiligungsteil wird auf den Cent gerundet, der Trinkgeldteil ist der Rest des Anteils.
8. **Stundenlohn pro Person** = Anteil ÷ Stunden, auf den Cent gerundet. Er dient nur zur Anzeige.

## User Stories
- Als **Team-Verantwortlicher** möchte ich nach der Schicht nur Bargeld, EC-Belege, Gutscheine, die Zahlung an den Wirt bzw. die Schlüsselguthaben und die Stunden eingeben, damit ich nichts mehr von Hand rechnen muss.
- Als **Kellner mit eigenem Schlüssel** möchte ich nur Start- und Restguthaben eintragen, damit die App die Kosten beim Wirt selbst ausrechnet.
- Als **Team-Verantwortlicher** möchte ich Gutscheine nach Anzahl pro Art eingeben (z. B. 10 Biergutscheine), damit ich nicht selbst multiplizieren muss.
- Als **Kellner** möchte ich sicher sein, dass mein Anteil auf den Cent stimmt und die Summe immer aufgeht, damit es im Team keinen Streit ums Geld gibt.
- Als **Team-Verantwortlicher** möchte ich pro Schicht zwischen gleichmäßiger Aufteilung und Aufteilung nach Stunden wählen, damit wir flexibel bleiben, wenn jemand früher geht.
- Als **Kellner** möchte ich sehen, wie viel meines Anteils Umsatzbeteiligung und wie viel Trinkgeld ist, damit ich das für die Steuererklärung weiß.
- Als **Kellner** möchte ich meinen Stundenlohn pro Schicht sehen, damit ich weiß, was sich die Arbeit wirklich lohnt.
- Als **Gelegenheits-Kellner** möchte ich auch allein abrechnen können, mit derselben Rechnung ohne Aufteilung.
- Als **Team-Verantwortlicher** möchte ich gewarnt werden, wenn die Zahlen unplausibel sind (Minus, negatives Trinkgeld), damit ich nachzähle, bevor ich speichere.

## Out of Scope
- **Eingabemasken, Von-Bis-Zeiten, Schichten über Mitternacht, Speichern:** gehört zu PROJ-6 (Schicht abrechnen). PROJ-2 bekommt fertige Stunden übergeben.
- **Speisekarte mit Verkaufspreisen und Beteiligung pro Artikel** (in % oder €) sowie Anzeige des Einkaufspreises: gehört zu PROJ-4 (Fest anlegen). In der Schichtabrechnung wird die Speisekarte nicht verwendet.
- **Stückzahlen verkaufter Artikel:** werden nicht erfasst.
- **Gutscheinarten mit Stückwert anlegen und pflegen:** gehört zu PROJ-4 (Fest anlegen). PROJ-2 bekommt Anzahl und Stückwert übergeben.
- **Schlüsselguthaben pro Person zuordnen:** Die Schlüssel werden nur für die Kosten beim Wirt zusammengezählt; der Gewinn gehört dem ganzen Team.
- **Unterschiedliche Beteiligungssätze für Getränke und Speisen:** Pro Fest gibt es nur einen Satz.
- **Stand der Spendenkasse über mehrere Schichten:** Die Summe wird in PROJ-7 angezeigt. PROJ-2 liefert nur den Rest pro Schicht.
- **Jahressummen:** gehört zu PROJ-9.
- **Lohnsteuerberechnung:** Nicht-Ziel des MVP. Die Steuervariante hat keinen Einfluss auf die Rechnung.
- **Abrechnungsart (A/B/C):** wird beim Fest gespeichert (PROJ-4), hat aber keinen Einfluss auf die Rechnung. Entscheidend ist nur, was an den Wirt gezahlt wurde.

## Acceptance Criteria

**Format:** Angenommen [Vorbedingung] / Wenn [Aktion] / Dann [Ergebnis]

### Gewinn, Beteiligung, Trinkgeld
- [ ] Angenommen Bargeld 2.260,00 € (vor der Zahlung an den Wirt), Gutscheine 0,00 €, an den Wirt gezahlt 1.820,00 € und Beteiligungssatz 9 %, wenn die Schicht berechnet wird, dann beträgt der Gewinn 440,00 €, die Beteiligung 180,00 € und das Trinkgeld 260,00 €
- [ ] Angenommen Bargeld 2.160,00 € und Gutscheine 100,00 € (sonst wie oben), wenn die Schicht berechnet wird, dann beträgt der Gewinn ebenfalls 440,00 €
- [ ] Angenommen Bargeld 440,00 € (nach der Zahlung an den Wirt), Gutscheine 0,00 €, an den Wirt gezahlt 1.820,00 € und 9 %, wenn die Schicht berechnet wird, dann beträgt der Gewinn 440,00 €, die Beteiligung 180,00 € und das Trinkgeld 260,00 €
- [ ] Angenommen die Beteiligung lässt sich nicht glatt auf den Cent berechnen, wenn die Schicht berechnet wird, dann wird die Beteiligung kaufmännisch auf den Cent gerundet und Beteiligung + Trinkgeld = Gewinn gilt exakt

### EC-Belege, Gutscheine, eigener Schlüssel (Beispiel aus `docs/abrechnung-beispiele.xlsx`)
- [ ] Angenommen Bargeld 1.000,00 €, EC-Belege 500,00 € und die Gutscheinposten 10 × 14,38 €, 10 × 15,76 €, 15,00 €, 209,00 € und 3.000,00 €, wenn die Einnahmen berechnet werden, dann betragen sie 5.025,40 €
- [ ] Angenommen 10 Gutscheine à 14,38 €, wenn der Posten berechnet wird, dann beträgt er genau 143,80 € (ohne Rundungsfehler)
- [ ] Angenommen „eigener Schlüssel“ mit vier Schlüsseln, jeweils Startguthaben 2.000,00 € und Restguthaben 1.500,00 €, und Einnahmen von 5.025,40 €, wenn die Schicht berechnet wird, dann betragen die Kosten beim Wirt 2.000,00 € und der Gewinn 3.025,40 €
- [ ] Angenommen „eigener Schlüssel“ und ein Restguthaben, das größer ist als das Startguthaben, wenn die Schicht berechnet wird, dann wird ein Fehler „Restguthaben größer als Startguthaben“ mit Hinweis auf den Schlüssel zurückgegeben
- [ ] Angenommen „eigener Schlüssel“ ohne einen einzigen Schlüssel, wenn die Schicht berechnet wird, dann wird ein Fehler „Mindestens ein Schlüssel nötig“ zurückgegeben
- [ ] Angenommen ein Gutscheinposten mit negativer Anzahl oder negativem Wert, wenn die Schicht berechnet wird, dann wird ein Fehler mit Hinweis auf den Posten zurückgegeben

### Aufteilung gleichmäßig
- [ ] Angenommen ein Gewinn von 440,00 €, drei Personen mit 8, 8 und 6 Stunden und die Aufteilung „gleichmäßig“, wenn die Schicht berechnet wird, dann erhält jede Person 146,66 € und 0,02 € gehen in die Spendenkasse
- [ ] Angenommen dieselbe Schicht, wenn die Stundenlöhne berechnet werden, dann betragen sie 18,33 €/h, 18,33 €/h und 24,44 €/h

### Aufteilung nach Stunden
- [ ] Angenommen ein Gewinn von 440,00 €, drei Personen mit 8, 8 und 6 Stunden und die Aufteilung „nach Stunden“, wenn die Schicht berechnet wird, dann erhalten die Personen 160,00 €, 160,00 € und 120,00 €, die Spendenkasse 0,00 € und alle einen Stundenlohn von 20,00 €/h
- [ ] Angenommen ein Gewinn von 100,00 €, drei Personen mit je 3 Stunden und die Aufteilung „nach Stunden“, wenn die Schicht berechnet wird, dann erhält jede Person 33,33 € und 0,01 € geht in die Spendenkasse
- [ ] Angenommen Stunden mit halben Stunden (7,5 / 7,5 / 5) und ein Gewinn von 400,00 €, wenn nach Stunden aufgeteilt wird, dann erhalten die Personen 150,00 €, 150,00 € und 100,00 €

### Spendenkasse und Rundung
- [ ] Angenommen eine beliebige gültige Schicht, wenn sie berechnet wird, dann gilt immer: Summe aller Anteile + Spendenkasse = Gewinn, auf den Cent genau
- [ ] Angenommen ein positiver Gewinn, wenn ein Anteil nicht glatt aufgeht, dann wird er auf den Cent abgerundet und niemand erhält einen Cent mehr als ihm rechnerisch zusteht
- [ ] Angenommen eine beliebige gültige Schicht, wenn sie berechnet wird, dann ist die Spendenkasse kleiner als ein Cent pro Person (Betrag kleiner als die Anzahl Personen × 0,01 €)

### Beteiligung und Trinkgeld pro Person
- [ ] Angenommen Gewinn 440,00 € (Beteiligung 180,00 €, Trinkgeld 260,00 €) und ein Anteil von 160,00 €, wenn der Anteil aufgeteilt wird, dann besteht er aus ca. 65,45 € Beteiligung und 94,55 € Trinkgeld
- [ ] Angenommen eine beliebige Person, wenn ihr Anteil aufgeteilt wird, dann gilt Beteiligungsteil + Trinkgeldteil = Anteil exakt

### Einzelperson
- [ ] Angenommen nur eine Person mit mehr als 0 Stunden, wenn die Schicht berechnet wird, dann erhält sie den gesamten Gewinn und die Spendenkasse beträgt 0,00 €

### Personen mit 0 Stunden
- [ ] Angenommen drei Personen, davon eine mit 0 Stunden, und die Aufteilung „gleichmäßig“, wenn die Schicht berechnet wird, dann wird der Gewinn nur auf die zwei Personen mit Stunden aufgeteilt und die dritte Person erscheint nicht im Ergebnis
- [ ] Angenommen alle Personen haben 0 Stunden oder es gibt keine Person, wenn die Schicht berechnet wird, dann wird keine Aufteilung berechnet und ein Fehler „Mindestens eine Person mit Stunden nötig“ zurückgegeben

### Minus und Warnungen
- [ ] Angenommen ein Gewinn von −100,00 € und drei Personen „gleichmäßig“, wenn die Schicht berechnet wird, dann trägt jede Person −33,33 €, die Spendenkasse −0,01 € und es wird die Warnung „Minus – bitte nachzählen“ zurückgegeben
- [ ] Angenommen ein Gewinn von genau 0,00 €, wenn die Schicht berechnet wird, dann sind alle Anteile 0,00 € und es wird die Warnung „Minus – bitte nachzählen“ zurückgegeben
- [ ] Angenommen die Beteiligung ist größer als der Gewinn, wenn die Schicht berechnet wird, dann ist das Trinkgeld negativ, die Rechnung wird trotzdem durchgeführt und es wird die Warnung „Trinkgeld negativ – Zahlung an den Wirt prüfen“ zurückgegeben

### Ungültige Eingaben
- [ ] Angenommen Bargeld, Gutscheine oder die Zahlung an den Wirt sind negativ, wenn die Schicht berechnet wird, dann wird ein Fehler zurückgegeben und nichts berechnet
- [ ] Angenommen der Beteiligungssatz ist ≤ 0 % oder ≥ 100 %, wenn die Schicht berechnet wird, dann wird ein Fehler zurückgegeben
- [ ] Angenommen eine Stundenangabe ist kein Vielfaches einer halben Stunde, negativ oder größer als 24, wenn die Schicht berechnet wird, dann wird ein Fehler mit Hinweis auf die betroffene Person zurückgegeben

### Qualität
- [ ] Angenommen das Rechenmodul, wenn die Unit-Tests laufen, dann sind alle Rechenbeispiele dieser Spec (inklusive des Beispiels aus dem Briefing, Abschnitt 4.4) als Tests vorhanden und grün
- [ ] Angenommen das Rechenmodul, wenn es ohne Netz im Browser verwendet wird, dann funktioniert es vollständig, weil es weder Datenbank noch Server braucht

## Edge Cases
- **Bargeld nach der Zahlung an den Wirt, aber die Zahlung an den Wirt ist 0 €:** Der Gewinn ist korrekt, aber Beteiligung = 0 € und alles zählt als Trinkgeld. Das ist rechnerisch richtig, aber vermutlich ein Eingabefehler; PROJ-6 sollte darauf hinweisen.
- **Sehr kleine Beträge:** Der Gewinn ist kleiner als die Anzahl Personen × 0,01 €, zum Beispiel 0,02 € bei drei Personen. Alle Anteile sind 0,00 € und alles geht in die Spendenkasse.
- **Negativer Gewinn bei Aufteilung nach Stunden:** Das Minus wird genauso nach Stunden verteilt und in Richtung 0 gerundet. Die Spendenkasse gleicht den Rest aus (kann negativ werden).
- **Ungleiche Stunden bei gleichmäßiger Aufteilung:** Alle bekommen trotzdem den gleichen Anteil, aber jede Person hat einen eigenen Stundenlohn.
- **Beteiligungssatz mit Nachkommastelle,** zum Beispiel 8,5 %: Die Rechnung funktioniert genauso.
- **Große Beträge,** zum Beispiel 20.000 € Bargeld: Es gibt keine Rundungsfehler, weil intern in Cent gerechnet wird.
- **Gutscheine höher als das Bargeld:** Das ist zulässig, die Gutscheine werden normal mitgezählt.
- **Doppelte Person in der Liste:** Das Modul rechnet mit dem, was es bekommt. Doppelte Personen verhindert PROJ-6.
- **Schlüssel während der Schicht nachgeladen:** Das Startguthaben ist die Summe aller Einzahlungen der Schicht. Nachladungen müssen also dazugezählt werden, sonst wird das Restguthaben größer als das Startguthaben (Fehler).
- **Gutscheine zum Einkaufspreis plus Bediengeld:** Ein Biergutschein deckt den Einkaufspreis (z. B. 14,38 €), der Gast zahlt das Bediengeld (z. B. 1,42 €) bar dazu, zusammen der Verkaufspreis (15,80 €). Das Bediengeld steckt im Bargeld. Die Rückrechnung der Beteiligung bleibt dadurch exakt (14,38 € × 9 % ÷ 91 % ≈ 1,42 €), keine Sonderregel nötig.
- **Gutscheinposten mit Anzahl 0:** zählt als 0,00 €, kein Fehler.

## Technical Requirements (optional)
- Geldbeträge intern immer in Cent als Ganzzahl (aus dem PRD).
- Keine Abhängigkeit zu Datenbank, Server oder Oberfläche; im Browser und auf dem Server gleich nutzbar.
- Unit-Tests (Vitest) für alle Akzeptanzkriterien.
- Das Ergebnis ist bei gleichen Eingaben immer gleich (keine Zufälle, keine Uhrzeit).

## Open Questions
- [ ] Werden Gutscheine manchmal direkt beim Wirt als Zahlung abgegeben? Wenn ja, müssen sie bei „Bargeld nach der Zahlung an den Wirt“ eventuell anders behandelt werden.
- [ ] Soll das Rechenmodul das Wechselgeld selbst abziehen (Eingabe Bargeld gesamt + Wechselgeld), oder wird immer schon der Betrag nach Abzug eingegeben? Ist für die Rechnung gleichwertig; Entscheidung in PROJ-6. (In `docs/abrechnung-beispiele.xlsx` wird der Betrag nach Abzug eingetragen.)
- [x] Gutscheine, die der Wirt nur zum Einkaufspreis anrechnet: Bringen sie dem Kellner Beteiligung? → Ja. Der Gast zahlt das Bediengeld (z. B. 1,42 €) bar dazu; die Rückrechnung bleibt exakt (geklärt 2026-12-14).

## Decision Log

### Product Decisions
| Decision | Rationale | Date |
|----------|-----------|------|
| Gewinn wird aus Geldbeträgen berechnet (Bargeld + Gutscheine − Zahlung an den Wirt), nicht aus Stückzahlen | Die Stückzahlen hat nach der Schicht niemand; Bargeld, Gutscheine und Zahlung an den Wirt stehen auf jedem Zettel | 2026-12-14 |
| Gutscheine zählen wie Bargeld | Sie werden beim Wirt eingelöst und sind Einnahmen der Schicht | 2026-12-14 |
| Bargeld kann vor oder nach der Zahlung an den Wirt eingegeben werden | In der Praxis kommt beides vor | 2026-12-14 |
| Beteiligung wird aus der Zahlung an den Wirt zurückgerechnet | Was an den Wirt gezahlt wird, ist der Verkaufswert abzüglich Beteiligung; bei einem einheitlichen Satz ist die Rückrechnung exakt | 2026-12-14 |
| Ein Beteiligungssatz in % pro Fest für alles | Getränke und Speisen haben auf den Festen denselben Satz | 2026-12-14 |
| Abrechnungsart A/B/C hat keinen Einfluss auf die Rechnung | Entscheidend ist nur der Betrag an den Wirt, egal ob für Stock, Marken oder Kasse | 2026-12-14 |
| Stunden in halben Stunden | So wird heute im Team gerechnet | 2026-12-14 |
| Personen mit 0 Stunden zählen in der Schicht nicht mit, auch nicht bei gleichmäßiger Aufteilung | Wer nicht gearbeitet hat, bekommt keinen Anteil | 2026-12-14 |
| Aufteilungsart ist Standard pro Fest, aber pro Schicht änderbar | Flexibel bleiben, wenn jemand früher geht | 2026-12-14 |
| Anteile werden auf den Cent in Richtung 0 gerundet, Rest in die Spendenkasse | Niemand bekommt mehr als die anderen, die Summe geht immer auf; bei einem Minus trägt niemand mehr als seinen Anteil | 2026-12-14 |
| Ein Minus wird wie ein Gewinn aufgeteilt, mit Warnung | Kommt vor (fehlendes Wechselgeld, verzählt) und wird im Team geteilt; die Warnung soll Zählfehler aufdecken | 2026-12-14 |
| Beteiligung und Trinkgeld pro Person im Verhältnis des Teams | Für die getrennte Anzeige in der Jahresübersicht nötig (Trinkgeld ist meist steuerfrei, Beteiligung ist Lohn) | 2026-12-14 |
| Stundenlohn ist nur Anzeige | Er ändert kein Geld, nur die Information für den Kellner | 2026-12-14 |
| EC-Belege zählen wie Bargeld | Kartenzahlungen der Gäste sind Einnahmen der Schicht (aus `docs/abrechnung-beispiele.xlsx`) | 2026-12-14 |
| Gutscheine als Posten: Anzahl × Stückwert oder freier Betrag; Arten mit Stückwert pro Fest (PROJ-4) | Es gibt mehrere Arten (Bier, Hendl, Wertgutschein, Sonstiges, allgemeine Gutscheine); Anzahl eingeben ist schneller als selbst multiplizieren | 2026-12-14 |
| Beim eigenen Schlüssel rechnet die App die Kosten beim Wirt aus Start- und Restguthaben | Beim Bonieren wird der Einkaufspreis vom Schlüssel abgebucht; das Restguthaben gehört dem Team. So muss niemand die Zahlung an den Wirt selbst ausrechnen | 2026-12-14 |
| Beim vom Wirt ausgelegten Schlüssel, bei Marken und Kasse wird die Zahlung an den Wirt direkt eingegeben | Das Guthaben gehört dann dem Wirt und zählt weder als Start noch als Rest | 2026-12-14 |
| Keine Sonderregel für Gutscheine zum Einkaufspreis | Der Gast zahlt das Bediengeld bar dazu; Gutschein + Bediengeld = Verkaufspreis, die Rückrechnung der Beteiligung bleibt exakt | 2026-12-14 |
| Anteile werden gerundet, anders als in der Excel-Tabelle | Die Tabelle zeigt ungerundete Beträge (z. B. 1.017,609375 €); ausgezahlt werden kann nur auf den Cent | 2026-12-14 |

### Technical Decisions
| Decision | Rationale | Date |
|----------|-----------|------|
| Reines TypeScript-Modul in `src/lib/abrechnung/`, ohne Oberfläche, Datenbank oder Server | Offline nutzbar (PROJ-11), leicht testbar, von PROJ-6, PROJ-7 und PROJ-9 wiederverwendbar | 2026-12-14 |
| Nur ganze Zahlen: Cent, Hundertstel-Prozent (9 % = 900), halbe Stunden (7,5 h = 15) | Keine Rundungsfehler durch Kommazahlen; die Summe geht immer auf den Cent auf | 2026-12-14 |
| Spendenkasse = Gewinn − Summe der Anteile (immer als Differenz berechnet) | Garantiert Anteile + Spendenkasse = Gewinn, auch bei einem Minus | 2026-12-14 |
| Beteiligung und Stundenlohn kaufmännisch gerundet, Anteile Richtung 0 | So wurde es in der Spec festgelegt; die Rundungsstellen sind genau definiert und getestet | 2026-12-14 |
| Fehler (stoppen die Rechnung) und Warnungen (kommen mit dem Ergebnis) getrennt | Ungültige Eingaben dürfen kein Ergebnis liefern; ein Minus ist möglich, soll aber auffallen | 2026-12-14 |
| Fehler benennen Feld bzw. Person | PROJ-6 kann den Fehler direkt am richtigen Eingabefeld anzeigen | 2026-12-14 |
| Versionsnummer der Rechenregeln im Ergebnis | Spätere Regeländerungen bleiben nachvollziehbar; gespeicherte Abrechnungen ändern sich nicht nachträglich | 2026-12-14 |
| Umrechnung von Text in Cent und €-Anzeige nicht im Rechenmodul | Gehört zur Eingabe bzw. Anzeige (PROJ-6); das Modul bleibt schlank | 2026-12-14 |
| Keine neuen Pakete | TypeScript und das vorhandene Vitest reichen | 2026-12-14 |
| Zusätzlicher Test mit vielen zufälligen Schichten, der die Summenregel prüft | Fängt Rundungsfehler ab, die einzelne Beispiele übersehen | 2026-12-14 |

---
<!-- Sections below are added by subsequent skills -->

## Tech Design (Solution Architect)

### Einordnung
PROJ-2 hat **keine Oberfläche und keine Datenbank**. Es ist ein Baustein, den andere Features aufrufen: Er bekommt die Zahlen einer Schicht und liefert das fertige Ergebnis zurück. Dadurch funktioniert er im Browser (auch offline, PROJ-11) und auf dem Server gleich.

```
Andere Features                     Rechenmodul (PROJ-2)
PROJ-6 Schicht abrechnen  ──Zahlen──>  Prüfen → Rechnen → Ergebnis
PROJ-7 Verlauf/Korrektur  <─Ergebnis─  (kein Speichern, kein Netz)
PROJ-11 Offline-Eingabe
```

### Aufbau des Moduls
```
Rechenmodul „Abrechnung“ (Ordner src/lib/abrechnung/)
+-- Eingaben prüfen
|   +-- Beträge, Anzahlen und Stückwerte nicht negativ
|   +-- Restguthaben nicht größer als Startguthaben
|   +-- Beteiligungssatz zwischen 0 % und 100 %
|   +-- Stunden: halbe Stunden, 0 bis 24
|   +-- mindestens eine Person mit Stunden
+-- Schicht berechnen
|   +-- Einnahmen (Bargeld, EC-Belege, Gutscheinposten)
|   +-- Kosten beim Wirt (aus Schlüsseln oder direkt eingegeben)
|   +-- Gewinn
|   +-- Verkaufswert und Beteiligung (Rückrechnung)
|   +-- Trinkgeld
+-- Gewinn aufteilen
|   +-- gleichmäßig oder nach Stunden
|   +-- Rundung Richtung 0, Rest in die Spendenkasse
|   +-- Beteiligung und Trinkgeld pro Person
|   +-- Stundenlohn pro Person
+-- Warnungen sammeln (Minus, negatives Trinkgeld)
+-- Tests (alle Rechenbeispiele der Spec)
```

### Datenmodell (was rein- und rausgeht)
**Eingabe pro Schicht:**
- Bargeld in Cent
- EC-Belege in Cent
- Gutscheinposten: jeweils Bezeichnung und entweder Anzahl + Stückwert in Cent oder ein Betrag in Cent
- Art der Kosten beim Wirt: eigener Schlüssel oder direkte Zahlung
  - bei eigenem Schlüssel: Liste der Schlüssel mit Start- und Restguthaben in Cent
  - bei direkter Zahlung: an den Wirt gezahlt in Cent und die Angabe, ob das Bargeld vor oder nach der Zahlung gezählt wurde
- Beteiligungssatz in Hundertstel-Prozent (9 % = 900, 8,5 % = 850)
- Aufteilungsart: gleichmäßig oder nach Stunden
- Personen: jeweils eine Kennung (vom aufrufenden Feature) und die Stunden als Anzahl halber Stunden (7,5 h = 15)

**Ergebnis:**
- Einnahmen (davon Bargeld, EC-Belege, Gutscheine), Gewinn, Verkaufswert, Beteiligung, Trinkgeld und an den Wirt gezahlt, alles in Cent
- Pro Person (nur Personen mit Stunden): Kennung, Stunden, Anteil, davon Beteiligung, davon Trinkgeld, Stundenlohn (bei 0 Stunden leer)
- Spendenkasse dieser Schicht in Cent (kann bei einem Minus negativ sein)
- Liste der Warnungen (Minus, negatives Trinkgeld)
- Versionsnummer der Rechenregeln

**Bei ungültigen Eingaben** gibt es kein Ergebnis, sondern eine Liste von Fehlern. Jeder Fehler benennt das betroffene Feld bzw. die betroffene Person, damit PROJ-6 ihn am richtigen Eingabefeld anzeigen kann.

**Gespeichert wird nichts.** Das Speichern übernimmt PROJ-6.

### Technische Entscheidungen (Begründung)
- **Nur ganze Zahlen:** Beträge in Cent, Prozent in Hundertstel-Prozent, Stunden in halben Stunden. Kommazahlen erzeugen im Computer winzige Rundungsfehler, zum Beispiel 0,1 + 0,2 = 0,30000000000000004. Mit ganzen Zahlen stimmt jede Rechnung auf den Cent.
- **Rundung an genau festgelegten Stellen:** Anteile in Richtung 0, Beteiligung und Stundenlohn kaufmännisch. Die Spendenkasse wird immer als Differenz berechnet, deshalb geht die Summe garantiert auf.
- **Kein Speichern, kein Netz, keine Uhrzeit:** Gleiche Eingaben liefern immer das gleiche Ergebnis. Das macht das Modul leicht testbar und offline nutzbar.
- **Fehler und Warnungen getrennt:** Fehler stoppen die Rechnung (zum Beispiel negative Beträge). Warnungen erscheinen zusammen mit dem Ergebnis, denn ein Minus ist möglich, soll aber auffallen.
- **Versionsnummer der Rechenregeln im Ergebnis:** Wenn sich die Regeln später ändern, ist bei jeder gespeicherten Schicht erkennbar, mit welchen Regeln sie gerechnet wurde. Empfehlung für PROJ-6: das Ergebnis beim Speichern mit ablegen, damit sich alte Abrechnungen nicht nachträglich verändern.
- **Umrechnung von Eingabetext in Cent** (zum Beispiel „1.234,56“) und die Anzeige als „1.234,56 €“ gehören zu PROJ-6, nicht ins Rechenmodul.
- **Tests direkt neben dem Modul** (Projektkonvention), mit Vitest. Jedes Akzeptanzkriterium wird zu einem Test. Zusätzlich gibt es einen Test, der viele zufällige Schichten durchrechnet und jedes Mal prüft: Anteile + Spendenkasse = Gewinn.

### Abhängigkeiten (Pakete)
- **Keine neuen Pakete.** Das Modul nutzt nur TypeScript. Vitest für die Tests ist bereits installiert.

### Backend
- Nicht nötig. PROJ-2 läuft komplett ohne Server und Datenbank.

## QA Test Results
_To be added by /qa_

## Deployment
_To be added by /deploy_
