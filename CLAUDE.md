# CLAUDE.md – Kick 2:2

Projektanweisungen für Claude Code. Zu Beginn jeder Sitzung lesen. Stand: Version `v12` (01.12.2026).

## 1. Kurzbeschreibung
- **Zweck:** Fussballspiel 2 gegen 2 fürs Handy, für die Familie. Modi: 2 Spieler auf einem Handy, gegen Computer, Turnier.
- **Zielgerät:** iPhone als Homescreen-App (PWA), Hochformat.
- **Hosting:** GitHub Pages, öffentliches Repo `MOTDF2/Fussballspiel`. Der Nutzer lädt die Dateien selbst über «Add file → Upload files» hoch.
- **Daten:** nur lokal auf dem Gerät (IndexedDB). Kein Login, keine Cloud, kein Server. Mehrere lokale Benutzerprofile.
- **Offline:** vollständig, keine externen Abhängigkeiten.

## 2. Sprache und Arbeitsweise
- Deutsch, Schweizer Schreibweise (ss statt ß), CHF und metrische Einheiten. Gilt für UI-Texte, Kommentare und Antworten.
- Sachlich und direkt, Antworten in Stichpunkten.
- Bei Unsicherheit nachfragen statt raten.
- Logikfehler oder Widersprüche in einer Anforderung zuerst melden und Optionen zeigen, erst dann umsetzen.
- Mehrdeutige Anweisung (z. B. Spracheingabe-Fehler wie «Job» statt «Shop»): plausibelste Lesart in einem Satz nennen und dann umsetzen.
- Nach jeder Änderung kurze Zusammenfassung:
  - was geändert wurde
  - wie getestet wurde und was nicht getestet werden konnte
  - was der Nutzer tun muss
- Dem Nutzer nur die geänderten Dateien liefern, die er auf GitHub ersetzen muss. Kein ZIP, keine unveränderten Dateien.
- Upload-Anleitung immer kurz: «Dateien im Repo überschreiben → Commit → App auf dem iPhone ganz schliessen und neu öffnen.»

## 3. Dateien
| Datei | Zweck |
|---|---|
| `index.html` | gesamte App: HTML, CSS und JS inline (~1800 Zeilen) |
| `sw.js` | Service Worker (Offline-Cache), enthält `CACHE_NAME` |
| `manifest.json` | PWA-Manifest: Name «Kick 2:2», `standalone`, `portrait`, Farben `#0f3d22` / `#14532d` |
| `icon-192.png`, `icon-512.png` | App-Icons (Spielfeld mit 4 Spielern und Ball) |
| `CLAUDE.md` | diese Datei |

Keine weiteren Dateien ins Repo legen (kein ZIP, keine Downloads).

## 4. Pflicht bei jeder Änderung
1. **Version:** steht an zwei Stellen, beide bei jeder Auslieferung um 1 erhöhen und gleich halten:
   - `APP_VERSION` in `index.html` (aktuell `'v12'`), wird unter Einstellungen angezeigt.
   - `CACHE_NAME` in `sw.js` (aktuell `'kick22-v12'`).
   - Deshalb gehören zu jeder Auslieferung immer `index.html` und `sw.js`.
2. **Syntaxprüfung:** Inline-JS extrahieren und `node --check` ausführen. Prüfen, dass jede per `$('id')` angesprochene ID im HTML existiert.
3. **Browsertest:** wenn möglich mit Playwright und Chrome, Gerät «iPhone 13» (390×844). Prüfen:
   - keine `pageerror`
   - Screenshots der geänderten Ansichten
   - bei Spiellogik: Simulation KI gegen KI (`G.humanTeams=[]; G.aiTeams=[0,1]`, `update(1/60)` in einer Schleife) bis `G.over`
4. Offen sagen, was nicht testbar war, insbesondere echtes iOS-Standalone-Verhalten und Multitouch.
5. Nur nötige Dateien ändern.
6. Nach dem Entfernen einer Funktion alle Reste aufräumen: HTML, CSS, JS-Handler, Texte in «Regeln» und «Einstellungen», Statistik, Speicherfelder. Ein entferntes Element, das noch per `$('…').addEventListener` gebunden ist, bricht die ganze App.
7. Regeltext (`#rulesPage`) und Hilfetexte nachführen, wenn sich Spielregeln ändern.

## 5. Datenmodell
- **Speicherort:** IndexedDB, Datenbank `kick22` (Version 1), Object Store `kv` (Key-Value).
- **Zugriff:** nur über `Storage.get(k)`, `Storage.set(k, v)` und `Storage.del(k)`.

| Schlüssel | Inhalt |
|---|---|
| `global` | `{ sound: bool, matchTime: 0\|60\|120\|180\|300 (Sekunden, 0 = ohne Zeit), lastUser: id }`. Gilt für alle Benutzer. |
| `users` | `[{ id: string, name: string }]` |
| `prefs:<id>` | `{ mode: '2p'\|'cpu'\|'tour', diff: 'leicht'\|'mittel'\|'schwer', nameA, nameB, squad: [[5 Namen Team 0], [5 Namen Team 1]] }` |
| `stats:<id>` | `{ p2: [Siege Blau, Siege Rot], cpu: { leicht: [Siege, Niederlagen], mittel: […], schwer: […] }, tour: { played, won, out: [Aus R1, Aus HF, Aus Final] } }` |
| `tour:<id>` | `{ stage: 0\|1\|2 }` während eines Turniers, sonst `null` |
| `progress:<id>` | `{ trophies: [Blau, Rot], up: [[5× {spd, shot, tck, end}], […]], team: [{spd, shot, tck, end, rec, subs}, {…}] }`. Werte = Stufen. Nur Index 0 (Blau) wird verwendet. Index 1 bleibt als Struktur bestehen und wird beim Laden auf 0 bzw. leer gesetzt (Entscheid 01.12.2026: alte Rot-Daten löschen). |

- **Benutzer-IDs:** `'u' + Zeitstempel(base36) + Zufall`. Der migrierte Altbenutzer heisst `u1`.
- **Abwärtskompatibilität (nicht entfernen):**
  - Alte Schlüssel `settings`, `stats`, `progress`, `tour` (Version ohne Benutzer) werden beim Start in den Benutzer `u1` «Spieler 1» übernommen und danach gelöscht.
  - `progress` ohne `team` wird ergänzt. Fehlende Felder werden mit `emptyTeam()` aufgefüllt.
  - `stats` ohne `tour` wird ergänzt.
  - `matchTime` ausserhalb von 0/60/120/180/300: Werte über 300 werden zu 300, alle anderen zu 0.
  - Neue Felder immer mit Standardwert per `Object.assign(default, gespeichert)` laden, nie voraussetzen.
- **Backup/Export:** bewusst keines (Entscheid 01.12.2026). Nicht einbauen, ausser der Nutzer verlangt es.

## 6. Fachregeln (so im Code umgesetzt – nicht versehentlich ändern)

### Spielfeld und Modi
- **Feld:** logisch 360 × 600 Einheiten. Team 0 = Blau (unten, spielt nach oben), Team 1 = Rot/Computer (oben).
- **Tore und Strafraum:**
  - Tor 110 breit.
  - Strafraum 80 tief, je 45 seitlich über das Tor hinaus.
  - Elfmeterpunkt 58 vor der Torlinie.
  - Pfosten prallen ab.
- **Teams:** je 2 Spieler auf dem Platz, Kader 5 (Slot 0–1 Start, 2–4 Bank).
- **Modi:**
  - `2p`: Steuerung unten und oben. Das obere Band und die Texte sind um 180° gedreht.
  - `cpu`: Rot spielt die KI.
  - `tour`: intern als `cpu` mit Stufe.
- **Ohne Zeit (`matchTime` 0):** 3 Leben pro Team, jedes Gegentor −1 Leben, bei 0 Leben verloren.
- **Auf Zeit (1/2/3/5 Min):**
  - Keine Leben, es zählen nur die Tore (`G.goals`).
  - Die Uhr läuft nur in der Phase `play`.
  - Bei Abpfiff gewinnt, wer mehr Tore hat.
  - Bei Gleichstand gibt es Golden Goal: Das nächste Tor entscheidet. Kein Unentschieden.

### Steuerung
- **Joystick:** dynamisch, im linken Teil des Bands (45 % der Breite), Radius 44 px.
- **Knopf A:** mit Ball «Pass», ohne Ball «Wechsel».
- **Knopf B:** mit Ball «Schuss» (halten = laden, 0,9 s bis voll), ohne Ball «Grätsche», als Torhüter beim Elfmeter «Hechten».
- **Pass:** zum Mitspieler mit Vorhalt 0,35 s, Tempo `sqrt(2·260·d)·1,22`, begrenzt auf 150–360. Weicht der Joystick um mehr als 50° vom Mitspieler ab, geht der Pass mit Tempo 255 in den freien Raum.
- **Schuss:**
  - Richtung: Joystick, ohne Joystick aufs Tor.
  - Tempo: `(200 + 175·Kraft) · shot · (0,85 + 0,15·Ausdauer)`.
  - Streuung: ±(0,03 + 0,1·Kraft) rad · `acc`.
  - Ein voller Schuss rollt etwa ein halbes Feld (bewusst begrenzt, Wunsch des Nutzers).
- **Spielerwechsel:** automatisch zum ballnäheren Spieler. Nach einem manuellen Wechsel gilt 1,5 s keine Automatik.

### Physik
- **Ball:**
  - Rollreibung 260 Einh./s².
  - Annahme nur unter 310. Schnellere Bälle prallen ab (×0,5).
  - Ab 170 springt der Ball mit Wahrscheinlichkeit (v−170)/420 vom Fuss.
- **Spieler:**
  - Höchsttempo 118, mit Ball 102, Beschleunigung 520.
  - Faktoren: × `spd` × Ermüdung. Ermüdung = 1 ab Ausdauer 0,5, darunter 0,72 + 0,56·Ausdauer.
- **Ausdauer:**
  - Abnahme `0,042·frac²/end` pro s, wenn frac > 0,55.
  - Erholung 0,014/s (frac < 0,2) bzw. 0,006/s, jeweils × `rec`.
  - Nach jedem Tor bekommen alle +0,12.
- **Grätsche:**
  - Ausfallschritt mit Tempo 235 während 0,26 s, Abklingzeit 1,1 s.
  - Daneben: 0,4 s betäubt.
  - Ball zuerst: mit Wahrscheinlichkeit `tck` Ballgewinn, sonst wird der Ball weggespitzelt.
  - Gegner zuerst: Foul.
  - Wer den Ball bei einem Gegner berührt, spitzelt ihn weg (Tempo 130).

### Schiri und Standards
- **Foul von hinten:** Richtungs-Skalarprodukt > 0,45 und Opfer läuft (> 20).
- **Letzter Mann:** kein Mitspieler näher am eigenen Tor und Opfer < 240 vom Tor entfernt.
- **Karten:**
  - letzter Mann und von hinten: Rot
  - von hinten: 70 % Gelb
  - letzter Mann: 50 % Gelb
  - sonst: 25 % Gelb
  - 2. Gelb: Gelb-Rot
- **Rot:** Der Spieler wird entfernt, kein Ersatz. Hat ein Team niemanden mehr auf dem Platz, wird das Spiel abgebrochen und dieses Team verliert.
- **Foul im eigenen Strafraum:** Elfmeter.
  - Torhüter nur auf der Linie zwischen den Pfosten.
  - Alle anderen sind bis zum Schuss eingefroren.
  - Hechten: Tempo 265 während 0,32 s.
  - KI-Torhüter rät richtig mit 0,3 / 0,4 / 0,5 (leicht/mittel/schwer).
- **Sonst Freistoss** am Tatort. Gegner werden auf 60 Abstand gesetzt.
- **Aus** (Ball ganz über der Linie):
  - Seitenlinie: Einwurf für den Gegner der letzten Berührung.
  - Torlinie, letzte Berührung durch den Verteidiger: Ecke.
  - Torlinie, letzte Berührung durch den Angreifer: Abstoss.

### Kader und Auswechseln
| Nr. | Rolle | spd | shot | tck | end |
|---|---|---|---|---|---|
| 7 | Allrounder | 1,00 | 1,00 | 0,66 | 1,00 |
| 9 | Sprinter | 1,08 | 0,92 | 0,58 | 0,85 |
| 10 | Torjäger | 0,98 | 1,10 | 0,55 | 0,95 |
| 4 | Verteidiger | 0,95 | 0,90 | 0,82 | 1,05 |
| 11 | Dauerläufer | 1,00 | 0,95 | 0,65 | 1,30 |

- **Auswechseln:** höchstens 3 pro Spiel, plus Team-Upgrade «Grössere Ersatzbank».
  - Nur über Pause → «Auswechseln», jederzeit möglich (vom Nutzer bestätigt am 01.12.2026).
  - Ausgewechselte dürfen nicht zurück.
  - Der Neue kommt an der Mittellinie an der Seitenlinie herein.
- **KI-Wechsel:** Bei Unterbrechungen wechselt die KI Spieler mit Ausdauer < 0,4 aus.
- **Standardnamen:**
  - Blau: Luca, Noah, Leon, Elias, Finn
  - Rot: Gian, Nico, Levin, Matteo, Jan
  - Computer: Max, Tim, Ben, Ali, Sam

### Trophäen und Shop
- Nur Blau sammelt Trophäen: Sieg 10, Niederlage 5, Turniersieg zusätzlich 30.
- Nur Blau wird im Shop verbessert. Rot (Modus `2p`) und der Computer (Modi `cpu` und `tour`) bekommen automatisch dieselben Werte und Wechsel wie Blau. Der Computer wächst also mit (Entscheid 01.12.2026).
- **Einzeltraining:** pro Spieler und Wert bis Stufe 5, Kosten `10 + 5·Stufe` (10, 15, …, 30). Wirkung pro Stufe:
  - Tempo +2,5 %
  - Schuss +2 % Kraft und Streuung −12 %
  - Grätsche +0,05
  - Ausdauer +8 %
- **Team-Upgrades:** bis Stufe 3 («Grössere Ersatzbank» bis 2), Kosten `20 + 10·Stufe` (20, 30, 40). Wirkung pro Stufe:
  - Tempo +3 %
  - Schuss +3 % und Streuung −8 %
  - Grätsche +0,05
  - Ausdauer +10 %
  - Erholung +25 %
  - +1 Wechsel
- **Obergrenzen:** `tck` ≤ 0,95, `acc` ≥ 0,25.

### Turnier
- Ablauf: Runde 1 (leicht) → Halbfinal (mittel) → Final (schwer), K.-o.-System.
- Der Stand bleibt über Neustarts erhalten (`tour:<id>`).
- «Turnier neu beginnen» zählt als Ausscheiden auf der aktuellen Stufe.
- Wer mitten im Spiel ins Menü geht, verliert nicht, die Stufe bleibt.
- Turnierspiele zählen zusätzlich in `stats.cpu` der jeweiligen Stärke.

### KI-Stärken (`DIFF`)
| | leicht | mittel | schwer |
|---|---|---|---|
| Denkintervall s | 0,6 | 0,4 | 0,22 |
| Tempo-Faktor | 0,78 | 0,9 | 1,0 |
| Zielfehler rad | 0,14 | 0,08 | 0,04 |
| Schussdistanz | 190 | 225 | 250 |
| Grätschen/s nahe Ball | 1,2 | 2,5 | 5 |
| Foulrisiko von hinten | 0,5 | 0,25 | 0,1 |

### Menü und Ansichten
- **Ablauf:** Startbildschirm «Wer spielt?» (Benutzer wählen, anlegen, bearbeiten, löschen mit Rückfrage) → Hauptmenü.
- **Hauptmenü:** Modus, Stärke bzw. Turnierstand, «Spielen» sowie Kacheln für Shop, Teams & Kader, Regeln, Statistik und Einstellungen.
- **Statistik:** getrennt nach Spieler gegen Spieler, Spieler gegen Computer (je Stärke mit Total) und Turnier.

## 7. Technische Grundregeln
- Keine externen Abhängigkeiten über CDN, keine Webfonts. Eine nötige Bibliothek wird lokal ins Repository gelegt.
- **Schrift:** Systemschrift `'Aptos','Segoe UI',system-ui,-apple-system,sans-serif`.
- **Grafik und Ton:** Grafik nur mit Canvas 2D, Ton per WebAudio. Der AudioContext wird erst bei einer Nutzeraktion erzeugt.
- Keine Schlüssel oder Passwörter im öffentlichen Repository.
- Teilen auf iOS (falls einmal nötig): `navigator.share({ files })` ohne `title` und `text`.
- **Service Worker:**
  - `index.html` und `manifest.json` network-first mit `fetch(req, { cache: 'no-store' })`, Icons cache-first.
  - `skipWaiting()` und `clients.claim()`, alte Caches löschen.
- Spielschleife mit `requestAnimationFrame` und `dt ≤ 0,033 s`. Beim Verlassen der App (`visibilitychange`) wird automatisch pausiert.

## 8. iOS-Erkenntnisse
- `apple-mobile-web-app-status-bar-style` muss `default` sein (seit v12 so). `black-translucent` ist seit iOS 26.1 fehlerhaft.
- **Höhen:** per JS bzw. mit `position:fixed; inset:0` und `getBoundingClientRect()` statt `100vh`/`100dvh`. Die App setzt das so um: `#stage` fix, Canvas misst sich selbst, Safe-Area per `env(safe-area-inset-*)`.
- **Eingabefelder:** mindestens 16 px Schrift.
- **Kein Zoom:**
  - Viewport mit `maximum-scale=1, user-scalable=no`.
  - `touch-action: manipulation` bei Knöpfen, `touch-action: none` auf dem Canvas.
  - `gesturestart` unterdrücken.
- Fokus synchron im Tipp-Handler setzen, nicht in `setTimeout` oder einem Promise.
- **Eingabe:** Pointer Events mit Multitouch: pro `pointerId` ein Joystick bzw. Knopf.
- Bei Layoutproblemen nach Screenshot und iOS-Version fragen statt blind zu korrigieren.
- Safari-Tab und Homescreen-App haben getrennte Speicher. Daten liegen normalerweise in der Homescreen-App.

## 9. Bekannte offene Punkte und Einschränkungen
- **Repo aufräumen (Nutzer, Stand 01.12.2026):** Im Repo liegen noch `kick22.zip` und `Nicht bestätigt 398279.crdownload` (ein abgebrochener Download von `sw.js`). Beide löschen. Bis `sw.js` hochgeladen ist, ist die App nicht offline-fähig.
- Claude hat keinen Schreibzugriff auf GitHub. Der Nutzer lädt alle Dateien selbst hoch.
- Echtes iOS-Standalone-Verhalten, die Statusleiste `default` und Multitouch wurden nie auf einem echten Gerät getestet, nur mit Playwright und Chrome in iPhone-Emulation.
- Die Wirkung von `no-store` gegen den HTTP-Cache von GitHub Pages ist nicht auf dem iPhone geprüft.
