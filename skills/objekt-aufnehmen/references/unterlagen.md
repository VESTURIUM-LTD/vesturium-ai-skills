# Unterlagen: Vorrang, Kategorien, Checkliste

Was eine Teilungserklärung oder ein Wirtschaftsplan ist, weißt du. Hier steht nur, was Vesturium daraus macht.

## Welche Quelle gilt bei Widerspruch

- Welche Einheiten es gibt, ihre Fläche und ihr Miteigentumsanteil: Teilungserklärung, Aufteilungsplan und Wohnflächenberechnung vor Vertriebsmaterial.
- Preise und Mieten: aktuelle Preisliste oder Tabelle vor dem Exposé.
- Energiedaten: Energieausweis vor der Angabe im Exposé.
- Laufende Kosten je Einheit: Wirtschaftsplan vor Hausgeldabrechnung.
- Zeige in der Vorschau trotzdem beide Werte mit Quelle. Der Nutzer entscheidet.
- Ein Sondernutzungsrecht an einem Stellplatz in der Teilungserklärung ordnet ihn noch keiner Einheit zu. Fest zuordnen nur, wenn Preisliste oder Kaufvertrag die Kombination nennen.

## Kategorie beim Upload (Dokumente)

Die Kategorie entscheidet, welchen Checklistenpunkt das Dokument erfüllt. Eine von dir gesetzte Kategorie gilt als bestätigt – wähle sorgfältig, frage bei Zweifel. Korrigieren geht mit `update_document`; dessen Feld `document_type` nennt die vollständige Liste gültiger Werte.

| Unterlage | `category` |
|---|---|
| Exposé / Datenblatt | `expose` / `factsheet` |
| Teilungserklärung | `declaration_of_division` |
| Aufteilungsplan (Plansatz des ganzen Gebäudes, auch reine Aufteilungstabelle) | `division_plans` |
| Abgeschlossenheitsbescheinigung | `certificate_of_self_containment` |
| Grundriss einer Wohnung oder Etage | `floor_plan` |
| Bauantrags- und Werkpläne | `building_plans` |
| Wohnflächenberechnung | `living_space_calculation` |
| Energieausweis / Bestätigung des Energieberaters | `energy_certificate` / `energy_consultant_confirmation` |
| Baubeschreibung (was gebaut oder saniert wird) | `building_description` |
| Aufstellung bereits erfolgter Maßnahmen | `modernization_renovation_overview` |
| Hausgeld- und Nebenkostenabrechnung | `statements` |
| WEG-Wirtschaftsplan | `business_plans` |
| Protokoll einer Versammlung / Beschluss-Sammlung | `hoa_minutes` / `resolution_collection` |
| Mietvertrag | `rental_agreements` |
| Grundbuchauszug / Flurkarte, Lageplan | `land_registry_extract` / `cadastral_map_site_plan` |
| Dienstbarkeiten / Baulasten | `easements` / `building_encumbrances` |
| Bodenrichtwert | `land_value` |
| Denkmal / Altlasten / Milieuschutz | `heritage_protection_certificate` / `contaminated_sites_information` / `preservation_area_information` |
| Gutachten zur Restnutzungsdauer | `remaining_useful_life_appraisal` |
| Gebäudeversicherung | `insurance_certificate` |
| Verwaltervertrag WEG / Sondereigentum | `management_contract_hoa` / `management_contract_sev` |
| Kaufvertrag unterschrieben / Entwurf / Muster | `purchase_contract` / `purchase_contract_draft` / `purchase_contract_template` |
| Muster-Werkvertrag | `works_contract_template` |
| Passt nichts | nachfragen, dann `other_documents_property` oder intern `other_documents_internal` |

- `is_internal` markiert Unterlagen, die nicht in öffentlichen Exposés erscheinen.
- Grundbuchauszug und Flurkarte gelten in Vesturium drei Monate ab Ausdruck, der Energieausweis bis zu seinem Ablaufdatum. Sprich ältere Unterlagen an.
- Namen von Bauträger, WEG-Verwalter oder Generalunternehmer kann der Connector nicht zuordnen. Nenne sie dem Nutzer.

## Kategorie beim Upload (Bilder)

`exterior` (Außenansicht), `interior` (Innenansicht), `floor_plan` (Grundriss) sowie Küche, Bad und weitere Bildtypen laut Werkzeug. Ein Grundriss, der im Exposé erscheinen soll, muss als **Bild** hochgeladen werden, nicht nur als Dokument.

## Checklistenpunkte

Die Checkliste ist je Unternehmen eingestellt: welche Punkte es gibt, zeigt `get_readiness` (`item_type`, `item_reference`). Vesturium hakt nach Upload und Speichern selbst ab; setze Punkte nicht von Hand.

| `item_type` | Erfüllt durch |
|---|---|
| `project_document`, `property_document` | Dokument mit passender Kategorie (`item_reference` nennt die Art) |
| `project_image`, `property_image` | Bild; `item_reference` entspricht dem Bildtyp |
| `project_field`, `property_field` | gefülltes Feld; wird es geleert, ist der Punkt wieder offen |
| `contact_document` | Unterlage am Bauträger-Geschäftspartner – nicht über diesen Ablauf, dem Nutzer nennen |

Punkte mit Status `requested`, `pending_approval` oder `rejected` bearbeitest du nicht von dir aus. `blocks_publication` zeigt, welche Punkte das Veröffentlichen sperren.
