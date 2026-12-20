# discshift – PS1-Image-Konverter

**▶ [discshift im Browser öffnen](https://gpshansl.github.io/discshift/)**

Eine einzelne HTML-Seite, die PlayStation-1-Disc-Images zwischen den gängigen Formaten umwandelt. Sie läuft komplett im Browser: keine Installation, kein Server, deine Spiele werden nirgendwohin hochgeladen.

## Benutzung

1. [Die Seite öffnen](https://gpshansl.github.io/discshift/) oder [`index.html`](index.html) herunterladen und lokal im Browser öffnen (Doppelklick genügt, funktioniert auch offline).
2. Image-Dateien auf die Seite ziehen. Eine `.cue`, `.ccd` oder `.mds` immer zusammen mit den zugehörigen Image-Dateien.
3. Spielinfos prüfen, bei Bedarf den Dateinamen anpassen.
4. Auf das gewünschte Zielformat klicken und das Ergebnis speichern.

Ab zwei wartenden Images gibt es zusätzlich Knöpfe, die alle auf einmal umwandeln. Dasselbe Image lässt sich nacheinander in mehrere Formate umwandeln.

## Formate

| Format | Lesen | Schreiben |
|---|---|---|
| BIN/CUE (auch mehrere BINs pro Spiel) | ja | ja, als eine BIN mit passender CUE |
| CHD (cdlz, cdzl, cdfl, unkomprimiert) | ja | ja (cdzl) |
| ISO | ja | ja, mit Warnung, wenn Musik oder Videos verloren gehen |
| ECM | ja | ja |
| PBP (PSP-Eboot, auch Multi-Disc) | ja, außer verschlüsselten PSN-Originalen | nein |
| IMG/CCD (CloneCD) | ja | nein |
| MDF/MDS (Alcohol 120 %) | ja | nein |

Empfehlung für Emulatoren wie DuckStation oder RetroArch: **CHD** (eine Datei, kleiner, ohne Verlust) oder **BIN/CUE** (läuft überall). ISO eignet sich für PS1-Spiele nur eingeschränkt.

## Spielinfos und Benennung

Nach dem Ablegen zeigt die Seite, soweit im Image vorhanden:

- Seriennummer (z. B. `SLES-02965`) mit Link zur Websuche
- Region und das passende BIOS (`scph5502.bin` Europa, `scph5501.bin` USA, `scph5500.bin` Japan)
- Disc-Name, Erstellungsdatum, Tracks und Spielzeit
- bei PBP zusätzlich Titel und Symbolbild

Der Dateiname wird nach dem Redump-Schema vorgeschlagen:

```
Titel (Region) (Sprachen) (Disc 1) (Rev 1)
```

Auf Knopfdruck lädt die Seite einmalig die Redump-Titelliste aus der [libretro-database](https://github.com/libretro/libretro-database) (CC BY-SA 4.0, etwa 4 MB) und schlägt den offiziellen Titel vor. Der Abgleich läuft lokal, Angaben über dein Spiel werden nicht übertragen. Nach einer Umwandlung zeigt sie außerdem, ob die Prüfsumme des ersten Tracks mit dem Original übereinstimmt.

## Hinweise

- Ergebnisse liegen bis zum Speichern im Zwischenspeicher des Browsers. Bei vielen großen Spielen zwischendurch speichern und „Aus Liste entfernen“ klicken.
- PAL-Spiele mit LibCrypt-Kopierschutz brauchen oft eine `.sbi`-Datei. Diese gleich benennen wie das Image.
- Nutze nur Images von Spielen, die du selbst besitzt.

## Stand

Getestet mit künstlichen Test-Images, darunter mit dem Original-`chdman` geprüfte CHDs und einem Image in CD-Größe (650 MB). Mit echten Spiel-Images ist die Seite noch nicht ausführlich getestet.
