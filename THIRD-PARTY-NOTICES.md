# Verwendete Drittanbieter-Software

## Stockfish

Diese App lädt die Schach-Engine **Stockfish** (Version 11) zur Laufzeit von einem
CDN (jsDelivr), um den Computergegner ab der Stufe "Fortgeschritten" zu betreiben.
Der Quellcode wird nicht in diesem Repository mitgeliefert, sondern extern geladen.

- Projekt: https://stockfishchess.org
- Quellcode: https://github.com/official-stockfish/Stockfish
- Lizenz: **GNU General Public License v3.0 (or later)**
- Vollständiger Lizenztext: https://www.gnu.org/licenses/gpl-3.0.html

Stockfish ist freie Software; es kann unter den Bedingungen der GNU General Public
License, wie von der Free Software Foundation veröffentlicht, weitergegeben und/oder
modifiziert werden. Es wird OHNE JEDE GEWÄHRLEISTUNG bereitgestellt.

Der Kern der Schach-App (Regel-Engine, KI der eingebauten Ersatz-Engine,
Eröffnungstrainer, UI) ist eigener Code und nicht Teil dieses Hinweises.

---

## Hinweis zur Nutzung

Da Stockfish per CDN nachgeladen wird (nicht im Repository enthalten), ist für die
eigene Nutzung dieser App keine zusätzliche Lizenzdatei im Repo zwingend erforderlich.
Diese Datei liegt trotzdem bei, um transparent zu machen, welche Drittsoftware im
Hintergrund verwendet wird — guter Stil für ein öffentliches GitHub-Repository.
