---
name: gps-ortung24-fleet
description: >-
  Query and reason about a vehicle fleet through the GPS-Ortung24 MCP connector —
  live vehicle locations, trips, stop times, mileage (odometer), events & alarms,
  geofences, eco-driving, cold-chain temperature, and GoBD-compliant driver logbooks
  (Fahrtenbuch). Use whenever the user asks about their fleet, a vehicle's location,
  trips, mileage, a Fahrtenbuch/logbook, cold chain, or any telematics data from
  GPS-Ortung24 (gps-ortung24.de). Read-only; the user sees only their own fleet.
---

# GPS-Ortung24 – Flotten-Skill

Begleitet den read-only **MCP-Connector von GPS-Ortung24**, mit dem Kunden ihre
Fahrzeugflotte in natürlicher Sprache abfragen. Strikt lesend, mandantengetrennt
(nur die eigene Flotte), Fahrer pseudonymisiert.

## Wann diesen Skill nutzen
Sobald es um Flottendaten geht: „Wo steht …?", „Welche Fahrzeuge sind unterwegs?",
„Fahrten/Strecke/Standzeiten von …", „Kilometerstand", „Fahrtenbuch / GoBD",
„Temperatur / Kühlkette", „Ereignisse / Alarme", „Geofences", „Eco / Fahrstil",
„Fahrerwechsel". Wenn die GPS-Ortung24-Tools verbunden sind, diese verwenden statt zu raten.

## Verfügbare Tools (alle read-only)
- **Standort & Status:** `meine_fahrzeuge`, `flotten_status`, `letzte_position`, `geraet_gesundheit`, `geofences`
- **Fahrten & Strecke:** `fahrten`, `route` (GPS-Spur), `standzeiten`, `tages_kennzahlen`, `km_stand`
- **Compliance & Auswertung:** `fahrtenbuch_export` (GoBD-PDF/Excel), `offene_fahrtzwecke`, `ereignisse`, `fahrstil_eco` (Pro), `fahrerwechsel` (Pro, pseudonymisiert), `temperatur` (Premium)

## Wichtige Regeln
1. **Zeitzone immer mitgeben:** Parameter `zeitzone` als IANA-Zone (Standard `Europe/Berlin`). Datumsangaben werden darin interpretiert; zurückgegebene Zeiten sind bereits lokal – **nicht erneut umrechnen**. „heute/gestern/letzte Woche" in konkrete ISO-Daten umsetzen.
2. **Fahrzeug ansprechen** per Name, Kennzeichen oder (Teil-)IMEI. Bei mehrdeutigen Treffern fragt das Tool nach – dann Rückfrage an den Nutzer, nicht raten.
3. **Read-only:** Es gibt keine schreibenden Aktionen. Anfragen nach Ändern/Anlegen/Löschen freundlich verneinen und auf das Portal verweisen.
4. **Datenschutz:** Fahrer sind pseudonymisiert – **nicht versuchen, Personen zu deanonymisieren** oder „wo war Person X" zu beantworten. SIM-/Abrechnungs-/Einkaufsdaten sind bewusst nicht verfügbar.
5. **Plan-Abhängigkeit:** `fahrstil_eco` braucht Pro, `temperatur`/`fahrerwechsel` Premium und entsprechend ausgestattete Fahrzeuge. Liefert ein Tool „keine Daten / Plan erforderlich", das so erklären statt Daten zu erfinden.
6. **Kilometerstand-Quelle nennen:** `km_stand` liefert `quelle` (Fahrzeug-CAN > Tacho-CAN > GPS-Schätzung) und `verlaesslich`. Bei `gps_schaetzung`/`verlaesslich:false` als Schätzung kennzeichnen, nicht als geeichten Tachostand.
7. **Online-Status ist zeitbasiert** (aus letztem Kontakt), nicht aus einem Geräte-Flag. „Tracking-online" ≠ „FOTA-online".

## Typische Abläufe
- **Morgendlicher Flottencheck:** `flotten_status` → fahrende vs. stehende Fahrzeuge mit Adresse; Auffälligkeiten (lange offline, Alarme) hervorheben.
- **Monatliches GoBD-Fahrtenbuch:** erst `offene_fahrtzwecke` (7-Tage-Frist!) melden, dann `fahrtenbuch_export` (PDF) und den **Download-Link** (15 Min. gültig) weitergeben.
- **Kühlkette prüfen:** `temperatur` über den Zeitraum; Min/Max + Ausreißer nennen; vor „Kühlkette ok" prüfen, ob der Fühler Laderaum- oder Umgebungstemperatur misst.
- **Ereignis untersuchen:** `ereignisse` (optional `typ`-Filter) → bei Bedarf `route`/`letzte_position` für Ort/Kontext.
- **Strecken-/Pendelanalyse:** `fahrten` (mit `von`/`bis`, Paging über `limit`/`offset`) → Strecke/Dauer aggregieren.

## Ausgabe-Stil
- Übersichten als **Tabelle** (Fahrzeug · Zustand · Adresse · letzter Kontakt).
- **Klartext-Adressen** verwenden; fehlt eine, Koordinaten zeigen und das benennen.
- **Datenfrische** angeben (z. B. „letzter Kontakt vor 12 Min"). Keine Werte erfinden, wenn ein Tool leer/Fehler liefert – das ehrlich sagen.

## Einrichtung / Hilfe
Connector-URL `https://mcp.gps-ortung24.de/mcp` (OAuth 2.1, Login mit dem GPS-Ortung24-Portal-Konto).
Der Konto-Inhaber muss den Connector einmalig im Portal unter „Einstellungen → KI-Connector" freischalten.
Anleitung & Troubleshooting: https://gps-ortung24.de/ki-connector.html
