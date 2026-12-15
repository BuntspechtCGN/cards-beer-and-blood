# Cards, Beer and Blood – Projektdokumentation

Stand: 15.12.2026

## Überblick

„Cards, Beer and Blood“ ist ein Deckbuilder-Browserspiel für den Weird Wrestling Circus. Spielmechanik und Kartenwerte sind von Slay the Spire übernommen, Namen, Texte und Grafiken sind eigene. Das Spiel läuft komplett im Browser und wird als **eine einzige HTML-Datei** ausgeliefert, in der Code, Bilder, Sounds und Schriften eingebettet sind. Nur die Musik liegt als separate MP3-Dateien daneben.

| Bereich | Stand |
| --- | --- |
| Spielfiguren | 5: Der Butcher, Kardinal Rektal, El Mariachi, Chronoman, Inkasso Ayse |
| Karten | 148 Spielkarten + 8 Band-Karten (Zufallskarten) |
| Items / Tränke | 19 Items, 10 Tränke |
| Gegner | 10 normale Gegner, 2 Elite-Gegner, 5 Bosse (die jeweils anderen Spielfiguren) |
| Karte (Map) | 15 Etagen, 7 Spalten, danach der Bosskampf |
| Code | ca. 3.000 Zeilen in 4 JavaScript-Dateien + 1 Python-Buildskript |
| Online | [buntspechtcgn.github.io/cards-beer-and-blood](https://buntspechtcgn.github.io/cards-beer-and-blood/) (Repo BuntspechtCGN/cards-beer-and-blood) |

Die Logik ist in Schichten getrennt: **Daten** (was gibt es), **Engine** (wie läuft ein Kampf ab, ohne Grafik), **UI-Bausteine** (wie sieht etwas aus) und **Szenen** (welcher Bildschirm zeigt was und reagiert worauf).

## Sprachen, Bibliotheken und Werkzeuge

Das Spiel braucht außer Phaser keine Bibliothek und keinen Server. Alles andere ist eigener Code.

| Was | Wofür | Wo |
| --- | --- | --- |
| JavaScript (ES2020, ohne Module) | Gesamte Spiellogik und Darstellung | `src/*.js` |
| [Phaser 3.90](https://phaser.io) | 2D-Spiel-Engine: Szenen, Sprites, Tweens, Partikel, Sound, Eingabe, Skalierung | `package/dist/phaser.min.js`, wird in die HTML eingebettet |
| Python 3 | Buildskript, das alles zu einer HTML-Datei zusammenfügt | `build.py` |
| HTML / CSS | Rahmenseite, Ladebildschirm mit Fortschrittsbalken | in `build.py` als Vorlage |
| Schriften (Fontsource, WOFF2) | Lilita One (Titel), Barlow (Fließtext), Patrick Hand (Moderator-Dialoge) | `fonts/`, eingebettet als Base64 |
| Bildformat WebP, Audio MP3 | Alle Grafiken und Sounds | `*.b64`-Dateien, eingebettet |
| Pillow (Python) | Grafiken zuschneiden, skalieren, freistellen, nach WebP wandeln | nur beim Vorbereiten der Assets |
| ffmpeg | Sounds wandeln, lauter machen, schneiden | nur beim Vorbereiten der Assets |
| Playwright + Chromium, Node.js | Automatische Tests (Screenshots, Kampfsimulation) | nur in der Testumgebung |
| GitHub Pages | Hosting der fertigen `index.html` + `music/` | Repo BuntspechtCGN/cards-beer-and-blood |

Genutzte Phaser-Funktionen, die man kennen sollte: `Phaser.Scale.FIT` für die Anpassung an die Fenstergröße, `RenderTexture` + `Plane` (3D-Ebene) für die kippenden Holo-Karten, Partikel-Emitter für Funken und Bier, Geometriemasken für das Zerreißen von Karten und das Sound-System für Effekte. Die Musik läuft dagegen über normale HTML-`<audio>`-Elemente, damit sie gestreamt werden kann.

## Ordner- und Dateistruktur

Der Quellcode liegt in meiner Arbeitsumgebung, nicht in deinem Repo. In dein Repo `C:\Websites\cards-blood-and-beer` kommt nur das fertige Ergebnis: `index.html` und der Ordner `music/`.

| Datei / Ordner | Zeilen | Inhalt |
| --- | --- | --- |
| `src/data.js` | 468 | Reine Daten: Farben, Hilfsfunktionen, Figuren, alle Karten, Status-Effekte, Tränke, Items |
| `src/engine.js` | 408 | Gegner mit ihrem Verhalten, Begegnungen, die Kampf-Klasse `Combat`, Kartengenerator `genMap` |
| `src/ui.js` | 488 | Wiederverwendbare Bausteine: Ausrichtung, Text, Knöpfe, Kartenansicht, obere Leiste, Sound, Musik, Dialoge, Pause-Menü, Kartenraster, Sammlung, Holo-Kippkarte |
| `src/scenes.js` | 1552 | Alle Bildschirme (Szenen) und Run-Logik: Titel, Figurenansicht, Karte, Kampf, Belohnung, Kneipe, Zufallskarten, Sammlung, Shop, Ereignisse, Spind, Ende |
| `build.py` | 72 | Fügt alles zu `dist/index.html` zusammen |
| `*.b64` | – | Jede Grafik und jeder Sound als Base64-Text, eine Datei pro Asset |
| `cardsrc/` | – | Originale Kartengrafiken als PNG |
| `fonts/` | – | Schriften von Fontsource |
| `package/` | – | Phaser-Bibliothek |
| `dist/` | – | Ergebnis: `index.html` (ca. 23 MB) und `music/` |

Die vier JavaScript-Dateien werden beim Build in genau dieser Reihenfolge hintereinandergehängt: data → engine → ui → scenes. Es gibt keine Imports. Jede Datei darf alles benutzen, was in einer vorherigen Datei definiert ist. In der Praxis greifen `ui.js` und `scenes.js` gegenseitig aufeinander zu, weil die Funktionen erst beim Spielen aufgerufen werden, wenn alles geladen ist.

## Build-Prozess und Asset-Konventionen

`python3 build.py` erzeugt `dist/index.html`. Der Ablauf:

1. Die vier JS-Dateien werden zu einem Skript verbunden.
2. Phaser und die drei Schriften werden als Base64 eingebettet.
3. Alle `*.b64`-Dateien werden nach ihrem Namensanfang in Sammelobjekte sortiert (Tabelle unten).
4. Die Assets werden in Stücke von ca. 350 KB aufgeteilt. Zwischen den Stücken steht ein kleiner Aufruf `LP(x)`, der den Ladebalken weiterschiebt. So sieht man beim Laden echten Fortschritt.
5. Ganz am Ende startet `boot()` das Phaser-Spiel, sobald die Schriften geladen sind (maximal 2,5 s Wartezeit).
6. Die Szene `Boot` lädt alle Assets in Phaser und ruft `LOAD_DONE()` auf, das den Ladebildschirm ausblendet.

| Dateiname | Landet in | Wird im Spiel zu | Format |
| --- | --- | --- | --- |
| `card_<id>.b64` | `CARD_IMGS` | Kartengrafik der Karte mit dieser ID, wird automatisch zugeordnet | WebP 450×600 |
| `img_<key>.b64` | `IMGS` | Bild mit Schlüssel `<key>`, z. B. `img_bar`, `rel_<id>` (Item), `pot_<id>` (Trank), `evc_<id>` (Band-Karte), `jenny` | WebP |
| `spr_<key>.b64` | `SPRITES` | Gegner-Grafik, z. B. `spr_e_dick` | WebP, Höhe 560 |
| `snd_<key>.b64` | `SOUNDS` | Soundeffekt, z. B. `snd_riff`, `snd_gib1`…`6` | MP3 |
| `icon_*.b64` | `ICONS` | Kleine Symbole | WebP |
| `mask.b64`, `cleric.b64`, … | eigene Konstanten | Große Figurenbilder, Arena | WebP |
| `img_logo`, `img_gamelogo` | HTML-Ladebildschirm | Logos | WebP |

Regeln für neue Grafiken: immer nur proportional skalieren, transparenten Rand abschneiden. Kartengrafiken ohne Transparenz (wie die Band-Karten) werden mit der Kartenform einer sauberen Karte als Schablone freigestellt. Neue Grafiken brauchen keinen Code-Eintrag, wenn sie der Namenskonvention folgen: `card_<id>.b64` erscheint automatisch auf der Karte mit dieser ID.

## data.js: Figuren, Karten, Status, Tränke, Items

`data.js` enthält keine Grafik und keinen Ablauf, nur Definitionen. Wer Werte oder Texte ändern will, ist fast immer hier richtig.

**Grundlagen (Zeilen 1–10):** Farbpalette `COL`, Schriften `FT` (Titel) und `FB` (Fließtext), Zufallshelfer `rnd`, `pick`, `shuffle` und `wpick` (gewichtete Auswahl).

**Figuren `CHARS`:** Ein Eintrag pro Figur mit Name, Lebenspunkten, Startdeck, Start-Item, Orb-Farbe, Kurz- und Langbeschreibung und `asBoss` (welcher Bossgegner diese Figur ist). `CHAR_KEYS` legt die Reihenfolge fest: mask, cleric, mariachi, chrono, ayse.

**Karten `CARDS`:** Jede Karte wird mit `C('id', {...})` angelegt. Die wichtigsten Felder:

| Feld | Bedeutung |
| --- | --- |
| `name` | Anzeigename |
| `ch` | Figur (`mask`, `cleric`, …) oder `any` für Status, Flüche und Sonderkarten |
| `type` | `attack`, `skill`, `power`, `status`, `curse` |
| `rarity` | `starter`, `common`, `uncommon`, `rare`, `special` |
| `cost` / `cu` | Energiekosten / Kosten der Plus-Version |
| `target` | `enemy`, wenn man einen Gegner anvisieren muss |
| `v` / `u` | Zahlenwerte der normalen Karte / Änderungen der Plus-Version, z. B. `v:{d:6}, u:{d:9}` |
| `txt` | Funktion, die den Kartentext aus den Werten baut |
| `play` | Funktion, die beim Ausspielen läuft und die Kampf-Engine aufruft (`c.atk`, `c.blk`, `c.apply` …) |
| `x`, `ret`, `eth`, `unplayable` | Verbrauchen, Behalten, Flüchtig, Unspielbar |

Helfer wie `vals`, `costOf`, `exhausts` und `canUpgrade` lesen diese Felder unter Berücksichtigung der Plus-Version. `pool` und `rollCards` wählen Belohnungskarten nach Seltenheit aus. Die Bier-Karten stehen im Block „Zuschauerreaktion (Bierwürfe)“.

**Status `STATUS` (54 Einträge):** Jeder Effekt wie Stärke, Verwundbar oder Lars Liebeslied hat Name, Farbe, Kürzel für das Symbol und eine Beschreibungsfunktion. `debuff:1` markiert negative Effekte, die rundenweise ablaufen.

**Tränke `POTS` (10) und Items `RELICS` (19):** Name, Farbe, Beschreibung und die Wirkung als Funktion. Tränke haben `use`, Items haken sich über Ereignisnamen ein, z. B. `start` (Kampfbeginn), `end` (Kampfende) oder werden an passender Stelle in der Engine per `has('id')` abgefragt.

## engine.js: Kampf-Logik, Gegner, Begegnungen

`engine.js` rechnet den Kampf, zeichnet aber nichts. Jede sichtbare Folge (Schaden, Block, Status, Bierwurf) legt die Engine als Eintrag in die Liste `c.fx` ab. Die Kampfszene liest diese Liste danach aus und spielt die passenden Animationen und Sounds. Dadurch lässt sich die Engine auch ohne Browser testen, was die Simulation mit 6.000 Kämpfen nutzt.

**Gegner `ENEMIES` (17):** 10 normale Gegner, 2 Elite-Gegner (Der Türsteher, Schlafender Riese) und 5 Bosse. Jeder Gegner hat Name, LP-Spanne, Grafik und eine Funktion `next(e, c)`, die die nächste Aktion auswählt. Aktionen werden mit zwei Kurzformen gebaut:

- `A(id, name, schaden, treffer, extra)` für einen Angriff, optional mit Zusatzwirkung
- `M(id, name, absicht, funktion)` für alles andere (Blocken, Stärken, Schwächen, Fliehen)

`last(e)` liefert die letzten Aktionen, damit Gegner nicht dauernd dasselbe tun. Die gewählte Aktion steht als „Absicht“ über dem Kopf des Gegners.

**Begegnungen `ENC`:** Listen von Gegnergruppen für `easy` (die ersten 3 Kämpfe), `hard` (danach) und `elite`. Der allererste Kampf ist immer die Ringratte (Tutorial).

**Klasse `Combat`:** Ein Objekt pro Kampf mit Spielerwerten `p` (LP, Block, Status `st`, Haltung), Stapeln (`draw`, `hand`, `disc`, `exh`), Energie und Gegnern. Die wichtigsten Methoden:

| Methode | Aufgabe |
| --- | --- |
| `start` / `startTurn` | Kampf und Zug vorbereiten: Block weg, Energie auffüllen, Karten ziehen, Item- und Zufallskarten-Effekte |
| `play(uid, ziel)` | Karte ausspielen: Kosten, Wirkung (`play` der Karte), Ablage oder Verbrauchen, Kombo-Bier, Doppelt-Auslösen |
| `calc`, `atk`, `atkAll`, `hit` | Schadensberechnung mit Stärke, Schwach, Verwundbar, Haltung und Block |
| `blk`, `gainBlockRaw`, `apply` | Block geben, Status setzen |
| `crowdBeer` | Publikum wirft ein Bier (Schaden kommt erst beim Aufprall an) |
| `endTurn` | Hand ablegen, Zugende-Effekte, Zufallskarten-Zähler herunterzählen |
| `enemyAct`, `enemyAtk` | Gegner führt seine Absicht aus |
| `endRound` | Status-Dauern herunterzählen, neue Absichten wählen, nächster Zug |
| `check` | Sieg oder Niederlage prüfen (`c.over` = `'win'` / `'lose'`) |

**`genMap`:** Baut die Karte aus 15 Etagen und 7 Spalten mit 6 Pfaden. Feste Felder: Etage 1 Kampf, Etage 9 Spind, Etage 15 Kneipe. Sonst gewichteter Zufall (Kampf 50, Unbekannt 22, Kneipe 12, Elite 9, Shop 6), wobei Elite, Kneipe und Shop nicht zweimal hintereinander kommen.

## ui.js: UI-Bausteine, Ausrichtung, Musik, Optionen, Sammlung

`ui.js` enthält alles, was mehrere Szenen gemeinsam nutzen.

**Bildschirmgröße und Ausrichtung:** Die Spielfläche ist im Querformat 1280×720 und im Hochformat 720×1280 bis 720×1560 groß (`GW`, `GH`, `PORT`). `DY()` gibt die zusätzliche Höhe im Hochformat an, damit Layouts mitwachsen. `orientCheck` merkt, wenn das Handy gedreht wird, und startet die aktuelle Szene im neuen Format neu. Ein offener Dialog oder ein laufender Kampf wird dabei fortgesetzt. `FS` steuert den Vollbildmodus.

**Basisklasse `WS`:** Alle Szenen erben davon. Sie setzt beim Start offene Dialoge und das Pause-Menü zurück und übernimmt eine anstehende Drehung.

| Baustein | Aufgabe |
| --- | --- |
| `T(s, x, y, text, größe, farbe, opts)` | Text mit den Spielschriften, doppelter Auflösung, Umbruch und Kontur |
| `button`, `panel` | Knöpfe mit Hover und Klick-Sound, abgerundete Flächen |
| `tip`, `hoverTip` | Tooltip beim Überfahren |
| `cardView`, `cardArtView` | Eine Karte zeichnen (mit Grafik, Name im Banner, Kosten im Orb, Text im Textfeld) |
| `cardShred` | Animation, wenn eine Karte entfernt wird |
| `relicBadge`, `potKey` | Item- und Trank-Symbole |
| `topBar` | Obere Leiste mit Figur, LP, Kohle, Tränken, Items, Etage, Pause und Deck |
| `sfx`, `gsfx` | Soundeffekte abspielen (mit leichter Tonhöhen-Variation und Schutz gegen Doppelauslösung) |
| `MUSIC`, `MUSIC_CHAR`, `CROWD` | Menü-Playlist, Figurenmusik, Publikumsgeräusch |
| `SFXVOL`, `EVCH` | Gespeicherte Einstellungen Lautstärke (0–10) und Zufallskarten-Chance (0–100 %) |
| `dialog` | Moderator-Dialog mit Schreibmaschinen-Effekt |
| `pauseMenu` | Optionen: Weiter, Vollbild, Musik an/aus, nächster Song, Soundeffekte an/aus, Lautstärke, Zufallskarten, Auswahl-Stil (Kacheln/Karussell/Raster), Test: Bosskampf, Test: LP auffüllen, Zum Titelbildschirm |
| `openGrid` | Kartenraster zum Auswählen (Deck ansehen, Entfernen, Verbessern) |
| `upgradeFx`, `titleFx` | Animation „Verbessert!“, große Comic-Schriftzüge |
| `COLL`, `collToast` | Kartensammlung speichern, Meldung „Neue Karte in der Sammlung“ |
| `tiltCard` | Große Karte als 3D-Ebene, die mit der Maus mitkippt, optional mit Holo-Schimmer |

`ART` legt fest, wo auf einer Kartengrafik Kosten, Name und Text stehen (als Anteil von Breite und Höhe). Wer die Textposition auf allen Karten verschieben will, ändert nur diese eine Zeile.

## scenes.js: alle Szenen und ihr Ablauf

Jede Szene ist ein Bildschirm. Gewechselt wird mit `this.scene.start('Name')`. Der Spielstand eines Runs liegt in der globalen Variablen `RUN` und überlebt so den Szenenwechsel.

**Run-Funktionen (Dateianfang):** `newRun(figur)` legt einen neuen Run an (LP, 99 Kohle, Startdeck, Start-Item, 3 leere Trankplätze, neue Karte, zufälliger Boss aus den anderen Figuren). `enterNode` startet beim Klick auf ein Kartenfeld die passende Szene. `gainGold`, `addPotion`, `hasBelt` und `beltBadge` (Champion-Gürtel) sind kleine Helfer.

| Szene | Klasse | Was passiert dort |
| --- | --- | --- |
| Boot | `Boot` | Lädt alle Grafiken und Sounds in Phaser, erzeugt Effekt-Texturen (Funken, Ringe, Holo-Regenbogen), blendet den Ladebildschirm aus |
| Titel | `Title` | Figurenauswahl in drei Varianten (Kacheln, Karussell, Raster), Moderator-Begrüßung, Knöpfe Optionen und Kartensammlung |
| Figurenansicht | `CharDetail` | Figur groß mit Ansage, Beschreibung, Startdeck, Knopf „Antreten“ |
| Karte | `MapScene` | Scrollbare Karte, erreichbare Felder leuchten, beim ersten Besuch Boss-Auftritt mit Kamerafahrt |
| Kampf | `Combat_` | Siehe unten |
| Belohnung | `Reward` | Kohle, Trank, Item, Kartenauswahl nach einem Sieg, Perfect-Bonus |
| Kneipe | `Rest` | Bier trinken (heilen) oder Karte verbessern, jeweils mit Animation |
| Sammlung | `Collection` | Alle Karten nach Figur, Band-, Bier- und Sonstige Karten, große Kippansicht |
| Shop | `Shop` | Merch-Stand: Karten, Items, Tränke kaufen, Karte entfernen |
| Ereignis | `EventScene` | Unbekannt-Felder mit Jenny, Texte aus `EVENTS`, mehrstufige Entscheidungen, große Item-Anzeige |
| Spind | `Treasure` | Spind öffnet sich, Item erscheint davor |
| Ende | `End` | Niederlage oder Sieg, zurück zur Figurenauswahl |

**Kampfszene `Combat_`** (größter Teil, ca. 730 Zeilen): Sie erzeugt ein `Combat`-Objekt und zeichnet Figuren, Lebensbalken, Absichten, Hand, Energie und Stapel. Eingaben (Karte ziehen, Ziel wählen, Zug beenden) gehen an die Engine. Danach liest `playFx` die Liste `c.fx` und löst Animationen aus: Ausfallschritt, Treffereffekt je nach Angriffsname (`hitStyle` / `styleFx`), Schadenszahlen, Bierwürfe, Abwerfen, Tod mit pain-Sound. Weitere Teile:

- Tutorial im allerersten Kampf und Moderator-Dialoge
- Boss-Intro (`versusIntro`) mit MAIN-EVENT- und VERSUS-Grafik, Lichtkegeln, Pyro, Fotoblitzen
- Zufallskarten (`showEvent`, `holoCard`) mit Holo-Effekt und Riff-Sounds, Wirkung aus `EVCARDS`
- `finish()` wertet Sieg, Perfect und Bosssieg aus (`championFx` mit Moderator und Gürtel)

**Textlisten zum Bearbeiten:** `EVCARDS` (die 8 Band-Karten mit Name, Text und Wirkung), `EVENTS` (die 5 Unbekannt-Ereignisse), `BEER_IDS` (welche Karten in der Sammlung als Bier-Karten gelten).

## Spielablauf eines Runs

Jedes Feld führt zurück zur Karte, bis der Bosskampf den Run beendet.

```mermaid
flowchart TD
  T[Figurenauswahl] --> D[Figurenansicht] --> K[Karte, 15 Etagen]
  K -->|Feld wählen| F[Kampf] & E[Elite] & U[Unbekannt] & R[Kneipe] & S[Shop] & SP[Spind]
  F --> B[Belohnung]
  E --> B
  B --> K
  U --> K
  R --> K
  S --> K
  SP --> K
  K -->|nach Etage 15| BOSS[Bosskampf]
  BOSS -->|Boss besiegt| W[Sieg: Champion-Gürtel]
```

Ein Run beginnt mit der Figurenauswahl und endet nach dem Bosskampf oder mit einer Niederlage in irgendeinem Kampf. Niederlage und Sieg führen zum Endbildschirm und von dort zurück zur Figurenauswahl. Auf der Karte wählt man jeweils ein Feld der nächsten Etage; nur Kampf und Elite führen über den Belohnungsbildschirm zurück.

## Gespeicherte Daten, Tests, Veröffentlichung

**Gespeichert wird nur im Browser** (`localStorage`), pro Gerät und Browser getrennt. Ein laufender Run wird nicht gespeichert: Wer die Seite neu lädt, beginnt wieder bei der Figurenauswahl.

| Schlüssel | Inhalt |
| --- | --- |
| `wwc_belts` | Figuren, mit denen der Boss schon besiegt wurde (Champion-Gürtel) |
| `wwc_coll` | IDs aller schon gespielten Karten (Kartensammlung), Band-Karten als `ev_<id>` |
| `wwc_sfxvol` | Lautstärke 0–10 |
| `wwc_evch` | Chance auf Zufallskarten in Prozent |
| `wwc_mute`, `wwc_music_mute` | Soundeffekte bzw. Musik aus |

**Tests:** Ich teste jede Änderung automatisch, bevor ich sie ausliefere.

- **Kampfsimulation** mit Node.js: 6.000 Kämpfe nur mit der Engine, ohne Grafik. Sie meldet Siege, Niederlagen und Fehler.
- **Browser-Tests** mit Playwright und einem unsichtbaren Chromium in Quer- (1280×720) und Hochformat (412×915). Dabei werden Szenen direkt angesprungen und Screenshots gemacht.
- Einschränkung: In dieser Testumgebung läuft die Spieluhr stark verlangsamt. Lange Abläufe wie das Ende eines Bossintros sind dort kaum zu sehen.

**Veröffentlichung:**

1. `python3 build.py` erzeugt `dist/index.html`.
2. Die Datei kommt in deinen Ordner `C:\Websites\cards-blood-and-beer` (Musik liegt dort schon in `music/`).
3. Du committest und pushst, GitHub Pages zeigt danach die neue Version.
4. Zusätzlich aktualisiere ich das Artefakt „Cards, Beer and Blood“ in Claude zum schnellen Testen.

Wichtig: Der Quellcode (`src/`, `build.py`, die `.b64`-Assets) liegt bisher nur in meiner Arbeitsumgebung. Dort bleibt er höchstens etwa 30 Tage erreichbar. Als Sicherung sollte er mit ins Repo.

## Wie ändere ich was?

| Ich will … | Datei | Stelle |
| --- | --- | --- |
| Kartenwerte oder Kartentext ändern | `data.js` | Den Eintrag `C('<id>', …)` suchen, `v` / `u` oder `txt` anpassen |
| Eine neue Karte anlegen | `data.js` | Neuer `C(…)`-Eintrag; Grafik als `card_<id>.b64` |
| Startdeck, LP oder Start-Item einer Figur ändern | `data.js` | `CHARS.<figur>` |
| Statuseffekt umbenennen oder beschreiben | `data.js` | `STATUS` |
| Trank oder Item ändern | `data.js` | `POTS` bzw. `RELICS` |
| Gegnerverhalten oder Gegner-LP ändern | `engine.js` | `ENEMIES.<id>`, Funktion `next` |
| Welche Gegner zusammen auftauchen | `engine.js` | `ENC` |
| Verteilung der Kartenfelder | `engine.js` | `genMap`, Gewichte in `wpick(…)` |
| Text einer Zufalls-/Band-Karte | `scenes.js` | `EVCARDS` |
| Text eines Unbekannt-Ereignisses | `scenes.js` | `EVENTS` |
| Moderator-Texte | `scenes.js` | Aufrufe von `dialog(this, […])` in der jeweiligen Szene |
| Position von Name/Text auf allen Karten | `ui.js` | `ART` |
| Neuer Punkt im Pause-Menü | `ui.js` | `pauseMenu` |
| Neuer Sound | Asset | `snd_<name>.b64` anlegen, abspielen mit `sfx(this,'<name>')` |
| Treffereffekt für einen Angriffsnamen | `scenes.js` | `hitStyle` (Stichwörter) und `styleFx` (Aussehen) |

Nach jeder Änderung: `build.py` ausführen, testen, `index.html` ins Repo kopieren, pushen.
