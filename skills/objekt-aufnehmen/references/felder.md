# Felder: Bedeutung, Formate, Plausibilität

Gültige Feldnamen und Werte liefert `get_field_metadata` bzw. das Schema der Werkzeuge. Diese Datei erklärt, was fachlich hineingehört.

## Preise

- `gesamtinvestition` (in der Oberfläche "Kaufpreis inkl. Möbel"): Kaufpreis der Einheit inklusive Möbel. **Ohne** Kaufnebenkosten (Grunderwerbsteuer, Notar, Makler). Fest zugeordnete Stellplätze rechnet Vesturium selbst dazu, sobald sie mit Preis angelegt sind.
- `apartment_price` (nur `update_properties`): Wohnung ohne Möbel und Stellplätze. Wird er gesetzt, rechnet Vesturium die Gesamtinvestition neu (Wohnung + Möbel + feste Stellplätze). Nie zusammen mit `gesamtinvestition` senden.
- `purchase_price_furniture`: Möbel, Küche, Möblierung.
- `developer_purchase_price`: interner Einkaufspreis. Nie aus Vertriebsunterlagen ableiten.
- Preis je m² und Bruttomietrendite rechnet Vesturium selbst. Nicht eintragen; nutze sie, um deine Werte gegen das Exposé zu prüfen.
- Ohne Kaufpreis zeigt das Exposé 0 € und keinen Finanzierungsrechner.

## Mieten

- `monthly_rent`: Netto-Kaltmiete der Wohnung pro Monat. Nicht Warmmiete, nicht Nebenkosten- oder Heizkostenvorauszahlung, nicht Hausgeld. Jahresmiete durch 12.
- Stellplatzmiete gehört an den Stellplatz (`monthly_rent` des Stellplatzes), nicht in die Miete der Einheit.
- Wohngemeinschaft: Summe aller Zimmermieten.
- Vermietete Bestandswohnung: tatsächliche Miete aus dem Mietvertrag. Neubau oder Leerstand: erwartete Miete aus der Preisliste – in der Vorschau als Prognose kennzeichnen.
- `rental_type`: 0 bestandsvermietet, 1 Mietpool, 2 Betreiber, 3 Neuvermietung bei Übergabe. Mietzuschuss des Verkäufers gibt es nur bei bestandsvermietet, Erstvermietungsgarantie nur bei Neuvermietung (mit Laufzeit in Monaten).
- Miete 0 ist erlaubt (Leerstand), leer ist nicht dasselbe wie 0.

## Hausgeld und Rücklage (je Monat, Anteil **dieser** Einheit)

- `hoa_costs`: nicht umlagefähiges Hausgeld (Verwaltung, Instandhaltung, Bankgebühren).
- `operation_cost_tenant`: umlagefähige Betriebskosten (Müll, Wasser, Reinigung, Hauswart, Allgemeinstrom, Heizung).
- `maintenance_reserve`: monatliche Zuführung zur Erhaltungsrücklage.
- `maintenance_reserve_balance`: angesparter **Bestand** – an der Einheit der Anteil der Einheit, am Projekt der Bestand der ganzen Gemeinschaft. Nicht mit der monatlichen Zuführung verwechseln.
- Immer den Anteil des Eigentümers nehmen, nie die Summe des Gebäudes. Saldo, Nachzahlung und Guthaben sind keine Soll-Werte. Negative Vorzeichen bedeuten Ausgabe: Betrag positiv eintragen.
- Jahreswerte durch 12. Angabe in €/m²: mal Wohnfläche; fehlt die Fläche, leer lassen.
- Ein einzelner Posten ist nicht das ganze Hausgeld, die monatliche Gesamtvorauszahlung kein einzelner Bestandteil. Ist die Aufteilung in umlagefähig und nicht umlagefähig nicht ausgewiesen: nicht aus Postennamen raten, leer lassen und nachfragen.
- Rücklage der Tiefgarage ist nicht die der Wohnung. `management_fee` ist die Verwaltung des Sondereigentums, nicht die WEG-Verwaltergebühr.
- Bleiben diese Felder leer, rechnet das Exposé mit Betriebskosten 0 €, Rücklage pauschal 50 € und 20 % Grund und Boden. Nenne das dem Nutzer.

## Fläche, Zimmer, Etage

- `size_sqm`: Wohnfläche (anrechenbare Summe; Balkon und Terrasse anteilig). Nicht Grundfläche, Bruttofläche oder Nutzfläche. "Mietfläche" im Exposé ist die Wohnfläche. Steht nur Nutzfläche da, als unsicher markieren.
- Fläche je Einheit, nie über Einheiten summieren und nie von der Nachbareinheit übernehmen.
- `rooms`: nur Wohn-, Schlaf-, Kinder- und Arbeitszimmer. Nicht Küche, Bad, Flur, Balkon, Keller, Abstellraum. Halbe Zimmer (2,5) sind erlaubt.
- `bathrooms`: Zahl getrennter Bäder und WCs.
- `floor`: Geschoss in Kurzform (`EG`, `1.OG`, `DG`, `UG`; Hochparterre = EG), Lagezusatz erlaubt. Bei Maisonetten die Geschosse wie im Dokument angeben. `total_floors` am Projekt ist die Zahl der Geschosse.
- `balcony`: Liste aus `BALCONY`, `LOGGIA`, `TERRACE`, `ROOF_TERRACE`, `CONSERVATORY`, mehrere möglich.
- `has_cellar`: eigenes Kellerabteil der Einheit. Nicht erwähnt heißt leer, nicht "nein". `has_basement` am Projekt: Gebäude ist unterkellert.

## Miteigentumsanteil

- `object_share_owner` ist ein **Bruch zwischen 0 und 1**: "552/10.000" → 0.0552, "5,52 %" → 0.0552, Spalte "in 10.000stel" mit 552 → 0.0552.
- Die Summe über alle Einheiten ist ungefähr 1. Fehlt der Anteil, wirkt eine Sanierungsmaßnahme für die Einheit steuerlich nicht.

## Jahre und Termine

- `construction_year`: Baujahr des Gebäudes. `renovation_year`: jüngste **abgeschlossene** Sanierung. Geplante oder beschlossene Maßnahmen gehören nicht hinein; mehrere Jahre in `modernizations`.
- Das Jahr auf einer Baugenehmigung ist meist das Antragsjahr, nicht die Fertigstellung.
- `heating_building_year`: Baujahr des Wärmeerzeugers, nicht des Gebäudes.
- `completion_date`, `move_in_ready_date`: nur bei konkretem Datum. Relative Angaben ("neun Wochen nach Beurkundung") leer lassen und dem Nutzer nennen. Bezugsfertig ab ist der Start von Miete und Abschreibung in der Projektion.

## Energie

- `energy_consumption`: Endenergie in kWh/(m²·a), aus Bedarf oder Verbrauch. Nicht der Anforderungs- oder Referenzwert, keine Werte in W/(m²·K). Primärenergie gehört in `primary_energy_consumption`. Nie dieselbe Zahl in beide Felder.
- `energy_certificate_type`: Bedarfsausweis `demand`, Verbrauchsausweis `consumption`. `energy_certificate_issued_at` mit eintragen, wenn es auf dem Ausweis steht.
- `energy_class`: `a_plus`, `a` bis `h`. Steht nur der Kennwert, darfst du die Klasse ableiten (A+ unter 30, A unter 50, B unter 75, C unter 100, D unter 130, E unter 160, F unter 200, G unter 250, sonst H) – als Ableitung kennzeichnen.
- Heizung steht unter "wesentliche Energieträger". Der Abschnitt zu erneuerbaren Energien ("keine") sagt nicht, dass es keine Heizung gibt.
- `heating_type`: Gas zentral `gas_central`, Gasetagenheizung `gas_floor`, Öl `oil_central`, Fernwärme `district_central`, Wärmepumpe `heat_pump_central`, Pellets `pellet_central`, Nachtspeicher `electric_floor`, Solarthermie `solar_thermal`. Ist nur der Brennstoff bekannt und die Verteilung unklar: die zentrale Variante als Annahme markieren oder nachfragen.

## Projekttyp, Gebäudetyp, Steuer

- `project_type`: 0 Neubau (eine KfW-Förderung ändert den Typ nicht), 1 Sanierung durch den Bauträger nach Kaufvertrag (Raten, Fertigstellung in der Zukunft), 2 bereits sanierter Bestand, 3 Bestand.
- `building_type`: `residential`, `mixed` (Wohn- und Geschäftshaus), `commercial`.
- Steuerfelder (`afa_type`, `tax_regime`, `renovation_costs`, `land_value` und verwandte) nur bei ausdrücklicher Angabe in den Unterlagen, sonst vom Nutzer bestätigen lassen. Ob Aufwand Erhaltung oder Herstellung ist, entscheidet der Steuerberater.
- `land_value` ist ein Betrag in **Euro**. Eine Prozentangabe ("Grundanteil 15 %") nie als Euro eintragen; umrechnen nur nach Bestätigung.
- Ratenplan nach MaBV (`mabv_rates`): jede Rate braucht ein Fälligkeitsdatum, die Summe soll 100 % ergeben. Ein Betrag bei der Sanierungsmaßnahme am Gebäude braucht auch das Fertigstellungsdatum.

## Stellplätze

- Art: Außenstellplatz `parking_space`, Garage `garage`, Doppelparker `duplex_garage`, Tiefgarage `underground_parking`, Carport `carport`, Parkhaus `parking_garage`. `identifier` wie im Dokument ("TG 12"), höchstens 50 Zeichen.
- `purchase_price` Verkaufspreis, `monthly_rent` Stellplatzmiete, `developer_purchase_price` Einkauf (leer zählt als 0).
- Fest (`property_id` gesetzt): wird immer mit der Wohnung verkauft, Preis und Miete zählen zur Einheit. Pool (ohne `property_id`): zu jeder Wohnung des Projekts dazuwählbar.

## Spaltenköpfe in Tabellen

| Spaltenkopf (Beispiele) | Feld |
|---|---|
| WE, WE-Nr., Wohnung Nr., Einheit | `unit_number` |
| Etage, Geschoss, Stockwerk, Lage | `floor` |
| Wohnfläche, Fläche, Größe, qm, m², Mietfläche | `size_sqm` |
| Zimmer, Zi., Räume | `rooms` |
| Kaufpreis, KP, Gesamtpreis, Verkaufspreis | `gesamtinvestition` (Stellplatz enthalten? prüfen) |
| Kaufpreis Wohnung (wenn Stellplatz und Möbel getrennt stehen) | `apartment_price` |
| Kaufpreis Stellplatz / Kaufpreis Möbel, Küche | Stellplatz `purchase_price` / `purchase_price_furniture` |
| Miete, Kaltmiete, Nettokaltmiete | `monthly_rent` |
| Stellplatzmiete | Stellplatz `monthly_rent` |
| Hausgeld nicht umlagefähig / umlagefähig, NK | `hoa_costs` / `operation_cost_tenant` |
| Rücklage (Zuführung) / Rücklage Bestand | `maintenance_reserve` / `maintenance_reserve_balance` |
| MEA, Miteigentumsanteil | `object_share_owner` (als Bruch) |
| Keller / Balkon, Terrasse, Loggia | `has_cellar` / `balcony` |
| Bodenwert, Grundstückswert (€) | `land_value` |
| Status (frei, reserviert, verkauft) | kein Feld beim Anlegen – dem Nutzer nennen |

- Ein Spaltenkopf mit "%" gehört nie in ein Euro- oder Zählfeld.
- Unklare Spalte: dem Nutzer zeigen, nicht raten.

## Zahlenformate

- Deutsches Komma ist der Dezimaltrenner, Nachkommastellen exakt erhalten ("51,039" ist 51.039, nicht 51039). Der Punkt ist Tausendertrenner ("405.000,00" ist 405000).
- "0,750" mit führender Null ist immer dezimal. "2.500" in einem Prozentfeld ist mehrdeutig: nachfragen.
- Jahreszahlen haben keinen Tausenderpunkt. "ca." und "voraussichtlich" entfernen und den Wert als ungefähr kennzeichnen.
- Zeitraum prüfen: Mieten und Hausgeld monatlich; Wirtschaftspläne zeigen oft Jahreswerte im Detail und die Monatsvorauszahlung nur als Summe.

## Plausibilität vor der Vorschau

- Wohnfläche weit außerhalb des Üblichen (sehr klein oder mehrere hundert m²): prüfen, ob ein Miteigentumsanteil oder eine Etagenzahl verlesen wurde.
- Preis je m² und Rendite gegen die Angaben im Exposé halten.
- Zahl der Einheiten gleich Zahl der Zeilen im Aufteilungsverzeichnis; Summe der Miteigentumsanteile ungefähr 1; Summe der Kostenanteile ungefähr die ausgewiesene Gesamtsumme.
- Immer vom Nutzer bestätigen lassen: Pflichtfelder bei Lücken, alle Steuerfelder, Zuordnung Stellplatz zu Einheit, Gewerbeeinheiten, Bundesland, Widersprüche zwischen Unterlagen, abgeleitete Werte.
