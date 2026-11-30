# Felder: was Vesturium darunter versteht

Gültige Feldnamen und Werte liefern `get_field_metadata` und die Schemas der Werkzeuge. Hier steht nur, was davon abweicht, was man erwarten würde, oder wie das System damit rechnet.

## Preis

- `gesamtinvestition` (in der Oberfläche "Kaufpreis inkl. Möbel"): Kaufpreis der Einheit inklusive Möbel, **ohne** Kaufnebenkosten – auch wenn der Feldname nach "alles zusammen" klingt.
- Fest zugeordnete Stellplätze rechnet Vesturium selbst dazu: Ein Stellplatz mit `property_id` und `purchase_price` erhöht die Gesamtinvestition der Einheit um diesen Preis, Löschen senkt sie wieder.
- `apartment_price` (nur `update_properties`): Wohnung ohne Möbel und Stellplätze. Wird er gesetzt, rechnet Vesturium die Gesamtinvestition neu (Wohnung + `purchase_price_furniture` + feste Stellplätze). Nie zusammen mit `gesamtinvestition` senden.
- Preis je m² und Bruttomietrendite rechnet Vesturium selbst – nicht eintragen, aber zum Gegenprüfen deiner Werte nutzen.
- `developer_purchase_price` ist der interne Einkaufspreis. Nie aus Vertriebsunterlagen ableiten.
- `land_value` ist ein Betrag in Euro, kein Prozentsatz.

## Miete und Vermietung

- `monthly_rent`: Netto-Kaltmiete der Wohnung pro Monat. Stellplatzmiete gehört an den Stellplatz. Bei Wohngemeinschaften die Summe der Zimmermieten.
- `rental_type`: 0 bestandsvermietet (tatsächliche Miete), 1 Mietpool, 2 Betreiber, 3 Neuvermietung bei Übergabe (erwartete Miete – in der Vorschau als Prognose kennzeichnen).
- Mietzuschuss des Verkäufers gibt es nur bei bestandsvermietet und speichert nur vollständig (Betrag, Laufzeit über 0, Auszahlung). Erstvermietungsgarantie nur bei Neuvermietung, mit Laufzeit in Monaten.

## Hausgeld und Rücklage (je Monat, Anteil dieser Einheit)

- `hoa_costs`: nicht umlagefähiges Hausgeld. `operation_cost_tenant`: umlagefähige Betriebskosten. `maintenance_reserve`: monatliche Zuführung zur Rücklage.
- `maintenance_reserve_balance`: angesparter **Bestand** – an der Einheit der Anteil der Einheit, am Projekt der Bestand der ganzen Gemeinschaft.
- `management_fee` ist die Verwaltung des Sondereigentums, nicht die WEG-Verwaltergebühr.
- Ist die Aufteilung in umlagefähig und nicht umlagefähig nicht ausgewiesen, lass die Felder leer und frage nach.
- Leere Felder rechnen im Exposé still mit Annahmen: Betriebskosten 0 €, Rücklage pauschal 50 €; ohne `land_value` 20 % Grund und Boden. Nenne das dem Nutzer.

## Einheit

- `unit_number`: nur die Kennung, ohne "WE" (die Oberfläche setzt es davor). Buchstaben und Lagewörter gehören dazu ("48 B", "2 links").
- `property_type` ist ein Pflicht-Altfeld (`apartment`, `studio`, `penthouse`, `maisonette`). Der Einheitentyp der Oberfläche ist `property_usage`.
- `object_share_owner` ist ein **Bruch zwischen 0 und 1**: "552/10.000" → 0.0552, "5,52 %" → 0.0552. Fehlt er, wirkt eine Sanierungsmaßnahme für die Einheit steuerlich nicht.
- `floor` ist Text in Kurzform (`EG`, `1.OG`, `DG`), Lagezusatz erlaubt.
- `balcony` ist eine Liste aus `BALCONY`, `LOGGIA`, `TERRACE`, `ROOF_TERRACE`, `CONSERVATORY`.
- `has_cellar` ist das eigene Kellerabteil der Einheit; nicht erwähnt heißt leer, nicht "nein". `has_basement` am Projekt: Gebäude ist unterkellert.

## Projekt

- `project_type`: 0 Neubau, 1 Sanierung durch den Bauträger (Fertigstellung in der Zukunft), 2 bereits sanierter Bestand, 3 Bestand. Eine KfW-Förderung ändert den Typ nicht.
- `renovation_year` ist die jüngste **abgeschlossene** Sanierung; Geplantes gehört nicht hinein.
- `energy_consumption` ist die Endenergie, `primary_energy_consumption` die Primärenergie – nie dieselbe Zahl in beide Felder. `energy_certificate_issued_at` mit eintragen, wenn es auf dem Ausweis steht.
- `move_in_ready_date` ist der Start von Miete und Abschreibung in der Projektion; nur bei konkretem Datum setzen.
- `mabv_rates`: jede Rate braucht ein Fälligkeitsdatum, die Summe soll 100 % ergeben. Ein Betrag bei der Sanierungsmaßnahme am Gebäude braucht auch das Fertigstellungsdatum.
- Steuerfelder (`afa_type`, `tax_regime`, `renovation_costs` und verwandte) nur bei ausdrücklicher Angabe in den Unterlagen, sonst vom Nutzer bestätigen lassen.

## Stellplatz

- `parking_type`: `parking_space`, `garage`, `duplex_garage`, `underground_parking`, `carport`, `parking_garage`. `identifier` wie im Dokument ("TG 12"), höchstens 50 Zeichen.
- Fest (`property_id` gesetzt): wird immer mit der Wohnung verkauft, Preis und Miete zählen zur Einheit. Pool (ohne `property_id`): zu jeder Wohnung des Projekts dazuwählbar.

## Immer vom Nutzer bestätigen lassen

Pflichtfelder bei Lücken, alle Steuerfelder, Zuordnung Stellplatz zu Einheit, Gewerbeeinheiten, Bundesland, Widersprüche zwischen Unterlagen und jeder Wert, den du abgeleitet statt abgelesen hast.
