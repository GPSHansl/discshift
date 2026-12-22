<p align="center"><img src="banner.svg" alt="ps1-discshift – PS1-Disc-Images umwandeln, direkt im Browser" width="100%"></p>

# ps1-discshift – PS1-Image-Konverter

**▶ [ps1-discshift im Browser öffnen](https://gpshansl.github.io/ps1-discshift/)**

Eine einzelne HTML-Seite, die PlayStation-1-Disc-Images zwischen den gängigen Formaten umwandelt. Sie läuft komplett im Browser: keine Installation, kein Server, deine Spiele werden nirgendwohin hochgeladen.

## Benutzung

1. [Die Seite öffnen](https://gpshansl.github.io/ps1-discshift/) oder [`index.html`](index.html) herunterladen und lokal im Browser öffnen (Doppelklick genügt, funktioniert auch offline).
2. Ein Assistent führt in vier Schritten durch ein Spiel nach dem anderen:
   1. **Spiel laden:** Image-Dateien auf die Seite ziehen. Eine `.cue`, `.ccd` oder `.mds` immer zusammen mit den zugehörigen Image-Dateien.
   2. **Prüfen & Format:** Spielinfos ansehen, bei Bedarf den Dateinamen anpassen, auf Wunsch eine `.sbi`-Datei angeben und das Zielformat anklicken.
   3. **Umwandeln:** läuft von selbst, mit Fortschrittsanzeige.
   4. **Speichern:** alle Dateien speichern, dann „Speicher freigeben“. Danach ist der Browser bereit für das nächste Spiel.

So belegt immer nur ein Spiel Speicher im Browser. Spiele mit mehreren Discs als PBP werden in einem Durchgang umgewandelt, bei BIN/CUE wird jede Disc einzeln geladen.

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

## PAL-Spiele mit LibCrypt (SBI)

Manche PAL-Spiele laufen nur mit den Schutzdaten der Original-Disc, die in einer `.sbi`-Datei stehen. Diese Datei kannst du zusammen mit dem Spiel ablegen oder im zweiten Schritt auswählen. Bei mehreren Discs gibt es pro Disc eine Auswahl.

- **Alle Formate:** Die `.sbi` wird passend zum neuen Dateinamen mit ausgegeben. Lege sie neben das Image.
- **CHD:** Die Schutzdaten werden zusätzlich als Subchannel in die CHD eingebaut. DuckStation und Beetle PSX können sie dort lesen.

Das Spiel selbst wird nicht verändert. Wandelst du eine solche CHD später wieder um, gib die `.sbi` erneut an: Eingebaute Schutzdaten liest die Seite nicht aus.

## Hinweise

- Nutze nur Images von Spielen, die du selbst besitzt.

## Stand

Getestet mit künstlichen Test-Images, darunter mit dem Original-`chdman` geprüfte CHDs und einem Image in CD-Größe (650 MB). Die in CHDs eingebauten Schutzdaten sind nur gegen die Formatbeschreibung geprüft, noch nicht mit `chdman`, im Emulator oder mit einem echten LibCrypt-Spiel. Mit echten Spiel-Images ist die Seite noch nicht ausführlich getestet.
