# Schach-App

Eine Schach-App mit vier Bereichen:

- **Normal** — klassische Partie gegen Stockfish (4 Schwierigkeitsstufen + 4 KI-Persönlichkeiten), mit Zugvorschlag, Zugbewertung, Bewertungsleiste und Partie-Rückblick
- **Chess960** — Fischer-Random-Schach mit wählbarer Aufstellungsnummer (1–960), gleiche Zusatzfunktionen wie im Normalmodus
- **Kids 🦊** — eigene, kindgerecht abgestufte KI (4 Stufen × 4 Persönlichkeiten), Zughilfen, Erklärungen, kindgerechter Zauber-Tipp & Zugbewertung, größere Touch-Ziele
- **Taktik 🎯** — Eröffnungen (mit Verzweigungen & Wiederholungs-Gedächtnis), Fallen, Endspiele, Taktikaufgaben

## Installation auf GitHub Pages

1. Neues Repository auf GitHub anlegen (z. B. `schach-app`)
2. **Alle Dateien aus dieser ZIP direkt in den Hauptordner (Root) hochladen** — keine Unterordner anlegen, das ist wichtig, damit alle Pfade stimmen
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

## Wichtiger Hinweis zu Stockfish

Die starke Schach-KI (Stockfish, ab Schwierigkeit "Fortgeschritten") wird **zur Laufzeit von einem CDN geladen** (jsDelivr, mit unpkg als Fallback) — sie ist nicht Teil dieser ZIP-Datei. Das bedeutet:

- Für die volle KI-Stärke wird beim Spielen eine Internetverbindung benötigt
- Ohne Internetverbindung (oder falls das CDN blockiert ist) springt automatisch die eingebaute Ersatz-KI ein — die App bleibt spielbar, nur schwächer
- Die App selbst (Regeln, Kids-Modus, Taktiktrainer, Eröffnungen) funktioniert dank Service Worker auch offline

Näheres dazu steht in `THIRD-PARTY-NOTICES.md` (falls aus einem früheren Paket noch vorhanden) — Stockfish steht unter der GPL-3.0-Lizenz.

## App aktualisieren

Die App ist so eingestellt, dass sie bei bestehender Internetverbindung **immer automatisch die neueste hochgeladene Version lädt** — du musst sie nie neu installieren. Einfach die geänderten Dateien in GitHub hochladen (z. B. eine aktualisierte `index.html`), dann die App einmal neu öffnen bzw. den Ladebildschirm einmal neu aufrufen — fertig.

Nur wenn du **offline** bist, zeigt die App den zuletzt gespeicherten Stand an (Offline-Rückfallebene über den Service Worker).

## Testen vor dem Upload

Die App lässt sich auch lokal testen: `index.html` einfach im Browser öffnen. Für den Service Worker (Offline-Funktion) und manche Sicherheitsfeatures ist allerdings ein echter Webserver (wie GitHub Pages) zuverlässiger als das direkte Öffnen der Datei — beim lokalen Öffnen kann es sein, dass der Service Worker nicht aktiviert wird, das ist normal und kein Fehler.
