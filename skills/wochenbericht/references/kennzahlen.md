# Kennzahlen: Definitionen

Diese Definitionen stammen aus den Werkzeug-Beschreibungen von `get_report`, `get_kpis`, `get_fact_table` und dem Feld `howto` der Faktentabellen. Bei Abweichung gilt die Antwort des Werkzeugs.

## Vorrang

- `get_report` liefert die maßgeblichen Zahlen. Weicht eine eigene Rechnung ab, gilt `get_report`.
- Ausnahme Reservierungsgeld: Referenz ist das KPI-Dashboard (`get_kpis`), nicht `get_report`.
- CRM-Trichter: `get_report` mit `report` = `funnel`. `get_kpis` mit `view` = `funnel` ist der Trichter mit Abbruchquoten für Reservierungs- und Umsatzzahlen.
- `team-week` zeigt die laufende Woche und ignoriert Zeitraumfilter. Für Vergleiche nicht verwenden.

## Zeiträume und Zeitbezug

- Zeitraum bei `get_report` und `get_kpis`: `period` = `custom` mit `start_date` und `end_date` (JJJJ-MM-TT).
- Bei `get_fact_table` gilt `from`/`to` (JJJJ-MM-TT, Berliner Tag, beide oder keines). Das Fenster bezieht sich je Tabelle auf:
  - `contacts`: Eingang (`created_at`)
  - `appointments`: Terminbeginn (`starts_at`)
  - `activities`: Aktivitätszeit (`occurred_at`)
  - `reservations`: Anlage der Reservierung (`created_at`)
- Zeiten in den Faktentabellen sind UTC, Anzeige in Europe/Berlin.
- Ausnahme: "Neue Reservierungen" rechnet nach dem UTC-Datum von `reservation_fee_paid_date`, Ende einschließlich, nicht nach Berlin umrechnen.

## Definitionen

- **Eingang**: `created_at` des Kontakts, nicht der Abschluss.
- **Erstkontakt**: Meilenstein `reached_at`. Ein gehaltener Ersttermin oder eine Reservierung zählt auch als erreicht (wie `get_report`).
- **Meilensteine** (`reached_at`, `has_reservation`) zählen bis Fensterende.
- **Reserviert**: Spalte `has_reservation` bei Kontakten. Bei Reservierungen: Status `reserviert`, `notartermin` oder `notarvorbereitung` und `reservation_fee_paid_date` gesetzt, ohne Zeitraum (Dashboard-Karte "Reservierungen", eine Kohorte).
- **Neue Reservierungen**: Zeilen mit `reservation_fee_paid_date` im Zeitraum, unabhängig vom Status. `null` heißt Gebühr nicht bezahlt. Tabelle ohne `from`/`to` laden, denn das Fenster filtert `created_at`.
- **Quote**: Kontakte mit `has_reservation` geteilt durch Kontakte derselben Eingangskohorte; nur gesamt, je Quelle oder Kampagne, nie je Berater.
- **Kohorte**: nur Zeilen mit `has_lead_profile`. Direkt- und Bestandskunden verfälschen sonst die Quoten.

## Rechenregeln aus `howto`

- Kontakte nur einmal zählen (Schlüssel `contact_id`).
- Alle Seiten laden, bevor gerechnet wird: die Tabelle ist erst bei `next_page` = `null` komplett (max. 500 Zeilen je Aufruf).
- Stornierte Reservierungen (`status`) ausschließen, wenn Abschluss gemeint ist.
- Personen-Spalten `null` heißt nicht sichtbar, nicht niemand.
- `gross_margin` und `contribution_margin` `null` = nicht sichtbar, nicht 0. `total_commission` und `own_commission` sind der dem Betrachter zurechenbare Anteil, 0 kann "nicht dir zurechenbar" heißen.
- Reservierungen gelöschter und Demo-Kontakte fehlen, Summen können unter dem KPI-Dashboard liegen.
- `view` (nur `contacts`) ist der erste Treffer in der Reihenfolge closed, parked, neglected, open, customers, sonst all.

## Zahlen je Berater

- Der Connector liefert je Berater nur Rohzahlen (zum Beispiel Leads, Anrufe, gehaltene Ersttermine, Reservierungen, überfällige Aufgaben), alphabetisch nach Name, für Berechtigte. Keine Quoten, Trends oder Rangplätze je Person.
- Keine Rangliste: ordne nicht nach Leistung, vergib keine Plätze und bewerte niemanden. Summen für das Team sind erlaubt.
- `get_kpis` kennt keine Rangliste.

## Sicht

Je nach Recht sieht der Nutzer alle, sein Team oder nur eigene Daten. Der Fehler `forbidden` oder `null` heißt "nicht sichtbar", nie 0.
