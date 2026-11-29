# Unterlagen und was sie füllen

Quelle: Werkzeug-Schemas des Connectors (`create_project`, `create_properties`, `update_properties`, `finalize_media_upload`) und `get_readiness`. Die Checkliste ist je Mandant eingestellt: welche Punkte es gibt, zeigt immer `get_readiness` (`item_type`, `item_reference`). Felder, Bilder und Dokumente hakt Vesturium nach Upload und Speichern selbst ab; setze Punkte nicht von Hand.

## Unterlage zu Feldern

| Unterlage | Füllt diese Felder |
|---|---|
| Exposé, Projektbeschreibung | `create_project`: `name`, `street`, `house_number`, `zip_code`, `city`, `state`; optional Baujahr, Etagen, Einheitenzahl (Feldnamen und erlaubte Werte aus `get_field_metadata`) |
| Preisliste, Wohnungsliste | `create_properties`: `unit_number`, `property_type`, `size_sqm`, `rooms`, `gesamtinvestition`, `monthly_rent`; danach per `update_properties` `apartment_price` |
| Grundriss | Bild mit Bildtyp `floor_plan` oder Dokument mit Dokumenttyp `floor_plan` |
| Fotos | Bild mit passendem Bildtyp (siehe unten) |
| Stellplatzliste | `create_parking_space`: `identifier`, `parking_type` |

Fehlt eine Pflichtangabe in den Unterlagen, frage nach.

## Unterlage zu Kategorie beim Hochladen (`category` in `finalize_media_upload`)

- Bilder (`kind` = `images`): `exterior`, `interior`, `floor_plan`, `bathroom`, `kitchen`, `bedroom`, `living_room`, `dining_area`, `entrance`, `hallway`, `balcony`, `garden`, `view`, `parking`, `basement`, `storage_room`, `roof`.
- Dokumente (`kind` = `documents`), Auswahl: `expose`, `floor_plan`, `declaration_of_division`, `land_registry_extract`, `energy_certificate`, `living_space_calculation`, `building_description`, `building_plans`, `purchase_contract_draft`, `purchase_contract`, `purchase_contract_template`, `rental_agreements`, `other_documents_property`. Die vollständige Liste liefert der Connector bei ungültigem Wert.
- Wähle die Kategorie nach dem Inhalt der Datei. Ist sie unklar, frage nach, statt zu raten. Ein neues Kaufvertragsmuster stuft das bisherige zu "Sonstige" herab: sage das vor dem Hochladen.

## Unterlage zu Checklistenpunkten

`get_readiness` liefert je Punkt `item_type`:

| `item_type` | Gemeint | Belegt durch |
|---|---|---|
| `project_document`, `property_document` | Dokument am Projekt bzw. an der Einheit | hochgeladenes Dokument; `item_reference` nennt die Art (bei Treffer mit einem Dokumenttyp oben: diese Kategorie verwenden) |
| `project_image`, `property_image` | Bild am Projekt bzw. an der Einheit | hochgeladenes Bild; `item_reference` entspricht dem Bildtyp |
| `project_field`, `property_field` | Feld am Projekt bzw. an der Einheit | Angabe aus den Unterlagen, die du angelegt oder per Update gesetzt hast |
| `contact_document` | Unterlage am Bauträger-Geschäftspartner | nicht über diesen Ablauf, dem Nutzer nennen |

Punkte mit Status `requested`, `pending_approval` oder `rejected` bearbeitest du nicht von dir aus: nenne sie dem Nutzer. `blocks_publication` zeigt, welche Punkte das Online-Stellen sperren.
