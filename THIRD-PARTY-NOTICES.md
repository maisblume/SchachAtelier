# Verwendete Drittanbieter-Software

## Stockfish

Diese App bringt die Schach-Engine **Stockfish.js** (Version 11, von Nathan Rugg
als WebAssembly kompiliert) im Ordner `stockfish/` direkt mit (`stockfish.js` +
`stockfish.wasm`), um den Computergegner ab der Stufe "Fortgeschritten" zu
betreiben. Das macht die App unabhängig von CDN-Verfügbarkeit — manche mobilen
Netze/Firewalls blockieren CDN-Domains wie jsDelivr oder unpkg, eine Datei vom
selben Server wie die App selbst kann so nicht blockiert werden. Schlägt das
lokale Laden aus irgendeinem Grund fehl, versucht die App automatisch dieselben
CDN-Mirrors wie zuvor als Rückfallebene.

- Projekt: https://stockfishchess.org
- Stockfish.js-Quellcode: https://github.com/nmrugg/stockfish.js (Branch "Stockfish11")
- Original-Engine: https://github.com/official-stockfish/Stockfish
- Lizenz: **GNU General Public License v3.0 (or later)**
- Vollständiger Lizenztext: liegt als `stockfish/LICENSE.txt` bei, sowie unter
  https://www.gnu.org/licenses/gpl-3.0.html

Stockfish ist freie Software; es kann unter den Bedingungen der GNU General Public
License, wie von der Free Software Foundation veröffentlicht, weitergegeben und/oder
modifiziert werden. Es wird OHNE JEDE GEWÄHRLEISTUNG bereitgestellt.

Der Kern der Schach-App (Regel-Engine, KI der eingebauten Ersatz-Engine,
Eröffnungstrainer, UI) ist eigener Code und nicht Teil dieses Hinweises.

---

## Hinweis zur Nutzung

Da `stockfish.js`/`stockfish.wasm` jetzt im Repository enthalten sind (statt nur
per CDN nachgeladen), liegt die GPLv3-Lizenzdatei (`stockfish/LICENSE.txt`) direkt
daneben — das ist bei mitgelieferter GPL-Software guter, sauberer Stil. Für private
Nutzung (auch mit Familie/Freunden geteilt) ergeben sich daraus keine weiteren
Pflichten.
