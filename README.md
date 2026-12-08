# Familienzentrale für Home Assistant

Ein Familienplaner als eigenes Panel in Home Assistant, für das Wand-Tablet und das Handy.

- 📅 **Familienkalender:** Personen mit eigener Farbe und eigenem Foto, Wochen- und Monatsansicht, Serientermine
- 🎒 **Schule & Freizeit:** Stundenplan, Sport und Hobbys mit „Mitnehmen“-Hinweis, Ferien
- ✅ **Aufgaben und Routinen:** täglich, an Wochentagen, im Intervall oder einmalig, auch reihum. Kinder haken am Display selbst ab.
- ⭐ **Punkte und Belohnungen:** Belohnungs-Shop, Bestätigung durch die Eltern, Punkteverlauf
- 🍽️ **Essensplan aus Mealie:** Zutaten gehen an die Bring-Einkaufsliste, automatisch, auf Knopfdruck oder nie
- 🔧 **Wartung:** Intervalle, Vorwarnung, Verlauf
- 🗑️ **Müllabfuhr:** von Hand erfasste Rhythmen, Erinnerung am Vorabend über Telegram oder Sonos
- 🖼️ **Bilderrahmen:** Diashow aus einem Medienordner, wenn niemand das Display benutzt
- 🔒 **Eltern-PIN** für Einstellungen und Bestätigungen

Alles wird in der Oberfläche eingestellt. Es gibt kein YAML.

## Status
In Entwicklung (Version 0.5.3).

| Teil | Stand |
|---|---|
| Personen, Einstellungen, Eltern-PIN | fertig |
| Kalender (HA-Kalender lesen, Termine anlegen und löschen) | fertig |
| Routinen (mehrere Personen, Wochentage, Schritte), Aufgaben (jeder / einer für alle / reihum), Punkte, Belohnungen, Verlauf | fertig |
| Symbolauswahl, Kalender nach Personen filtern | fertig |
| Wartung, Müll (Anzeige und Erfassung) | fertig |
| Einkauf über eine To-do-Liste (z. B. Bring) | fertig |
| Schule & Freizeit: Stundenplan pro Kind, Sport- und Freizeitaktivitäten (auch alle 2 Wochen, Saison, Pause in den Ferien), Ferien | fertig |
| Serientermine (täglich, wöchentlich mit Wochentagen, monatlich, jährlich; Ende nach Datum oder Anzahl) | fertig |
| Termine bearbeiten und löschen (auch CalDAV/iCloud über die bestehende Verbindung der HA-Integration) | fertig |
| Essensplan mit Mealie: Wochenplan lesen und schreiben, Rezeptsuche mit Bildern, Zutaten mit Mengen an die Einkaufsliste, Gerichtstypen wählbar | fertig |
| Erinnerungen über Telegram und Sonos | folgt |
| Bilderrahmen | folgt |

### Entitäten
- `sensor.familienzentrale_punkte_<person>` (Attribut `verfuegbar`)
- `sensor.familienzentrale_offene_aufgaben_<person>`
- `sensor.familienzentrale_nachste_mullabfuhr` (Datum, Attribut `arten`)
- `sensor.familienzentrale_fallige_wartungen`

### Ereignisse
`familienzentrale_aufgabe_erledigt`, `familienzentrale_belohnung_eingeloest` und `familienzentrale_wartung_erledigt` lassen sich in eigenen Automationen verwenden.

## Installation (HACS)
1. In HACS das Menü **⋮ → Benutzerdefinierte Repositories** öffnen und dieses Repository als Typ *Integration* hinzufügen.
2. **Familienzentrale** herunterladen und Home Assistant neu starten.
3. Unter *Einstellungen → Geräte & Dienste → Integration hinzufügen* die **Familienzentrale** auswählen.

## Voraussetzungen (optional)
- **Mealie:** die offizielle Integration [Mealie](https://www.home-assistant.io/integrations/mealie/)
- **Bring:** die offizielle Integration [Bring!](https://www.home-assistant.io/integrations/bring/)

## Benachrichtigungen

Unter ⚙️ Einstellungen → Benachrichtigungen:
- **Empfänger:** Handy-App-Geräte (iPhone/iPad) und Benachrichtigungs-Entitäten wie Telegram. Jeder wird einzeln angeschrieben; fällt einer aus, bekommen die anderen ihre Nachricht trotzdem.
- **Lautsprecher:** Ansagen (z. B. Sonos) als Durchsage, Musik läuft danach weiter. Keine Ansagen in der Ruhezeit.
- **Wann:** Kind hat etwas erledigt oder will eine Belohnung einlösen (im iPhone mit Knöpfen „Bestätigen“/„Ablehnen“), Müll am Vorabend, Wartung fällig.
- **Testnachricht** zeigt pro Empfänger, ob Home Assistant die Nachricht angenommen hat.

## Dashboard-Karten

Die Integration lädt zwei Karten selbst. Eine Dashboard-Ressource ist nicht nötig.

```yaml
# Ganze Familienzentrale, z. B. in einer Dashboard-Seite vom Typ „Panel“
type: custom:familienzentrale-card
stil: wand                 # optional: durchsichtig, Glas-Kacheln, immer dunkel
zurueck: /mein-dashboard/start   # optional: Knopf „← Start“
ansicht: einkauf           # optional: Bereich beim Öffnen; auch über #einkauf in der Adresse

# Übersicht „Heute“ pro Person (Termine, Routinen, Aufgaben, Punkte)
type: custom:familienzentrale-heute-card
stil: wand
ziel: /mein-dashboard/familie    # Seite mit der ganzen Familienzentrale
ruhebild: true             # optional: Fotos über das ganze Dashboard, wenn niemand bedient
                           #   (läuft auf allen Seiten unter dem ersten Teil von „ziel“, z. B. /mein-dashboard/…)
aktiv_timer: timer.sperre  # optional (nur mit ruhebild): Berührung startet diesen Timer neu, höchstens alle 15 s
aktiv_pfad: /mein-dashboard/geraete   # optional: nur auf Seiten, deren Pfad so beginnt
aktiv_wenn: input_boolean.entsperrt   # optional: nur solange diese Entität „on“ ist

# Bilderrahmen: Fotos mit Uhr (z. B. als Nachtansicht)
type: custom:familienzentrale-rahmen-card
abdunkeln: 0.4             # dunkler Schleier 0 – 0.9
anpassen: contain          # contain = ganzes Foto, cover = Fläche füllen (Ruhebild der Heute-Karte: cover)
vollbild: true             # optional: über den ganzen Bildschirm
timer: timer.mein_timer    # optional: Antippen startet diesen Timer
```

Fotos: In HA einen Netzwerkspeicher mit Verwendung „Medien“ einbinden (oder Fotos unter `/media` ablegen) und in der Familienzentrale unter Einstellungen → Bilderrahmen den Ordnernamen eintragen, z. B. `Bilder`. Die Fotos werden auf höchstens 1600 Pixel verkleinert ausgeliefert. HEIC wird nicht unterstützt.

## Tests
- `python tests/test_logic.py`: Fachlogik (Fälligkeit, Routinen, Punkte, Müll, Datenübernahme)
- `python tests/test_ingredients.py`: Zerlegung von Zutaten in Name und Menge
- `python tests/test_notifier.py`: Ruhezeit und Ansage-Adresse der Benachrichtigungen
- `python tests/test_rrule.py`: Wiederholungsregeln je Kalendertyp (lokal, CalDAV)
- `tests/wand.html`: Nachbau eines Wand-Dashboards (1024 × 768) mit beiden Karten
- `python tests/test_caldav_edit.py`: Bearbeiten/Löschen in CalDAV-Serien mit echter icalendar-Bibliothek (`pip install icalendar`, sonst übersprungen)
- `python tests/dev_server.py`: echtes Backend mit einer kleinen Home-Assistant-Attrappe, Panel unter `http://127.0.0.1:8770/tests/e2e.html`
  - Kompletter Klicktest in der Browser-Konsole: `await (await import('/tests/e2e_run.js')).run()`
