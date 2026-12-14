# Was ein Objekt in Vesturium vollständig macht

Nutze diese Liste nach der Anlage, um dem Nutzer zu sagen, was für ein gutes Exposé noch fehlt. Verwende die Begriffe der Oberfläche (fett).

## Reihenfolge

1. Projekt mit **Projekttyp** – er bestimmt sichtbare Felder, Checkliste und automatische Exposé-Vorlage.
2. Einheiten.
3. Stellplätze (nach den Einheiten, damit sie fest zugeordnet werden können).
4. Bilder und Dokumente am Projekt und an den Einheiten.
5. Checkliste prüfen, erst dann Sichtbarkeit.

Einheiten, die angelegt werden, solange sperrende Checklistenpunkte offen sind, entstehen als Entwurf (**Pre-Sale**) ohne Status **Frei**. Bei einem neuen Projekt ist das der Normalfall. Sind die Punkte erledigt, müssen Sichtbarkeit **und** Status der Einheiten umgestellt werden – auf Wunsch des Nutzers (Schritt 10).

## Mindestens nötig

- Projekt: vollständige Adresse mit **Bundesland** (daraus rechnet das Exposé die Grunderwerbsteuer). Ohne Koordinaten gibt es keine Karte in der Mikrolage; `refresh_micro_location` holt die Mikrolage neu.
- Einheit: Einheitsnummer, Größe, Zimmer, **Kaufpreis inkl. Möbel**, **Monatliche Miete**.
- Bilder: eine **Außenansicht** und ein **Grundriss**.

## Was das Exposé überzeugend macht

- Projekt: Energieinformationen (ab 2027 gehört das Ausstellungsdatum des Energieausweises ins Exposé), Gebäudedetails (Etagen, Einheiten, Aufzug, Baujahr), **Besonderheiten**. Bei Sanierung: **Sanierung Gemeinschaftseigentum** (je Zeile Bauteil, Maßnahme, Nutzen, Status) und Energiewerte nach Sanierung. Bei Bestand: Renovierungen der Gemeinschaft.
- Einheit: Etage, Keller, Balkon, Abschreibungsart, geplante Modernisierungen, **Besonderheiten**, Hausgeld und Rücklage mit echten Werten, Miteigentumsanteil, Vermietungsstatus.
- Texte für Interessenten gehören in **Besonderheiten** (`special_features`). Die **Beschreibung** sieht nur das Team.
- Graue Werte in leeren Feldern der Oberfläche sind nur Beispiele. Ohne Eintrag rechnet das Exposé mit Betriebskosten 0 € und Rücklage 50 €, ohne Grundstückswert mit 20 % Grund und Boden.

## Bilder

- Die Kategorie ist Pflicht und steuert das Exposé.
- **Außenansicht**: Das erste Außenbild wird das Titelbild. Reihenfolge mit `reorder_images` (Position 0 ist das erste Bild).
- **Grundriss**: füllt den Abschnitt Grundriss; fehlt er, steht dort "Grundriss in Vorbereitung". Grundrisse je Wohnung an die Einheit hängen.
- **Innenansicht**: ohne mindestens eine fehlt der Punkt "Bilder" in der Exposé-Navigation. Dazu Küche und Bad.
- Reihenfolge im Exposé: Bilder des Projekts, dann die Musterbilder-Sammlung, dann die Bilder der Einheit.
- Formate JPG, PNG, WebP, HEIC, je bis 50 MB. Ein YouTube-Link am Projekt füllt den Abschnitt Video.

## Dokumente

- Ein Dokument hakt einen Checklistenpunkt nur ab, wenn seine Kategorie feststeht. Eine von dir beim Upload gesetzte Kategorie gilt als gesetzt – wähle sie deshalb sorgfältig und frage bei Zweifel.
- **Zentrale Unterlagen** (zum Beispiel Widerrufsbelehrung, Firmenbroschüre, AGB) werden einmal für das ganze Unternehmen hinterlegt und erscheinen automatisch bei jeder Einheit. Lade sie nicht je Objekt hoch; sage dem Nutzer, dass sie unter Einstellungen › Vorlagen › **Zentrale Unterlagen** gehören.
- Unterlagen des Bauträgers zur Geldwäscheprüfung hängen am Geschäftspartner, nicht am Objekt.

## Sichtbarkeit und Status

- Sichtbarkeit gilt getrennt für Projekt und Einheit: **Online** (`1`, wird vermarktet), **Pre-Sale** (`0`, Vorvermarktung, nicht in Website-Widgets), **Offline** (`-1`, nur für Kollegen mit Bearbeitungsrecht). Ein Offline-Projekt versteckt alle seine Einheiten. Neue Projekte starten offline.
- Wird eine freie Einheit sichtbar, bekommt der Vertrieb binnen einer Stunde die Nachricht "Neue Objekte verfügbar". Sage das vor dem Freischalten.
- Ein aktives Projekt (nicht offline) belegt einen Projekt-Platz. Ohne freien Platz bestätigt der Nutzer den Mehrpreis selbst in Vesturium; im Chat wird nichts Kostenpflichtiges ausgelöst.
- Punkte mit Schloss in der Checkliste sperren Pre-Sale und Online für das Projekt sowie Online und Frei für die Einheit. "Nicht benötigt" gilt als erfüllt, aber diese Entscheidung trifft nur der Nutzer.
- Den Status des Projekts (Verfügbar, Reserviert, Verkauft) ergibt sich aus den Einheiten. Reservierungsstatus einer Einheit setzt niemand von Hand.
- Offline schalten geht nicht bei laufender Reservierung. Projekte oder Einheiten mit Reservierung lassen sich nicht löschen.

## Was nur der Nutzer in der Oberfläche erledigt

- **Bauträger**, **WEG-Verwalter**, **Generalunternehmer** aus den Geschäftspartnern zuordnen.
- **Musterbilder-Sammlung** und **Exposé-Vorlage** wählen (leer heißt automatisch passend zum Projekttyp).
- Standort-Texte unter **Exposé-Vorlagen › Städte** pflegen.
- Einreichungen des Bauträgers unter Verwaltung › **Freigaben** genehmigen oder ablehnen.
- Fehlende Unterlagen beim Bauträger anfordern (an der Einheit unter Dokumente).
- Projektvideo als Datei hochladen.
- Das Ergebnis prüfen: Einheit öffnen › **Exposé anzeigen**. Ein Freigabelink zeigt immer die aktuellen Daten; nach Korrekturen ist kein neuer Link nötig.
- Große Pakete kann der Nutzer auch selbst über **Mit KI anlegen** oder **Tabelle importieren** einlesen lassen. Weise bei sehr vielen Einheiten oder Dateien darauf hin.
