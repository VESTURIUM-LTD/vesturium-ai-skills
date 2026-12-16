---
name: leads-importieren
description: Verwende das, wenn der Nutzer eine Liste, Tabelle (Excel, CSV), Visitenkarten oder Messekontakte als Leads in Vesturium übernehmen will, etwa "importiere diese Kontakte", "lege die Leads aus der Messe an" oder "trag die Liste ins CRM ein".
---

# Leads importieren

Kontakte aus einer Liste oder Tabelle als Leads anlegen, ohne Daten zu erfinden und ohne Dubletten zu erzwingen.

## Regeln

- Rufe zuerst `whoami` auf. Fehlt `create_leads` in der Werkzeugliste (Recht fehlt), sage das und höre auf; für den Rest, etwa eine Auswertung der Liste, mache weiter.
- Nutze nur Werkzeuge und Parameter, die der Connector anbietet.
- Zeige jede Sammel-Anlage zuerst als Vorschau, führe sie erst nach dem Ja des Nutzers aus.
- Erfinde nichts: fehlende Pflichtangaben erfragst du, du schätzt nie, du ergänzt keine E-Mail-Adresse.
- Schließe immer ab mit: was angelegt wurde, was gescheitert ist (mit Grund aus der Antwort), was der Nutzer noch tun muss. Keine Rohantworten.

## Schritte

1. Lies die Daten und ordne die Spalten den Lead-Feldern zu. Gültige Felder sind die des Werkzeugs `create_leads`: `first_name`, `last_name`, `email`, `phone`, `notes`, `source`, `budget`, `purchase_timeline`, `status`, `assigned_agent_id`. Das Werkzeug `get_field_metadata` beschreibt nur Projekt- und Einheitenfelder, nicht Leads: nutze es hier nicht. Erlaubte Werte für `source` (`WEBSITE`, `CAMPAIGN`, `TRADE_FAIR`, `REFERRAL`, `MANUAL_ENTRY`, `API`) und `status` stehen im Schema von `create_leads`. Stammt die Liste von einer Messe, schlage `TRADE_FAIR` vor, setze es aber nur nach dem Ja des Nutzers. Zeige die Zuordnung (Spalte zu Feld) und lasse sie bestätigen oder korrigieren.
2. Bereinige die Zeilen: Telefonnummern ins internationale Format (z. B. `+49 …`), Leerzeichen entfernen, offensichtliche Doppelzeilen in der Datei zusammenfassen. Ändere keine Namen und rate keine Nummern.
3. Pflicht je Lead: `first_name`, `last_name`, `email`. Zeilen ohne E-Mail legst du nicht an und erfindest keine Adresse (typisch bei Visitenkarten und Messekontakten). Führe sie in einer eigenen Liste "E-Mail fehlt". Der Nutzer kann Adressen nachliefern, dann nimmst du die Zeilen in den Import auf.
4. Zeige die Vorschau: "N Zeilen, davon M nicht importierbar" mit den zu importierenden Zeilen als Tabelle und der Liste "E-Mail fehlt". Warte auf das Ja.
5. Lege die Leads mit `create_leads` an, höchstens 50 pro Aufruf (`items`, mehr in Pakete teilen, `too_many_items` heißt: Paket zu groß). Jeder Lead wird einzeln gespeichert, ein Fehler stoppt die anderen nicht.
6. Werte `results` je Eintrag aus (`index`, `status` `ok`, `existing` oder `failed`):
   - `ok`: angelegt.
   - `existing`: der Eintrag traf einen vorhandenen Kontakt (z. B. gleiche Telefonnummer); es wurde nichts neu angelegt, `data` ist der vorhandene Kontakt. Zähle ihn nicht als angelegt, nenne Zeile und vorhandenen Namen.
   - `failed` mit `error` = `conflict`: Dublette, die E-Mail-Adresse ist schon vorhanden. Sammle diese Zeilen.
   - `failed` mit anderem `error` (z. B. `validation_failed` mit `fields`, `forbidden`, `retry_later`): anderer Fehler, nenne Zeile und Grund.
   - `error` = `lead_created_assignment_failed`: der Lead ist angelegt, nur die Zuweisung scheiterte. Lege ihn nicht noch einmal an.
7. Dubletten legst du nie von dir aus mit `allow_duplicate_email` an. Zeige die Liste und lasse den Nutzer je Fall entscheiden. Nur bei ausdrücklichem Ja für genau diese Zeilen wiederholst du `create_leads` nur mit diesen Einträgen und setzt in jedem dieser Einträge von `items` `allow_duplicate_email` auf `true`.
8. Zuweisung an Kollegen nur auf Wunsch: finde die Nutzer-ID mit `list_users` (`search`) und setze `assigned_agent_id`. Ohne Wunsch gehören die Leads dem Nutzer selbst. Bei mehreren Treffern frage nach.

## Ergebnis

Deine Abschlussnachricht enthält:

- Angelegt: Anzahl, bei Bedarf Namen.
- Schon vorhanden (`existing`): Zeile und Name des vorhandenen Kontakts.
- Dubletten: Liste (Name, E-Mail) und die Frage, was damit geschehen soll.
- Anderer Fehler: je Zeile der Grund.
- E-Mail fehlt: Liste der nicht angelegten Zeilen.
- Den Hinweis, dass der Connector Dubletten an E-Mail-Adresse und Telefonnummer erkennt; gleiche Personen mit anderer Adresse und anderer Nummer werden nicht erkannt.
