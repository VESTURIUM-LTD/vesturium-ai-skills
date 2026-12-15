# Vesturium für Claude und ChatGPT

[![M8ven Score](https://m8ven.ai/badge/mcp/vesturium-ltd/vesturium-ai-skills)](https://m8ven.ai/mcp/vesturium-ltd/vesturium-ai-skills?s=readme)

Fertige Abläufe für [Vesturium](https://vesturium.com), die Vertriebsplattform für Kapitalanlage-Immobilien. Das Plugin bringt den Vesturium-Connector mit und zeigt dem Assistenten (Claude oder ChatGPT), wie die tägliche Arbeit damit abläuft – Sie müssen nichts selbst vorformulieren.

## Was es kann

| Ablauf | So starten Sie ihn |
|---|---|
| **Objekt aufnehmen** | „Nimm dieses Objekt auf“ – mit Exposé, Preisliste, Grundrissen und Fotos. Der Assistent legt Projekt und Wohnungen an und sagt, was bis zur Freigabe fehlt. |
| **Mein Tag** | „Was steht heute an?“ – Termine mit Kurzbriefing aus der Kontaktakte, fällige Aufgaben. |
| **Gespräch nachbereiten** | „Trag das Gespräch mit Frau Muster nach“ – Chronik-Eintrag, Folgeaufgabe, Phase, Folgetermin und ein Mail-Entwurf. |
| **Leads importieren** | „Importiere diese Liste“ – Spalten zuordnen, Dubletten zeigen, anlegen. |
| **Wochenbericht** | „Wie lief die letzte Woche?“ – Kennzahlen mit Vorwochenvergleich und festen Definitionen. |

Die mitgelieferten Abläufe zeigen vor dem Schreiben eine Vorschau. Termine, Absagen, Kunden-Anlage und Umwandeln, neue Bestandsobjekte sowie Entwürfe und Veröffentlichen von Abläufen verlangen zusätzlich eine Bestätigung im Connector; andere Änderungen führt der Connector direkt aus. Kostenpflichtige Lizenzen und Projekt-Plätze bestätigen Sie nur in Vesturium. Termine mit Online-Meeting können nach Firmeneinstellung den Notetaker schicken; das zeigt die Vorschau, Meeting-Minuten werden berechnet. Zahlen je Berater sehen nur Berechtigte – ohne Quoten, Rangfolge oder Bewertung.

## Installieren

In Claude: **Anpassen → Plugins → Hinzufügen → Marketplace hinzufügen** und `VESTURIUM-LTD/vesturium-ai-skills` eintragen. Danach im Plugin den Connector „Vesturium“ verbinden und mit Ihrer Firmen-E-Mail anmelden.

In Claude Code:

```
/plugin install vesturium --marketplace VESTURIUM-LTD/vesturium-ai-skills
```

In ChatGPT: im Plugin-Verzeichnis nach „Vesturium“ suchen, hinzufügen und mit Ihrer Firmen-E-Mail anmelden.

Voraussetzung: ein Vesturium-Konto, für das Ihre Firma die KI-Assistenten freigeschaltet hat. Sie arbeiten höchstens mit den Rechten, die Sie auch in Vesturium haben.

## Daten

Das Plugin besteht nur aus Textdateien. Das Plugin selbst speichert nichts; Ihre Änderungen speichert Vesturium in Ihrem Konto. Inhalte aus dem Gespräch (zum Beispiel Kontaktdaten, Objektdaten, hochgeladene Unterlagen) gehen ausschließlich über den Vesturium-Connector (`api.vesturium.cloud`) in Ihr eigenes Vesturium-Konto; hochgeladene Dateien gehen über einen kurzlebigen Upload-Link direkt in den Vesturium-Dateispeicher. Das Plugin selbst sendet nur an den Vesturium-Connector. Vesturium führt dann aus, was Sie veranlassen – etwa Einladungs-Mails an Kontakte, Online-Meetings (Zoom/Google Meet/Teams), den Notetaker, öffentliche Exposé-Links, Freigaben und Vertriebsaufträge an Partnerfirmen, die Übergabe-Kopie an die Hausverwaltung, das Auslesen hochgeladener Dokumente durch einen externen OCR-Dienst und die Mails/WhatsApp Ihrer aktiven Abläufe.

### Aufzeichnungen

Das Plugin nimmt keine Gespräche auf. Es liest Mitschriften, die Ihre Firma in Vesturium gespeichert hat, nur wenn ein Admin den Wortlaut für KI-Assistenten freigegeben hat. Die Einwilligung der Gesprächspartner holt Ihre Firma ein und verantwortet sie. Der Vesturium-Notetaker tritt standardmäßig als „zeichnet Bild und Ton auf“ bei und weist im Meeting-Chat auf die Aufzeichnung hin.

Datenschutz: [Datenschutzrichtlinie Vesturium Cloud](https://vesturium.com/cloud-privacy)

Fragen: info@vesturium.com

---

# Vesturium for Claude and ChatGPT

Ready-made workflows for [Vesturium](https://vesturium.com), the sales platform for investment real estate. The plugin bundles the Vesturium connector and teaches the assistant (Claude or ChatGPT) how everyday work is done with it. The workflows are written in German, as is the product.

## What it does

- **Objekt aufnehmen** – onboard a property from the developer's brochure, price list, floor plans and photos; The assistant creates project and units and lists what is still missing before release.
- **Mein Tag** – today's appointments with a short briefing per contact, plus due tasks.
- **Gespräch nachbereiten** – turn call notes or a transcript into a timeline entry, follow-up task, stage change, follow-up appointment and a draft e-mail.
- **Leads importieren** – import a list or spreadsheet of leads, with column mapping and duplicate handling.
- **Wochenbericht** – weekly sales report with week-over-week comparison and fixed metric definitions.

The bundled workflows show a preview before writing. Appointments, cancellations, customer creation and lead conversion, new holdings, and drafting and publishing automations additionally require confirmation in the connector; other changes are executed by the connector directly. Paid licences and project slots are confirmed only inside Vesturium. Appointments with an online meeting can send the Notetaker depending on company settings; the preview shows this, and meeting minutes are billed. Figures per advisor are visible only to authorised users – as raw counts without rates, ranking or scoring.

## Install

In Claude: **Customize → Plugins → Add → Add marketplace**, enter `VESTURIUM-LTD/vesturium-ai-skills`, then connect the “Vesturium” connector and sign in with your company e-mail. In ChatGPT: find “Vesturium” in the plugin directory, add it and sign in. A Vesturium account with AI assistants enabled for your company is required. You work with at most the permissions you have in Vesturium.

## Data

The plugin consists of text files only. The plugin itself stores nothing; Vesturium stores your changes in your account. Conversation content (such as contact data, property data and uploaded documents) is sent solely through the Vesturium connector (`api.vesturium.cloud`) into your own Vesturium account; uploaded files go via a short-lived upload link straight into Vesturium file storage. The plugin itself only sends to the Vesturium connector. Vesturium then carries out what you initiate – for example invitation e-mails to contacts, online meetings (Zoom/Google Meet/Teams), the Notetaker, public expose links, shares and sales mandates with partner companies, the handover copy to property management, reading of uploaded documents by an external OCR service, and the e-mails/WhatsApp messages of your active automations.

### Recordings

The plugin does not record conversations. It reads transcripts your company has stored in Vesturium, and only if an admin has released the wording for AI assistants. Your company obtains and is responsible for the consent of the people involved. By default the Vesturium Notetaker joins as “records video and audio” and points out the recording in the meeting chat.

Privacy: [Vesturium Cloud privacy policy](https://vesturium.com/en/cloud-privacy)

## License

MIT
