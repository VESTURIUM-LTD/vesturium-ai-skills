---
name: objekt-aufnehmen
description: Verwende das, wenn der Nutzer Unterlagen zu einem Objekt oder Bauträgerprojekt gibt, das in Vesturium angelegt oder gepflegt werden soll (Exposé-PDF, Preisliste, Teilungserklärung, Grundrisse, Energieausweis, Fotos) oder sagt "lege dieses Projekt an", "nimm die Wohnungen auf", "lade die Unterlagen zum Projekt hoch", "bereite das Objekt auf" oder "was fehlt bis zur Freigabe".
---

# Objekt aufnehmen

Aus Unterlagen ein Projekt mit Wohneinheiten (WE) in Vesturium anlegen, Medien zuordnen und zeigen, was bis zur Freigabe und für ein gutes Exposé fehlt.

## Regeln

- Rufe zuerst `whoami` auf. Fehlt ein Werkzeug in der Liste (Recht oder Modul fehlt), sage, welcher Teil nicht geht, und mache den Rest.
- Nutze nur Werkzeuge und Parameter, die der Connector anbietet.
- Zeige jede Sammel-Anlage zuerst als Vorschau ("das lege ich an"), führe sie erst nach dem Ja des Nutzers aus.
- Erfinde nichts. Fehlt ein Wert, bleibt er leer: nie aus einer Nachbareinheit, einem Rechenbeispiel oder Vorwissen füllen. Pflichtangaben erfragst du.
- Widersprechen sich Unterlagen, löse das nie still auf: zeige beide Werte mit Quelle, der Nutzer entscheidet.
- Umgehe keine Bestätigung des Connectors und bündle keine Bestätigungen.
- Schließe immer ab mit: was angelegt oder geändert wurde, was gescheitert ist (mit Grund aus der Antwort), was der Nutzer noch tun muss. Keine Rohantworten.

## Nachschlagen

Lies diese Dateien, bevor du den jeweiligen Schritt machst:

- `references/unterlagen.md` – welche Quelle bei Widerspruch gilt, Kategorien für den Upload und was sie auslösen, Checklistenpunkte. Vor Schritt 1 und Schritt 8.
- `references/felder.md` – was die Felder in Vesturium genau bedeuten und wie das System mit ihnen rechnet (Preis, Stellplatz, Miete, Hausgeld, Miteigentumsanteil). Vor Schritt 5.
- `references/qualitaet.md` – was ein Objekt in Vesturium vollständig macht, Bilder fürs Exposé, Sichtbarkeit und Status, was nur der Nutzer in der Oberfläche erledigt. Vor Schritt 9.

## Schritte

1. Lies alle Unterlagen. Baue das Einheiten-Verzeichnis aus der verlässlichsten Quelle (Teilungserklärung, Aufteilungsplan, Wohnflächenberechnung), Preise und Mieten aus der aktuellen Preisliste oder Tabelle.
2. Rufe `get_field_metadata` auf (gültige Felder, Datentypen, erlaubte Werte). Fehlt das Werkzeug, arbeite mit den Parametern der Anlage-Werkzeuge.
3. Prüfe mit `list_projects` (Parameter `search`), ob das Projekt schon existiert – ein Projektname darf im Unternehmen nur einmal vorkommen. Gibt es einen Treffer, frage, ob du dort Einheiten ergänzen sollst (`list_properties` mit `project_id`), statt ein zweites Projekt anzulegen.
4. Kläre vor der Vorschau, was nur der Nutzer entscheiden kann:
   - **Projekttyp** (`project_type`: 0 Neubau, 1 Sanierung durch Bauträger, 2 Bestand saniert, 3 Bestand). Er bestimmt Checkliste und Exposé-Vorlage; ein späterer Wechsel ersetzt die ganze Checkliste. Ist er nicht eindeutig, frage.
   - **Stellplätze**: fest zu einer Einheit oder im Pool, und ob der Listenpreis der Wohnung den Stellplatz schon enthält (siehe Schritt 7).
   - **Bundesland**, wenn es nicht in den Unterlagen steht (du darfst es aus PLZ und Ort vorschlagen).
   - Alles Steuerliche (AfA-Art, Denkmal, Sanierungsgebiet, Grundstücksanteil): nur übernehmen, wenn es ausdrücklich in den Unterlagen steht, sonst bestätigen lassen.
5. Zeige die Vorschau als Tabelle: Projekt (Name, Projekttyp, Straße, Hausnummer, PLZ, Ort, Bundesland) und je WE Nummer, Einheitentyp, Etage, Fläche, Zimmer, Kaufpreis inkl. Möbel, Monatsmiete, Miteigentumsanteil – jeweils mit Quelle. Markiere Lücken, unsichere und abgeleitete Werte. Warte auf das Ja.
6. Lege das Projekt mit `create_project` an. Pflicht: `name`, `street`, `house_number`, `city`, `state`, `zip_code`; setze `project_type` gleich mit. Lass `latitude`/`longitude` weg, wenn sie nicht in den Unterlagen stehen; scheitert das Anlegen, weil die Adresse nicht gefunden wird, frage nach den Koordinaten und rate sie nicht. Text für Interessenten gehört in `special_features` (Liste aus Einträgen mit `title` und `description`): das Feld `description` des Projekts erscheint nicht im Exposé. Neue Projekte starten offline.
   - Antwortet das Werkzeug mit `no_free_project_slot` (kein freier Projekt-Platz): rufe nicht erneut auf. Zeige den Hinweis der Antwort wörtlich: Der Nutzer legt das Projekt in Vesturium selbst an und bestätigt den Mehrpreis dort. Danach arbeitest du mit diesem Projekt weiter (`list_projects`). Kostenpflichtige Schritte löst du im Chat nie aus.
7. Lege die Einheiten mit `create_properties` an, höchstens 50 pro Aufruf (`items`, mehr in Pakete teilen). Pflicht je Einheit: `project_id`, `unit_number`, `property_type`, `size_sqm`, `rooms`, `gesamtinvestition`, `monthly_rent`.
   - `unit_number` nur die Kennung ohne "WE", z. B. `01`; Format im Projekt einheitlich.
   - `property_type`: `apartment`, `studio`, `penthouse` oder `maisonette`. Den Einheitentyp der Oberfläche setzt du mit `property_usage` (`condominium` Wohnung, `wg_apartment`, `micro_apartment`, `commercial_other` Gewerbe, `global_object`). Lege Laden, Büro oder Praxis nicht ungefragt als Wohnung an.
   - `gesamtinvestition` ist der Kaufpreis der Einheit inklusive Möbel, **ohne** Kaufnebenkosten und beim Anlegen **ohne** Stellplätze. `size_sqm` und `gesamtinvestition` müssen größer als 0 sein; `rooms` und `monthly_rent` dürfen 0 sein (Leerstand), aber nicht fehlen.
   - Sende beim Anlegen weder `active` noch `visibility`: Status und Sichtbarkeit sind Schritt 10.
   - Jede Einheit wird einzeln gespeichert. Prüfe `results` je Eintrag auf `failed` und wiederhole nur die gescheiterten. Ist `publication_blockers` in der Antwort nicht leer, sind die Einheiten als Entwurf (Pre-Sale) ohne Status "Frei" entstanden – das ist bei neuen Projekten normal, nenne es im Ergebnis. Eine leere Liste heißt: nichts sperrt.
   - Stellplätze danach mit `create_parking_space` (Pflicht `project_id`, `identifier`, `parking_type`: `parking_space`, `garage`, `duplex_garage`, `underground_parking`, `carport`, `parking_garage`). Mit `property_id` gehört er fest zu einer Einheit, ohne in den Pool. **Achtung Doppelzählung:** Ein fester Stellplatz mit `purchase_price` erhöht die Gesamtinvestition der Einheit automatisch um diesen Preis. Enthält der Listenpreis den Stellplatz schon, frage vorher nach; einen von dir herausgerechneten Preis ohne Stellplatz zeigst du in der Vorschau als abgeleitet und lässt ihn bestätigen. Ein Sondernutzungsrecht in der Teilungserklärung ist noch keine Zuordnung zu einer Einheit.
   - Den Preis der Wohnung allein (`apartment_price`, ohne Möbel und Stellplätze) setzt du nur bei Bedarf danach mit `update_properties`; sende nie `apartment_price` und `gesamtinvestition` zusammen.
8. Medien: Bietet der Connector ein Werkzeug zum Hochladen direkt aus dem Chat, nutze dieses zuerst. Sonst gilt:
   - Kannst du selbst HTTP-Anfragen senden und hast die Dateien in deiner Umgebung: `create_media_upload` (`entity` `project` oder `property`, `entity_id`, `kind` `images` oder `documents`, `files` mit `filename`, `content_type`, `size`), dann jede Datei per HTTP PUT an ihre `upload_url`, dann `finalize_media_upload` mit `session_id` und `items` (je Datei ein Eintrag mit `staged_id` und `category`). Kommt `upload_incomplete`, wiederhole PUT und Abschluss nur für die Dateien in `missing`.
   - Kannst du nicht senden: rufe `upload_media` ohne `files` auf. Es liefert den Link zum Medien-Tab des Projekts, und der Nutzer lädt selbst hoch. Prüfe danach mit `list_media`, was angekommen ist.
   - Die Kategorie entscheidet, was im Exposé erscheint und was die Checkliste abhakt. Grundrisse einer Wohnung gehören als **Bild** an die Einheit; die erste Außenansicht wird das Titelbild (Reihenfolge mit `reorder_images`). Ein neues Kaufvertragsmuster (`purchase_contract_template`) stuft das bisherige des Projekts zu "Sonstige" herab – sage das vor dem Upload.
9. Rufe nach Anlage und Upload `get_readiness` mit der `project_id` auf. Felder, Bilder und Dokumente hakt Vesturium selbst ab – setze solche Punkte nicht von Hand. Nenne, was offen bleibt, und prüfe zusätzlich die Exposé-Qualität nach `references/qualitaet.md`. `update_checklist_item` (`item_id` = `id` des Punkts) nutzt du nur auf ausdrücklichen Wunsch des Nutzers für einen benannten Punkt, und nie von dir aus `not_needed`.
10. Status und Sichtbarkeit: Ändere sie nur, wenn der Nutzer es ausdrücklich verlangt und `get_readiness` keinen sperrenden Punkt mehr zeigt. Sage vorher, dass der Vertrieb benachrichtigt wird und ein aktives Projekt einen Projekt-Platz belegt. Dann `set_project_visibility` und für Einheiten, die als Entwurf entstanden sind, `set_property_visibility` plus `set_property_status` mit `status` = `1` (Frei; Reservierungsstatus setzt du nie von Hand). Bei `publication_blocked` zeige die Punkte und rufe nicht erneut auf. Fehlt ein freier Platz, gilt Schritt 6: Hinweis zeigen, der Nutzer schaltet in Vesturium selbst frei.

## Ergebnis

Deine Abschlussnachricht enthält:

- Angelegt: Projekt (Name, id), Anzahl Einheiten, Stellplätze (fest/Pool), hochgeladene Dateien mit Kategorie.
- Gescheitert: je Eintrag der Grund aus der Antwort.
- Offen gelassen oder abgeleitet: Werte, die du nicht sicher lesen konntest, mit Quelle.
- "Bis zur Freigabe fehlt:" die offenen Punkte aus `get_readiness`, sperrende zuerst.
- "Für ein gutes Exposé fehlt:" höchstens fünf Punkte nach `references/qualitaet.md`.
- Was der Nutzer selbst tun muss (fehlende Angaben, Uploads über den Link, Sichtbarkeit, Dinge in der Oberfläche).
