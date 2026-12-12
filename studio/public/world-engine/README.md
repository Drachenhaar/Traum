# Dragoncore World Engine 0.1

Ein eigenständiger, statischer Three.js-Technikversuch. Er verändert die bestehende Studio-App und das Kartendokument nicht.

## Öffnen

Nach Veröffentlichung über GitHub Pages:
https://drachenhaar.github.io/Traum/studio/world-engine/

Direkt lokal kann die Datei über einen beliebigen statischen Webserver geöffnet werden. Für ES-Module und Import Maps sollte sie nicht als file://-URL gestartet werden.

## Steuerung

- Tippen/Klicken auf den Boden: Figur geht zum Ziel.
- WASD / Pfeiltasten: direkte Bewegung.
- Rechte Maustaste ziehen: Kamera umsehen.
- Auf Touch-Geräten die rechte Bildschirmhälfte ziehen: Kamera umsehen.
- Mausrad: Kameraabstand.
- Abendlicht: Morgen-/Abendstimmung wechseln.
- Kamera zentrieren: Standardperspektive wiederherstellen.

## Technische Grenzen

- Three.js wird für diesen isolierten Prototyp über eine feste CDN-Version geladen.
- Gelände, Bäume, Bach, Weg, Haus und Figur sind prozedurale Platzhalter.
- Noch keine Weltdatei, kein Speichern, keine Kollisionen, kein Chunk-Streaming und keine NPC-Logik.
- Vor einer Integration müssen echte iPhone-Tests und eine lokale Asset-Pipeline folgen.

Siehe auch: ../../docs/WORLD-ENGINE-ARCHITEKTUR.md
