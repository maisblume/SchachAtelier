# Schach-App

Eine Schach-App mit vier Bereichen:

- **Normal** — klassische Partie gegen Stockfish (4 Schwierigkeitsstufen + 4 KI-Persönlichkeiten), mit Zugvorschlag, Zugbewertung, Bewertungsleiste und Partie-Rückblick
- **Chess960** — Fischer-Random-Schach mit wählbarer Aufstellungsnummer (1–960), gleiche Zusatzfunktionen wie im Normalmodus
- **Blitzschach ⚡** — schnelle Partien mit Zeitkontrolle (3/5/10 Minuten), gleiche Schwierigkeitsstufen & KI-Persönlichkeiten wie im Normalmodus
- **Taktik 🎯** — Eröffnungen (mit Verzweigungen & Wiederholungs-Gedächtnis), Fallen, Endspiele, Taktikaufgaben

## Installation auf GitHub Pages

1. Neues Repository auf GitHub anlegen (z. B. `schach-app`)
2. **Alle Dateien und Ordner aus dieser ZIP direkt in den Hauptordner (Root) hochladen** — der Ordner `stockfish/` muss als echter Unterordner mit hochgeladen werden (bei GitHub: "Add file" → "Upload files", den ganzen `stockfish`-Ordner per Drag&Drop ziehen, GitHub übernimmt die Ordnerstruktur automatisch)
3. Unter **Settings → Pages**: Branch `main`, Ordner `/ (root)` auswählen, speichern
4. Nach 1–2 Minuten ist die App live unter `https://DEIN-NUTZERNAME.github.io/schach-app/`

## Dateien in diesem Paket

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette App (HTML, CSS, JavaScript in einer Datei) |
| `manifest.json` | Macht die App auf dem Handy installierbar ("Zum Startbildschirm hinzufügen") |
| `sw.js` | Service Worker — sorgt für Offline-Verfügbarkeit der App selbst |
| `icon-192.png`, `icon-512.png` | App-Icons in Standardform |
| `icon-maskable-192.png`, `icon-maskable-512.png` | App-Icons in "maskable"-Form (für Android — passt sich runden/eckigen Icon-Formen an) |
| `icon-apple-touch.png` | Icon für "Zum Home-Bildschirm" auf iOS |
| `stockfish/stockfish.js`, `stockfish/stockfish.wasm` | Die starke Schach-Engine, direkt im Repo statt per CDN (siehe unten) |
| `stockfish/LICENSE.txt` | GPLv3-Lizenztext von Stockfish |

## Wichtiger Hinweis zu Stockfish

Die starke Schach-KI (Stockfish, ab Schwierigkeit "Fortgeschritten") liegt jetzt **direkt im Ordner `stockfish/` dieses Pakets** statt nur per CDN geladen zu werden. Das macht die App unabhängig von blockierten CDN-Domains (manche mobilen Netze blockieren jsDelivr/unpkg). Das bedeutet:

- Die App versucht zuerst `stockfish/` im eigenen Repo zu laden — klappt das (Normalfall auf GitHub Pages), läuft die starke KI zuverlässig unabhängig vom Netzwerk des Spielers
- Nur falls dieser Ordner einmal fehlen sollte, fällt die App automatisch auf die CDN-Mirrors (jsDelivr, dann unpkg) zurück — genau wie zuvor
- Ohne jede dieser drei Quellen springt die eingebaute Ersatz-KI ein — die App bleibt spielbar, nur schwächer
- Die App selbst (Regeln, alle Modi, Taktiktrainer, Eröffnungen) funktioniert dank Service Worker auch offline

Näheres dazu steht in `THIRD-PARTY-NOTICES.md` — Stockfish steht unter der GPL-3.0-Lizenz (Lizenztext liegt in `stockfish/LICENSE.txt` bei).

## App aktualisieren

Die App ist so eingestellt, dass sie bei bestehender Internetverbindung **immer automatisch die neueste hochgeladene Version lädt** — du musst sie nie neu installieren. Einfach die geänderten Dateien in GitHub hochladen (z. B. eine aktualisierte `index.html`), dann die App einmal neu öffnen bzw. den Ladebildschirm einmal neu aufrufen — fertig.

Nur wenn du **offline** bist, zeigt die App den zuletzt gespeicherten Stand an (Offline-Rückfallebene über den Service Worker).

## Testen vor dem Upload

Die App lässt sich auch lokal testen: `index.html` einfach im Browser öffnen. Für den Service Worker (Offline-Funktion) und manche Sicherheitsfeatures ist allerdings ein echter Webserver (wie GitHub Pages) zuverlässiger als das direkte Öffnen der Datei — beim lokalen Öffnen kann es sein, dass der Service Worker nicht aktiviert wird, das ist normal und kein Fehler.
