# Landwehr Darts Sounds

Soundboard für das Landwehr-Darts-Turnier. Läuft im Browser auf iPhone und Android, nach dem ersten Öffnen auch ohne Internet. Keine Werbung, keine Konten, deine Sounds bleiben auf deinem Handy.

**App öffnen:** https://bastimueller213-png.github.io/landwehr-darts-sounds/

## Kurzanleitung für Freunde

**iPhone**
1. Link in **Safari** öffnen (in WhatsApp lange auf den Link drücken → „In Safari öffnen“).
2. Teilen-Knopf → **„Zum Home-Bildschirm“** → Hinzufügen.
3. App **vom Home-Bildschirm** starten und „Tippen zum Starten“ drücken.
4. Soundpaket importieren: **„Live“ 1 Sekunde gedrückt halten** → ⚙ → „Soundpaket importieren“ → die `.json`-Datei aus „Dateien“ wählen → „Ersetzen“.

Wichtig: Erst installieren (Schritt 2), dann importieren. Die Home-Bildschirm-App hat einen eigenen Speicher; was du im Safari-Tab lädst, fehlt dort.

**Android (Chrome)**
1. Link öffnen → Menü ⋮ → „Zum Startbildschirm hinzufügen“ bzw. „App installieren“.
2. App starten, „Tippen zum Starten“.
3. Soundpaket importieren wie oben.

## Bedienung

- **Pad antippen** → Sound startet sofort. Mehrere Sounds laufen übereinander.
- **Regler unter dem Pad** → Lautstärke dieses Pads.
- **STOPP** → alles aus (kurzes Ausblenden).
- **„Live“ 1 Sekunde halten** → Bearbeiten: Pads anlegen („+ Pad“), antippen zum Ändern (Name, Farbe, Sound, Verhalten), am Griff ≡ verschieben, ⚙ für Spalten, Master-Lautstärke, Seiten, Soundpaket, Testton und Diagnose. „Fertig“ → zurück zu Live.
- **Rote Leiste „Ton gesperrt“** → antippen, dann geht der Ton wieder.

## Für den Turniertag

Stummschalter aus, Flugmodus und „Nicht stören“ an, Auto-Sperre auf „Nie“, Musik über ein zweites Gerät. Nach Änderungen am Board immer ein neues Soundpaket exportieren und sichern.

## Technik

Eine `index.html` (HTML, CSS, JavaScript), `sw.js` (Offline-Cache), `manifest.webmanifest` und Icons. Kein Build-Schritt, keine externen Bibliotheken. Sounds liegen in IndexedDB auf dem Gerät, nicht in diesem Repository.

- Tests: `tests/tests.html` im Browser öffnen (über einen lokalen Server, z. B. `py -m http.server 8765`).
- Neue Version: `CACHE_VERSION` in `sw.js` und `APP_VERSION` in `index.html` hochzählen, committen, pushen. In der App erscheint dann „Update laden“.
