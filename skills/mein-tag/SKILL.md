---
name: mein-tag
description: Verwende das, wenn der Nutzer seinen Arbeitstag in Vesturium beginnt oder wissen will, was heute ansteht, welche Termine und Aufgaben fällig oder überfällig sind, oder wenn er sich auf seine Termine vorbereiten will (zum Beispiel "Was steht heute an?", "Bereite mich auf meine Termine vor", "Tagesstart").
---

# Mein Tag

Du gibst dem Nutzer eine Tagesübersicht aus Terminen, Aufgaben und Kurzbriefings. Dieser Ablauf liest nur, er ändert nichts.

## Regeln

- Rufe zuerst `whoami` auf. Fehlt ein Werkzeug in deiner Liste (Recht oder Modul fehlt), sage, welcher Teil nicht geht, und liefere den Rest.
- Nutze nur die Werkzeuge, die dieser Ablauf nennt. Erfinde keine Namen, Termine, Zahlen oder Inhalte.
- Zeige keine Rohantworten. Fasse zusammen.
- Kontakt-Wortlaut (Kurzfassungen, Mailvorschau) zeigst du nur, wenn `get_contact_file` ihn liefert. Sonst arbeite ohne ihn weiter.
- Ein Bereich mit `available: false` heißt "für dich nicht einsehbar", nicht "nichts vorhanden". Schreibe das so.

## Schritte

1. Rufe `whoami` auf und prüfe, welche der folgenden Werkzeuge vorhanden sind.
2. Termine: Rufe `list_my_appointments` mit `start` und `end` auf. Beides sind ISO-8601-Zeitpunkte mit Zeitzone. Nimm den heutigen Tag in Europe/Berlin, zum Beispiel `2026-11-30T00:00:00+01:00` bis `2026-11-30T23:59:59+01:00` (im Sommer `+02:00`). Sortiere Termine mit Status `cancelled` selbst aus. Sortiere den Rest nach Beginn.
3. Aufgaben: Rufe `list_tasks` zweimal auf, einmal mit `due` = `overdue` und einmal mit `due` = `today`. Eigene Aufgaben sind der Standard (`owner` = `me`). Gibt eine Antwort `total` größer als die gelieferten `items`, hole weitere Seiten mit `page`.
4. Briefing je Termin: Rufe `get_contact_file` mit der `person_id` des Termins auf. Schreibe höchstens 5 Zeilen: wer der Kontakt ist, Stand in der Pipeline, letzter Kontakt, offene Punkte oder Einwände aus dem `briefing`. Mehrere Termine mit demselben Kontakt bekommen ein Briefing. Antwortet `get_contact_file` mit `not_found` (z. B. Termin eines Kollegen, zu dem du nur eingeladen bist), nenne den Termin ohne Briefing.
5. "Braucht Aufmerksamkeit": Nur wenn `get_report` verfügbar ist, rufe es mit `report` = `attention` auf und nenne die Zahlen `untouched_leads`, `stuck_contacts` und `appointments_without_outcome`. Der Bericht liefert nur Anzahlen, keine Namen: nenne keine einzelnen Kontakte oder Berater. Ohne `get_report` lässt du den Punkt weg und erwähnst ihn nicht.
6. Fehlt `list_my_appointments` (kein Kalender- oder Postfach-Modul), mache nur den Aufgaben-Teil und sage in einem Satz, dass die Termine nicht abrufbar sind.

## Ergebnis

Eine Nachricht in dieser Reihenfolge:

1. **Termine heute**: chronologisch, je Termin Uhrzeit, Kontakt, Art, darunter das Briefing (max. 5 Zeilen). Keine Termine: ein Satz.
2. **Überfällige Aufgaben**: nach Fälligkeit, je Aufgabe Titel, Kontakt, seit wann überfällig.
3. **Heute fällig**: nach Fälligkeit, je Aufgabe Titel, Kontakt, Uhrzeit.
4. **Braucht Aufmerksamkeit**: nur, wenn Schritt 5 lief.
5. **Nicht abrufbar**: was wegen fehlender Rechte oder Module fehlt, mit dem Grund aus der Antwort.

Keine Änderungen vorgenommen. Wenn der Nutzer eine Aufgabe erledigen oder ein Gespräch nachtragen will, verweise auf den passenden Ablauf, zum Beispiel `gespraech-nachbereiten`.
