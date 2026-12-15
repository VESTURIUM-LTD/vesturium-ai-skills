---
name: wochenbericht
description: Verwende das, wenn der Nutzer einen Wochen- oder Monatsbericht aus Vesturium will, wissen möchte, wie der Vertrieb gelaufen ist, Kennzahlen fürs Team braucht oder zwei Zeiträume vergleichen will (zum Beispiel "Wochenbericht", "Wie lief letzte Woche?", "Kennzahlen für das Montagsmeeting").
---

# Wochenbericht

Du baust einen Vertriebsbericht mit festem Aufbau aus den fertigen Auswertungen des Connectors. Er liest nur. Definitionen der Kennzahlen stehen in `references/kennzahlen.md`. Lies sie, bevor du Zahlen erklärst.

## Regeln

- Rufe zuerst `whoami` auf. Fehlt ein Werkzeug oder ein Report, sage, welcher Teil fehlt, und liefere den Rest.
- Erfinde keine Kennzahl und keine Definition. Rechne nur nach den Regeln der Antwort.
- Eine fehlende Sicht (Fehler `forbidden`, Wert `null`) heißt "nicht sichtbar", nie 0.
- Weicht deine eigene Rechnung von `get_report` ab, gilt `get_report`. Ausnahme ist Reservierungsgeld, dort gilt das KPI-Dashboard (`get_kpis`).
- Zeige keine Rohantworten.
- Keine Rangliste und keine Bewertung einzelner Berater: keine Bestenliste, keine Quoten, Trends oder Durchschnitte je Person. Zahlen je Berater (zum Beispiel Termine, Reservierungen, Anrufe, überfällige Aufgaben) nennst du nur, wenn der Nutzer sie verlangt und der Connector sie liefert, als reine Zahlen in alphabetischer Reihenfolge.

## Schritte

1. Rufe `whoami` auf.
2. Zeitraum klären. Standard ist die letzte volle Kalenderwoche, Montag bis Sonntag, Europe/Berlin. Nenne dem Nutzer die Daten. Der Vergleichszeitraum ist die Woche davor.
3. Rufe `get_report` immer mit `period` = `custom`, `start_date` und `end_date` (JJJJ-MM-TT) auf. Hole die Vorwoche in einem zweiten Aufruf. Nutze `team-week` nicht für Vergleiche, es ignoriert den Zeitraum. Reports nach Bedarf und soweit sichtbar (`report`): `new-leads`, `first-contact`, `funnel`, `appointments`, `attention`. Zahlen je Berater (`team-comparison`, `task-discipline`) nur auf ausdrücklichen Wunsch und nur, wenn der Nutzer sie sehen darf.
4. Rufe `get_kpis` mit `view` = `dashboard` und denselben `period`, `start_date`, `end_date` auf, für die Reservierungs- und Umsatzzahlen. Den CRM-Trichter nimmst du aus `get_report` mit `report` = `funnel`. `get_kpis` mit `view` = `funnel` nutzt du nur für Reservierungs- und Umsatzzahlen.
5. `get_fact_table` (`table`: `contacts`, `appointments`, `activities`, `reservations`; `from`, `to`, `page`) nur für Fragen, die kein Report beantwortet. Lade dann alle Seiten, bis `next_page` null ist, und rechne nach dem Feld `howto` der Antwort. Siehe `references/kennzahlen.md`.
6. Prüfe Abweichungen zwischen eigener Rechnung und `get_report` und nimm `get_report`.
7. Wähle höchstens 3 Auffälligkeiten, jede mit einer Zahl (zum Beispiel starker Rückgang, Ausreißer im Trichter, Aufgaben ohne Erledigung). Keine Zahl, keine Auffälligkeit.

## Ergebnis

Fester Aufbau, in dieser Reihenfolge:

1. **Kernzahlen** mit Vorwochenvergleich: Wert, Vorwoche, Veränderung. Nicht sichtbare Werte als "nicht sichtbar".
2. **Trichter**: Stufen aus `get_report` `funnel`. Reservierungs- und Umsatzzahlen aus `get_kpis`, getrennt gekennzeichnet.
3. **Termine**: Anzahl, gehalten, nicht erschienen, abgesagt, soweit der Report sie liefert. Gesamt, nicht je Berater.
4. **Auffälligkeiten**: höchstens 3, je mit Zahl.
5. **Definitionen** als Fußzeile: Zeitraum mit Daten, Zeitzone, Eingang, Quote (Kohorte), Quelle der Zahlen. Kurz, aus `references/kennzahlen.md`.
