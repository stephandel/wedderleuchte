# Wedderleuchte

Wetter-Web-App zum Installieren (PWA) für iPhone (390 px, Daumen unten), gebaut nach dem Design-Konfigurator
auf Grundlage des Codes der WeddaApp. Geschichte und frühere Entscheidungen: VERLAUF.md (nur bei Bedarf lesen).

## Projekt

- Repo `wedderleuchte`, GitHub Pages, Test-Seite https://stephandel.github.io/wedderleuchte/
- Ordner `~/KI Projekte/Wetter Apps/Wedderleuchte`. Dort anlegen, nirgendwo sonst.
- App-Version `0.9.0` (Pilot: 0.x.y), Design-Version 1. Build-/Cache-Version: nach jeder Änderung `node tools/version.js`.
- App-Symbol `app-symbol-1024.png` (Kamera-Linse mit „Heiter“) und `apple-touch-icon.png` (180 px), eingebunden per
  `<link rel="apple-touch-icon" href="apple-touch-icon.png">` und `<link rel="manifest" href="manifest.json">`; Service Worker für Offline.
- Speicher-Schlüssel (localStorage) und Cache-Namen beginnen mit `wedder-…`: alle Apps unter stephandel.github.io teilen
  sich Speicher und Cache. `sw.js` löscht nur eigene alte Caches.

## Gestaltung (Regeln aus `DESIGN.md`)

- Vor jeder Arbeit an der Oberfläche `DESIGN.md` lesen und jede Regel einhalten. `DESIGN.md` hat einen YAML-Kopf
  (Googles Schema), `tokens.json` ist dieselbe Liste im W3C-Format, `tokens.css` die Code-Fassung; bei Abweichungen gilt `tokens.css`.
- Nur Variablen aus `tokens.css`, keine Farben, Größen oder Abstände hart im Code. Einbinden in dieser Reihenfolge:
  `apple-ui/base.css`, `tokens.css`, `symbole.js`, `ikonen.js`. Wettersymbole nur über `WetterSymbol('regen')` (Satz „Klassisch"),
  Bedien-Symbole (Tabs, Menü, Teilen, Suche) nur über `Ikon('name')`.
- Harte Grenzen, nie verletzen: Fließtext mindestens 16 px, kein Text unter 11 px, Tippflächen mindestens 44 × 44 px,
  Kontrast Text mindestens 4,5:1 hell und dunkel, Zeilenlänge höchstens 75 Zeichen, Safe Areas, `prefers-reduced-motion`
  und `prefers-reduced-transparency` respektieren. Glas nur auf schwebenden Flächen, nie Glas auf Glas.
- Stimmung ausgewogen (50/100 seriös–verspielt), Farbton neutral, Farbigkeit 100 %, Schatten mittel. Nicht nachträglich
  ändern, sondern `tokens.css` neu erzeugen. Block „Ergänzt beim Bau“ in `tokens.css`: Himmel-Verlauf (Regel 13) mit
  `--himmel-schleier` (20 % oben, 40 % Mitte, 55 % unten; 20 % reichen am hellen Ende nicht für 4,5:1) und `--auf-himmel-*`;
  Lage nach aktuellem Wetter, Nacht und ±45 min Dämmerung.
- Aufbau: Reiter (Tab-Leiste), jeder Bereich ein eigener Bildschirm. Keine Webcam-Bilder fremder Betreiber ohne Erlaubnis.
- Querformat (iPhone liegend) und große Schrift (130 %, 150 %) nach DESIGN.md. Vor Abschluss prüfen: 390 px, Dunkelmodus,
  130 % Schrift, Offline-Zustand, Querformat, 150 %.

## Daten, Orte, Reiter, Startbildschirm

Datenquelle (Open-Meteo, `models=best_match`), Startort, Standardorte, Einheiten, Quellenzeile, Reiter Graphs/Karten/Rad/Sat/Mehr
und die Module 1–4 des Startbildschirms (Raster iPhone 2 / iPad 4 Spalten, Regen der nächsten 2 Stunden mit
`minutely_15=precipitation`) stehen verbindlich in `DESIGN.md` („Daten, Orte und Reiter“, „Startbildschirm: …“). Dazu und davor gilt:

- GPS-Standort nur nach Rückfrage, ohne Erlaubnis Startort Mannheim.
- Quellen zusätzlich: Radar je nach Ort „Deutscher Wetterdienst (CC BY 4.0)“ oder „RainViewer“ (unter „Mehr“ beide);
  „Temperatur-Aussicht: Open-Meteo.com Ensemble, Modell ECMWF IFS (CC BY 4.0)“. Bright Sky (DWD-Vorhersage) bleibt draußen.
- Modul 5 am Ende: „Wie sicher ist die Vorhersage?“ (`sicherheit.js`): Ensemble ECMWF IFS (51 Läufe), 10 Tage, Band
  10.–90. Perzentil für Tiefst- und Höchstwert, Wort sicher (Spanne ≤ 3 °C) / mittel (≤ 6 °C) / unsicher, Erklär-Satz
  beim Antippen. Höchstens alle 3 Std. abfragen; bei Ausfall fehlt die Kachel (oder zeigt den letzten Stand).
- Tagesliste/Stunden: Tagesnamen und „Aktuell" in `--label`; „Heute" ohne Balken, nur Wort und erste Zeile; Uhrzeit mittig über jeder Stundenspalte.
- Graphs: `meteogramm.js` + `meteogramm.css` aus dem Projektpaket einbinden, nicht nachbauen, nicht ändern. Aufruf:
  `Meteogramm.einbauen({ ziel: '#graphs', orte: [{id: 'mannheim', name: 'Mannheim', lat: 49.4875, lon: 8.466}], zeilen: ['sonne', 'temp', 'wind', 'regen'], zeilenStandard: ['sonne', 'temp', 'wind', 'regen'], werteKlug: false, wertePaare: [] })`.
  Farben über `--mg-*` an `.mg` (z. B. `--mg-flaeche: var(--bg-2)`, `--mg-text: var(--label)`, `--mg-akzent: var(--akzent)`).
- Bausteine aus `KI Projekte/Wetter Apps/WetterPro Nachbauten/gemeinsam/` übernehmen statt neu bauen (`meteogramm.js`, `wpkarte.js`).
  `.mg`/`.wk` sitzen auf dem Behälter selbst (`#graphs.mg`, `#karte.wk`); die Meteogramm-Fläche muss deckend sein (Datumsfahne kehrt Fläche und Text um).
- Im DWD-Gebiet hat das Radar den 5-Minuten-Takt (unten), Satellit-Ebenen behalten die 10-Minuten-Zeitleiste.
- Vollbild: ⤢ im Meteogramm und in der Ebenenleiste legt den Inhalt als Blatt über den Bildschirm; „Fertig“, Esc, Zurück
  schließen; im Karten-Blatt Umschalter „Radar & Satellit | Karten“. Schalter „Meteogramm und Karten immer im Vollbild“
  (`wedder-vollbild-immer`): Graphs und Rad/Sat öffnen gleich als Blatt; Schließen bleibt im Reiter mit kleiner Ansicht, erst
  der nächste Besuch öffnet wieder das Blatt.

## Regen-Radar (DWD, `radar-dwd.js` vor `wpkarte.js` einbinden)

- Im DWD-Gebiet (`RadarDWD.abgedeckt`) kommt das Radar in Reiter und Kachel von `maps.dwd.de` (`dwd:Niederschlagsradar`,
  CC BY 4.0): 5-Minuten-Takt, 90 Min gemessen + bis 2 Std. Vorhersage, Titel „gemessen vor X Min“ / „Vorhersage für in X Min“,
  Farbskala leicht/mäßig/stark. Außerhalb (Fuerteventura) und bei DWD-Ausfall RainViewer.
- Falle DWD-Tempo: etwa alle 5 Min 1–1,5 Min langsam (3–14 s je Bild) oder stumm. Fehlt das neueste Bild nach 600 ms,
  zeigt die letzte RainViewer-Aufnahme, ehrlich beschriftet („RainViewer, gemessen vor X Min“ / „· RainViewer“ / Etikett),
  Tausch erst, wenn das DWD-Bild vollständig ist; nach 10 s „antwortet gerade nicht“. Radarbild wartet nicht auf die
  Ortsmarken-Abfrage. Abspielen schaltet erst bei geladenem Bild weiter (höchstens 12 s, dann Halt mit Hinweis).
- Falle Zeitregler (iPhone-Absturz): neue Bilder erst nach 150 ms Fingerruhe laden (Uhrzeit sofort), ladende überholte Bilder
  entfernen, höchstens 4 fertige behalten (`DWD_BEHALTEN`).
- Falle Zoomen: Leaflet wirft ohne Zoom-Animation alle Kacheln weg (`viewprereset`); `wpkarte.js` legt vorher Kopien der
  fertigen Kacheln als Platzhalter (Ebene `wkPlatzhalter`, aus dem Bildspeicher), das neue Bild lädt unsichtbar und ersetzt
  sie erst vollständig (keine Mischung). Weniger als halbe Kartenmitte gedeckt und neueste Messung gewählt: nach 600 ms RainViewer (jedes Mal).

## Kamera und Teilen (Wetterfoto-Studio)

- `lib/kamera-studio/` nie von Hand ändern: in `Wetter Apps/Kamera Konfigurator/src/` ändern, `node tools/kamera-studio-holen.js`, dann `node tools/version.js`.
- Runder Knopf in der Tab-Leiste öffnet Studio und Kamera, Teilen-Symbol oben das Studio ohne Kamera (Regel 27 in `DESIGN.md`).
  `stufenWahl` an (Umschalter „Einfach | Profi“, Stephans Entscheidung), `beispielHaupt` aus.
- Nie GPS oder Foto-Metadaten weitergeben; exportierte JPEGs tragen nur das Aufnahmedatum (DateTime, DateTimeOriginal).
- Eigener Speichername `wedderleuchte` (`KS_SPEICHER`): IndexedDB `wedderleuchte-ks-galerie`, Nutzerwahl `wedderleuchte-ks-nutzer-…`.

## Tests

Playwright liegt nicht im Repo: `NODE_PATH="<Ordner mit playwright>/node_modules"` (z. B. `Wetter Apps/Design Konfigurator/konfigurator/node_modules`).
- `node tests/app.test.js` (Wetterfoto in Abschnitt 2 und 5; `tests/fixtures/foto.jpg` ist per .gitignore nicht im Repo, lokal hinlegen, z. B. aus der WeddaApp)
- `node tests/vollbild.test.js`, `node tests/verkleinern.test.js`
- `node tests/radar-sicherheit.test.js` (ohne Browser); `PORT=8975 node tests/radar-dwd.test.js` (WebKit 402/320, hell/dunkel, Fehlerfälle, Corralejo)
- `PORT=8976 node tests/radar-tempo.test.js` (ca. 4 Min), `PORT=8977 node tests/regler-schnell.test.js` (ca. 1,5 Min), `PORT=9231 node tests/zoom-tempo.test.js` (ca. 2 Min)
