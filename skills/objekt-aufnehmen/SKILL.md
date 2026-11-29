---
name: objekt-aufnehmen
description: Verwende das, wenn der Nutzer Unterlagen zu einem Objekt oder Bauträgerprojekt gibt, das in Vesturium angelegt oder gepflegt werden soll (Exposé-PDF, Preisliste, Grundrisse, Fotos) oder sagt "lege dieses Projekt an", "nimm die Wohnungen auf", "lade die Unterlagen zum Projekt hoch" oder "was fehlt bis zur Freigabe".
---

# Objekt aufnehmen

Aus Unterlagen ein Projekt mit Wohneinheiten (WE) in Vesturium anlegen, Medien zuordnen und zeigen, was bis zur Freigabe fehlt.

## Regeln

- Rufe zuerst `whoami` auf. Fehlt ein Werkzeug in der Liste (Recht oder Modul fehlt), sage, welcher Teil nicht geht, und mache den Rest.
- Nutze nur Werkzeuge und Parameter, die der Connector anbietet.
- Zeige jede Sammel-Anlage zuerst als Vorschau ("das lege ich an"), führe sie erst nach dem Ja des Nutzers aus.
- Erfinde nichts: fehlende Pflichtangaben (Preise, Flächen, Mieten, Adresse) erfragst du, du schätzt nie.
- Umgehe keine Bestätigung des Connectors und bündle keine Bestätigungen.
- Schließe immer ab mit: was angelegt oder geändert wurde, was gescheitert ist (mit Grund aus der Antwort), was der Nutzer noch tun muss. Keine Rohantworten.

## Schritte

1. Lies die Unterlagen. Welche Unterlage welche Angaben liefert, steht in `references/unterlagen.md`; lies die Datei, wenn du Dokumente oder Checklistenpunkte zuordnen musst.
2. Rufe `get_field_metadata` auf (gültige Felder, Datentypen, erlaubte Werte). Fehlt das Werkzeug, arbeite mit den Parametern der Anlage-Werkzeuge.
3. Prüfe mit `list_projects` (Parameter `search`), ob das Projekt schon existiert. Gibt es einen Treffer, frage, ob du dort Einheiten ergänzen sollst (`list_properties` mit `project_id`), statt ein zweites Projekt anzulegen.
4. Zeige die Vorschau als Tabelle: Projekt (Name, Straße, Hausnummer, PLZ, Ort, Bundesland) und je WE Nummer, Typ, Fläche, Zimmer, Gesamtinvestition, Monatsmiete, Wohnungspreis. Markiere Lücken. Frage Pflichtangaben nach und warte auf das Ja.
5. Lege das Projekt mit `create_project` an. Pflicht: `name`, `street`, `house_number`, `city`, `state`, `zip_code`. Lass `latitude`/`longitude` weg, wenn sie nicht in den Unterlagen stehen. Neue Projekte starten offline.
   - Antwortet das Werkzeug mit `confirm_overage_required`: zeige den Hinweis der Antwort wörtlich. Wiederhole den Aufruf mit `confirm_overage=true` nur nach ausdrücklichem Ja des Nutzers.
   - Antwortet es mit `license_required`: rufe nicht erneut auf, sage dem Nutzer, dass er unter "Abo & Rechnung" eine Lizenz kaufen muss.
6. Lege die Einheiten mit `create_properties` an, höchstens 50 pro Aufruf (`items`, mehr in Pakete teilen). Pflicht je Einheit: `project_id`, `unit_number`, `property_type`, `size_sqm`, `rooms`, `gesamtinvestition`, `monthly_rent`.
   - `unit_number` nur die Nummer ohne "WE", z. B. `01`.
   - `property_type`: `apartment`, `studio`, `penthouse` oder `maisonette`.
   - Der Wohnungspreis `apartment_price` lässt sich beim Anlegen nicht setzen: setze ihn danach mit `update_properties` (je Eintrag `property_id` plus `apartment_price`).
   - Jede Einheit wird einzeln gespeichert. Prüfe `results` je Eintrag auf `failed` und wiederhole nur die gescheiterten.
7. Stellplätze: lege sie mit `create_parking_space` an (Pflicht `project_id`, `identifier`, `parking_type`: `parking_space`, `garage`, `duplex_garage` oder `underground_parking`). Mit `property_id` gehört er fest zu einer Einheit, ohne in den Pool.
8. Medien: Bietet der Connector ein Werkzeug zum Hochladen direkt aus dem Chat, nutze dieses zuerst. Sonst gilt:
   - Kannst du selbst HTTP-Anfragen senden und hast die Dateien in deiner Umgebung: `create_media_upload` (`entity` `project` oder `property`, `entity_id`, `kind` `images` oder `documents`, `files` mit `filename`, `content_type`, `size`), dann jede Datei per HTTP PUT an ihre `upload_url`, dann `finalize_media_upload` mit `session_id` und `items` (je Datei ein Eintrag mit `staged_id` und `category`; Bildtyp bzw. Dokumenttyp, siehe `references/unterlagen.md`). Kommt `upload_incomplete`, wiederhole PUT und Abschluss nur für die Dateien in `missing`.
   - Kannst du nicht senden: `get_media_upload_link` und der Nutzer lädt selbst hoch. Prüfe danach mit `list_media`, was angekommen ist.
9. Rufe nach Anlage und Upload `get_readiness` mit der `project_id` auf. Felder, Bilder und Dokumente hakt Vesturium selbst ab – setze solche Punkte nicht von Hand. Nenne, was danach offen bleibt. `update_checklist_item` (`item_id` = `id` des Punkts) nutzt du nur auf ausdrücklichen Wunsch des Nutzers für einen benannten Punkt, und nie von dir aus `not_needed`.
10. Status und Sichtbarkeit: Ändere sie nur, wenn der Nutzer es ausdrücklich verlangt und `get_readiness` keinen Blocker mehr zeigt. Dann `set_project_visibility` bzw. `set_property_visibility`. Bei `publication_blocked` zeige die Blocker und rufe nicht erneut auf; bei `confirm_overage_required` gilt dieselbe Regel wie in Schritt 5.

## Ergebnis

Deine Abschlussnachricht enthält:

- Angelegt: Projekt (Name, id), Anzahl Einheiten, Stellplätze, hochgeladene Dateien mit Kategorie.
- Gescheitert: je Eintrag der Grund aus der Antwort.
- "Bis zur Freigabe fehlt:" die offenen Punkte aus `get_readiness`, Pflichtpunkte zuerst.
- Was der Nutzer selbst tun muss (fehlende Angaben, Uploads über den Link, Sichtbarkeit setzen).
