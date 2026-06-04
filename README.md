# GPS-Ortung24 – Agent Skills

Agent Skill(s) für den **GPS-Ortung24 MCP-Connector** („Frag deine Flotte" – Claude & ChatGPT).
Der Connector ist read-only und mandantengetrennt; Kunden fragen ihre Fahrzeugflotte in
natürlicher Sprache ab (Standorte, Fahrten, Standzeiten, Kilometerstand, Ereignisse, Geofences,
Eco, Kühlketten-Temperatur und GoBD-konforme Fahrtenbücher).

- **MCP-Endpoint:** `https://mcp.gps-ortung24.de/mcp` (OAuth 2.1)
- **Dokumentation & Einrichtung:** https://gps-ortung24.de/ki-connector.html
- **Datenschutz:** https://gps-ortung24.de/datenschutz.html
- **Anbieter:** Bienek Fleischgroßhandel GmbH / GPS-Ortung24

## Enthaltene Skills

| Skill | Beschreibung |
|---|---|
| [`gps-ortung24-fleet`](gps-ortung24-fleet/SKILL.md) | Führt Claude beim Abfragen/Auswerten der Flotte über den GPS-Ortung24-Connector: richtige Tool-Wahl, Zeitzonen-Handling, GoBD-Fahrtenbuch-Ablauf, Kühlketten-Check, Datenschutz (Fahrer pseudonymisiert), Plan-Gating. |

## Nutzung

Den jeweiligen Skill-Ordner (`gps-ortung24-fleet/`) in den Skills-Pfad des Agenten legen.
Der Skill ergänzt den MCP-Connector – er ersetzt ihn nicht; die Fahrzeugdaten kommen aus den
verbundenen MCP-Tools.

## Lizenz

MIT
