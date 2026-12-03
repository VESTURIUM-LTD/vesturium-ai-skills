# Vesturium für Claude

[![M8ven Score](https://m8ven.ai/badge/mcp/vesturium-ltd/vesturium-ai-skills)](https://m8ven.ai/mcp/vesturium-ltd/vesturium-ai-skills?s=readme)

Fertige Abläufe für [Vesturium](https://vesturium.com), die Vertriebsplattform für Kapitalanlage-Immobilien. Das Plugin bringt den Vesturium-Connector mit und zeigt Claude, wie die tägliche Arbeit damit abläuft – Sie müssen nichts selbst vorformulieren.

## Was es kann

| Ablauf | So starten Sie ihn |
|---|---|
| **Objekt aufnehmen** | „Nimm dieses Objekt auf“ – mit Exposé, Preisliste, Grundrissen und Fotos. Claude legt Projekt und Wohnungen an und sagt, was bis zur Freigabe fehlt. |
| **Mein Tag** | „Was steht heute an?“ – Termine mit Kurzbriefing aus der Kontaktakte, fällige Aufgaben. |
| **Gespräch nachbereiten** | „Trag das Gespräch mit Frau Muster nach“ – Chronik-Eintrag, Folgeaufgabe, Phase, Folgetermin und ein Mail-Entwurf. |
| **Leads importieren** | „Importiere diese Liste“ – Spalten zuordnen, Dubletten zeigen, anlegen. |
| **Wochenbericht** | „Wie lief die letzte Woche?“ – Kennzahlen mit Vorwochenvergleich und festen Definitionen. |

Claude zeigt vor jedem Schreiben eine Vorschau und ändert erst nach Ihrem Ja. Termine, Einladungen und kostenpflichtige Schritte bestätigen Sie einzeln.

## Installieren

In Claude: **Anpassen → Plugins → Hinzufügen → Marketplace hinzufügen** und `VESTURIUM-LTD/vesturium-ai-skills` eintragen. Danach im Plugin den Connector „Vesturium“ verbinden und mit Ihrer Firmen-E-Mail anmelden.

In Claude Code:

```
/plugin install vesturium --marketplace VESTURIUM-LTD/vesturium-ai-skills
```

Voraussetzung: ein Vesturium-Konto, für das Ihre Firma die Claude-Anbindung freigeschaltet hat. Sie arbeiten mit genau den Rechten, die Sie auch in Vesturium haben.

## Daten

Das Plugin besteht nur aus Textdateien und speichert nichts. Inhalte aus dem Gespräch (zum Beispiel Kontaktdaten, Objektdaten, hochgeladene Unterlagen) gehen ausschließlich über den Vesturium-Connector (`api.vesturium.cloud`) in Ihr eigenes Vesturium-Konto; hochgeladene Dateien gehen über einen kurzlebigen Upload-Link direkt in den Vesturium-Dateispeicher. An andere Dienste sendet das Plugin nichts.

Datenschutz: [Datenschutzrichtlinie Vesturium Cloud](https://vesturium.com/cloud-privacy)

Fragen: info@vesturium.com

---

# Vesturium for Claude

Ready-made workflows for [Vesturium](https://vesturium.com), the sales platform for investment real estate. The plugin bundles the Vesturium connector and teaches Claude how everyday work is done with it. The workflows are written in German, as is the product.

## What it does

- **Objekt aufnehmen** – onboard a property from the developer's brochure, price list, floor plans and photos; Claude creates project and units and lists what is still missing before release.
- **Mein Tag** – today's appointments with a short briefing per contact, plus due tasks.
- **Gespräch nachbereiten** – turn call notes or a transcript into a timeline entry, follow-up task, stage change, follow-up appointment and a draft e-mail.
- **Leads importieren** – import a list or spreadsheet of leads, with column mapping and duplicate handling.
- **Wochenbericht** – weekly sales report with week-over-week comparison and fixed metric definitions.

Claude always shows a preview before writing and proceeds only after you confirm.

## Install

In Claude: **Customize → Plugins → Add → Add marketplace**, enter `VESTURIUM-LTD/vesturium-ai-skills`, then connect the “Vesturium” connector and sign in with your company e-mail. A Vesturium account with the Claude integration enabled is required.

## Data

The plugin consists of text files only and stores nothing. Conversation content (such as contact data, property data and uploaded documents) is sent solely through the Vesturium connector (`api.vesturium.cloud`) into your own Vesturium account; uploaded files go via a short-lived upload link straight into Vesturium file storage. Nothing is sent to any other service.

Privacy: [Vesturium Cloud privacy policy](https://vesturium.com/en/cloud-privacy)

## License

MIT
