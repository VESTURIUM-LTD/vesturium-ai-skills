# Unterlagen: erkennen, auslesen, zuordnen

Die Checkliste ist je Unternehmen eingestellt: welche Punkte es gibt, zeigt immer `get_readiness` (`item_type`, `item_reference`). Felder, Bilder und Dokumente hakt Vesturium nach Upload und Speichern selbst ab; setze Punkte nicht von Hand.

## 1. Unterlage erkennen → Kategorie beim Upload

Der Dateiname ist ein starker Hinweis ("TE", "WP 2024", "Aufteilungsplan"); widerspricht der Inhalt klar, gilt der Inhalt. Seiten mit sehr wenig Text sind meist Zeichnungen oder Scans.

| Erkennen an | `category` (Dokument) |
|---|---|
| Mehrseitige Verkaufsbroschüre mit Fotos, Lage, Ausstattung, Preisen | `expose` |
| Kurze Eckdaten-Übersicht, im Kern eine Tabelle | `factsheet` |
| Notarielle Urkunde mit Gemeinschaftsordnung, Sondereigentum, Miteigentumsanteilen | `declaration_of_division` |
| Plansatz des ganzen Gebäudes mit nummerierten Einheiten, oft Bauamtsstempel; auch reine Aufteilungstabelle | `division_plans` |
| Bescheinigung des Bauamts "in sich abgeschlossen" | `certificate_of_self_containment` |
| Vertriebsgrundriss **einer** Wohnung oder Etage mit Raumnamen und m² | `floor_plan` |
| Bauantrags- oder Werkpläne, Ansichten, Schnitte | `building_plans` |
| Raumliste mit m² je Einheit summiert | `living_space_calculation` |
| Bedarfs- oder Verbrauchsausweis | `energy_certificate` |
| Beschreibung, was gebaut oder saniert **wird** | `building_description` |
| Liste **bereits erfolgter** Maßnahmen mit Jahr und Kosten | `modernization_renovation_overview` |
| Hausgeld-, Jahres- oder Nebenkostenabrechnung (Vergangenheit) | `statements` |
| WEG-Wirtschaftsplan (Plan für das kommende Jahr) | `business_plans` |
| Protokoll einer Eigentümerversammlung | `hoa_minutes` |
| Beschluss-Sammlung über mehrere Versammlungen | `resolution_collection` |
| Grundbuchauszug | `land_registry_extract` |
| Flurkarte, Lageplan | `cadastral_map_site_plan` |
| Dienstbarkeiten (Abt. II) | `easements` |
| Denkmalauskunft oder -bescheinigung | `heritage_protection_certificate` |
| Altlastenauskunft | `contaminated_sites_information` |
| Milieuschutzauskunft | `preservation_area_information` |
| Verwaltervertrag WEG / Sondereigentum | `management_contract_hoa` / `management_contract_sev` |
| Kaufvertrag: unterschrieben / Entwurf für einen konkreten Verkauf / allgemeines Muster | `purchase_contract` / `purchase_contract_draft` / `purchase_contract_template` |
| Passt nichts | nachfragen, erst dann `other_documents_property` |

Gültige Werte liefert das Werkzeug; nutze nur Kategorien, die es annimmt. Interne Unterlagen markierst du mit `is_internal` – sie erscheinen nicht in öffentlichen Exposés. Die Kategorie lässt sich nachträglich mit `update_document` korrigieren.

Bilder: `exterior` (Außenansicht), `interior` (Innenansicht), `floor_plan` (Grundriss) sowie Küche, Bad und weitere Bildtypen laut Werkzeug. Ein Grundriss, der im Exposé erscheinen soll, muss als **Bild** hochgeladen werden, nicht nur als Dokument.

## 2. Welche Unterlage liefert was

| Unterlage | Projekt | Einheit |
|---|---|---|
| Teilungserklärung, Aufteilungsplan | Adresse des Grundstücks, Zahl der Einheiten | **vollständiges Verzeichnis**: Nummer, Lage, Art, Fläche, Miteigentumsanteil, Kellerabteil |
| Wohnflächenberechnung | – | Wohnfläche (anrechenbare Summe), Etage, Zimmer |
| Preisliste, Excel/CSV | – | Nummern, Preise, Mieten, Flächen – meist die gepflegteste Quelle für Zahlen |
| Exposé, Datenblatt | Adresse, Baujahr, Sanierungsjahr, Etagen, Aufzug, Energie, Heizung | Nummer, Etage, Fläche, Zimmer, Balkon, Keller, Kaufpreis, Kaltmiete, Hausgeld |
| Grundriss | – | Zimmer, Bäder, Balkon, Keller; Fläche nur, wenn vermerkt. Möbelbeschriftungen ignorieren |
| Energieausweis | Ausweisart, Endenergie, Primärenergie, Klasse, Heizung, Baujahr Wärmeerzeuger, Ausstellungsdatum | – |
| Baubeschreibung | Baujahr, Fertigstellung, Etagen, Einheiten, Projekttyp, Gebäudetyp, Aufzug, Keller, Heizung, Maßnahmen | – |
| Wirtschaftsplan, Hausgeldabrechnung | Rücklagenbestand der Gemeinschaft | Hausgeld nicht umlagefähig, umlagefähige Kosten, Rücklage (je Monat, Anteil der Einheit) |
| Mietvertrag | – | Kaltmiete, Nebenkostenvorauszahlung, Vermietungsart; Stellplatzmiete gehört an den Stellplatz |
| Protokolle, Beschlüsse | jüngste ausgeführte Modernisierung, Maßnahmenliste, Sonderumlagen | – |

Name von Bauträger, WEG-Verwalter oder Generalunternehmer: Der Connector kann Geschäftspartner nicht suchen. Nenne die Namen dem Nutzer, er ordnet sie in der Oberfläche zu.

## 3. Welche Quelle gilt bei Widerspruch

- Welche Einheiten es gibt, ihre Fläche und ihr Miteigentumsanteil: Teilungserklärung, Aufteilungsplan und Wohnflächenberechnung vor Vertriebsmaterial.
- Preise und Mieten: aktuelle Preisliste oder Tabelle vor dem Exposé (Exposés sind oft älter oder zeigen Beispielrechnungen).
- Energiedaten: Energieausweis vor der Angabe im Exposé.
- Laufende Kosten je Einheit: Wirtschaftsplan (aktueller Plan) vor Hausgeldabrechnung (Vergangenheit).
- Zeige in der Vorschau trotzdem beide Werte mit Quelle. Der Nutzer entscheidet.

## 4. Typische Fallen beim Lesen

- **Adresse des Objekts** ist die des aufgeteilten Grundstücks – nicht die des Notars, des Bauträgers oder aus dem Impressum. Ein Firmenname mit Rechtsform hinter der Straße ist der Eigentümer, nicht der Ort. Hausnummern-Bereiche ("38-40") wörtlich übernehmen. Adresse nie aus Vorwissen ergänzen.
- **Mehrere Häuser**: Verzeichnisse sind oft je Haus getrennt. Einheiten über alle Seiten zusammenführen, Nummern eindeutig halten, weitere Hausnummern dem Nutzer nennen.
- **Einheitennummer** ist nicht die Etage, ein Raum, eine Blatt- oder Plannummer oder die Hausnummer. Buchstaben und Lagewörter gehören zur Kennung ("48 B" ≠ "48 C", "2 links" ≠ "2 rechts"). Lange Buchungsnummern der Hausverwaltung sind nicht die Kennung. Fehlt die Nummer, erfragen.
- **Gleiche Fläche ist keine Dublette** – zwei Wohnungen dürfen gleich groß sein. Dubletten erkennst du an der Nummer.
- **Änderungsurkunde** zur Teilungserklärung nennt nur einzelne Einheiten: nicht als Gesamtzahl lesen.
- **Wohnflächenberechnung**: nur die Summe je Einheit nehmen, Gebäudesummen ignorieren; Zahl der Einheiten gegenzählen. Fehlt die Summenzeile, Raumwerte nicht selbst addieren, sondern melden.
- **Rechenbeispiel im Exposé**: nur den Kaufpreis nehmen, nicht Nebenkosten, Eigenkapital, Finanzierung oder Summenzeilen. Zeigt das Exposé mehrere Szenarien, ist der Kaufpreis trotzdem nur einer.
- **Legenden- und Summenzeilen** am Ende einer Tabelle sind keine Einheiten.
- **Alte Auszüge**: Grundbuchauszug und Flurkarte gelten in Vesturium drei Monate ab Ausdruck, der Energieausweis bis zu seinem Ablaufdatum. Sprich ältere Unterlagen an.

## 5. Checklistenpunkte verstehen

| `item_type` | Gemeint | Erfüllt durch |
|---|---|---|
| `project_document`, `property_document` | Dokument am Projekt bzw. an der Einheit | hochgeladenes Dokument mit passender, bestätigter Kategorie (`item_reference` nennt die Art) |
| `project_image`, `property_image` | Bild am Projekt bzw. an der Einheit | hochgeladenes Bild; `item_reference` entspricht dem Bildtyp |
| `project_field`, `property_field` | Feld am Projekt bzw. an der Einheit | gefülltes Feld; wird das Feld wieder geleert, ist der Punkt wieder offen |
| `contact_document` | Unterlage am Bauträger-Geschäftspartner | nicht über diesen Ablauf – dem Nutzer nennen |

Punkte mit Status `requested`, `pending_approval` oder `rejected` bearbeitest du nicht von dir aus: nenne sie dem Nutzer. `blocks_publication` zeigt, welche Punkte das Veröffentlichen sperren.
