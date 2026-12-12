# Dragoncore World Engine 0.1 – Architektur

## Verbindliche Produktentscheidungen

- **Bildsprache:** painterly Fantasy – warme, gebrochene Naturfarben, weiche Lichtstimmung, handgemalte Materialanmutung, keine sterile Low-Poly-Spielzeugoptik.
- **Kamera:** Third Person als Standard. Die Kamera folgt der Figur weich; freie Umschau bleibt möglich.
- **Weltaufbau:** Hybrid – eine große, logisch zusammenhängende Welt aus streamingfähigen Regionen/Chunks; wichtige Orte werden als handgestaltete Detailgebiete ausgearbeitet.
- **Geräte:** iPhone zuerst mitdenken, danach Tablet und Laptop. Touch und Maus/Tastatur sind gleichwertige Eingabekanäle.

## 1. Architekturprinzip

Die World Engine wird als eigenständige Laufzeit neben der vorhandenen Weltkarte entwickelt. Sie liest und schreibt gemeinsame Welt-IDs, ersetzt aber weder den Kartenrenderer noch das bestehende Kartendokument.

~~~text
Dragoncore World Data
  ├─ WorldDocument / Region / Biome
  ├─ Terrain patches + height data
  ├─ Paths, rivers, points of interest
  ├─ Placed objects (building, tree cluster, prop)
  └─ Entry links (placeId, entryId)
           │
           ▼
World Runtime
  ├─ SceneHost (Three.js renderer, resize, lifecycle)
  ├─ RegionStreamer (load/unload chunks, LOD)
  ├─ TerrainSystem (height, material, collision query)
  ├─ NatureSystem (instancing, density masks, wind)
  ├─ WaterSystem (river/lake surfaces, banks)
  ├─ AtmosphereSystem (sky, fog, sun, weather, time)
  ├─ ArchitectureSystem (GLB assets, anchors, interiors later)
  ├─ CharacterSystem (third-person controller, NPC later)
  ├─ CameraSystem (follow, orbit, collision, touch)
  └─ InteractionSystem (raycast, select, inspect, use)
           │
           ▼
Persistence + App Bridge
  ├─ IndexedDB (large world data and asset blobs)
  ├─ Existing Studio entry graph (entryId/placeId)
  └─ Existing map document (coordinate/region references)
~~~

## 2. Technologiewahl

### Erste Ausbaustufe
- Three.js als Renderer und Szenengraph.
- React bleibt die äußere Anwendung und steuert Lebenszyklus, Menüs und Weltzustand.
- React Three Fiber wird erst dann eingeführt, wenn die Runtime in eine bestehende React-Ansicht integriert wird. Für den ersten isolierten Technikversuch bleibt Three.js direkt, damit Renderer, Kamera und Performance ohne zusätzliche Abstraktion messbar sind.
- GLB/glTF als Laufzeitformat für Blender-Modelle.
- Web Workers für Terrain-Generierung, Scatter-Platzierung und spätere Navigation.
- IndexedDB/Dexie für Weltdateien und Asset-Blobs; keine großen JSON-/Base64-Bilder in localStorage.
- WebGL2 als verlässlicher Startpfad. WebGPU bleibt ein optionaler späterer Rendererpfad, kein Architekturzwang.

### Warum kein sofortiges Full-Game-Framework?
Die Engine soll auch für den Artbook-/Weltbau-Workflow nutzbar bleiben. Wir brauchen kontrollierbare Welt-Daten, eigene Malrichtung und eine enge Verbindung zur bestehenden Weltkarte – nicht zuerst ein fertiges Spielregelsystem.

## 3. Weltmodell (Vorschlag)

Alle Koordinaten liegen in Weltmetern. Region-IDs und Entry-IDs bleiben stabil.

~~~ts
type WorldId = string;
type RegionId = string;
type EntryId = string;

interface WorldDocument {
  id: WorldId;
  version: 1;
  seed: number;
  styleId: 'dragoncore-painterly';
  regionSize: 128; // Meter pro Region
  regions: RegionRef[];
}

interface RegionRef {
  id: RegionId;
  grid: [number, number];
  biomeId: string;
  dataKey: string; // IndexedDB-Schlüssel für Regiondaten
}

interface RegionData {
  id: RegionId;
  heightField: Float32Array;
  materialWeights: Uint8Array;
  paths: PathData[];
  water: WaterData[];
  placements: WorldPlacement[];
}

interface WorldPlacement {
  id: string;
  kind: 'building' | 'tree-cluster' | 'rock' | 'prop';
  position: [number, number, number];
  rotationY: number;
  scale: number;
  seed: number;
  entryId?: EntryId;
}
~~~

Die genaue Feldstruktur wird erst beim Anschluss an das existierende Kartendokument finalisiert. Keine zweite, konkurrierende Wahrheit für Orte oder Gebäude: Ein Ort erhält eine stabile ID und kann auf Karte, Buchseite und in der 3D-Welt referenziert werden.

## 4. Hybrid-Welt und Streaming

- Weltkoordinaten werden in 128-m-Regionen eingeteilt (Startwert, später messen).
- Aktive Region: volle Geometrie, nahe Vegetation, Interaktionen.
- Nachbarregionen: vereinfachtes Terrain und reduzierte Vegetation.
- Ferne Regionen: vereinfachte Silhouette / Himmelskulisse.
- Regiondaten werden deterministisch aus Seed plus Region-ID generiert, soweit sie nicht handgebaut sind.
- Handgebaute POIs überschreiben prozedurale Vorschläge, nicht umgekehrt.
- Ein Ring aus Nachbarregionen wird vorgeladen; alte Regionen werden erst nach sicherem Verlassen freigegeben.

## 5. Painterly Rendering-Regeln

- Farbpalette statt Fotorealismus: Salbeigrün, Moos, warmes Steinbeige, gedämpftes Türkis, cremefarbene Lichtakzente.
- Formen mit leichter Unregelmäßigkeit; keine perfekt gleichmäßigen Baumreihen.
- Materialvariation über Vertex Colors, wenige handgemalte Texturen und gezielte Decals.
- Weiches Key Light, kühleres Fülllicht, dezente Fog-Fade in der Ferne.
- Schatten nur in der Nahzone; kein teures Vollwelt-Postprocessing auf Mobilgeräten.
- Wasser mit ruhiger Bewegung und zurückhaltenden Highlights.
- Bewegung ist subtil: Blätter, Gras, Wasser und Wolken – keine dauernde visuelle Unruhe.

## 6. Third-Person-Steuerung

- Figur bewegt sich relativ zur Kamerarichtung.
- Desktop: WASD/Pfeiltasten; Mausdrag für Umschau; Mausrad für Abstand.
- Touch: linker virtueller Bewegungsbereich; rechter Bereich für Kamera; optional Tap-to-move als barrierearme Alternative.
- Kamera folgt mit Dämpfung und hält einen festen Blickpunkt leicht oberhalb der Figur.
- Terrain-Höhe und Kollisionsabfrage kommen aus demselben HeightField wie die Darstellung.
- Spätere Kollisionen: Terrain, Gebäude, große Felsen; kleine Vegetation bleibt nicht blockierend.

## 7. Performance-Budgets (vorläufige Ziele, keine gemessenen Zusagen)

| Bereich | Ziel |
|---|---:|
| Renderauflösung | max. 1.5 × devicePixelRatio auf Mobilgeräten |
| Nahbereich | 1 aktive Detailregion plus Nachbarring |
| Vegetation | InstancedMesh / LOD statt Einzel-Drawcalls |
| Schatten | begrenzter Radius und begrenzte Auflösung |
| Animation | nur sichtbare/nahe Objekte vollständig animieren |
| Framezeit | Ziel < 33 ms auf unterstützten Mobilgeräten |
| Speicher | Regiondaten bei Bedarf laden und entladen |

Messen auf echtem iPhone ist Pflicht. Desktop-Erfolg ist kein Nachweis für mobile Tauglichkeit.

## 8. Prototyp 0.1 – Umfang

Enthalten:
- Eine kleine, handgestaltete Waldlichtung als zusammenhängendes Terrain.
- Third-Person-Figur mit weicher Follow-Kamera.
- Umschau und Zoom.
- Tap-/Klick-Bewegungsziel plus WASD.
- Painterly Farbgebung, Bäume, Felsen, Bach, Weg und ein kleines Gebäude.
- Umschaltbares Morgen-/Abendlicht.
- Responsive Darstellung und reduzierte Renderauflösung.

Bewusst noch nicht enthalten:
- Speichern/Editor, NPC-KI, Kampf, Quests, Inventar.
- Unendliches Streaming, vollständige Biome, prozedurale Dörfer.
- Finale Art-Assets oder produktionsreife Shader.

## 9. Nächste technische Schritte

1. Prototyp 0.1 auf iPhone, Tablet und Laptop prüfen (Touch, Kamera, Framerate, Wärme).
2. Terrain-Höhenfeld und Regionskoordinaten als unabhängiges Modul herauslösen.
3. GLB-Pipeline aus Blender mit Maßstab, Pivot, Material- und LOD-Regeln definieren.
4. Scatter-/Vegetationssystem mit Instancing und Dichtekarten ergänzen.
5. Karten-IDs und Eintrags-IDs mit der vorhandenen Weltkarte verbinden.
6. Erst danach Region-Streaming und Speichern in IndexedDB integrieren.

## 10. Schutz der bestehenden Arbeit

Die bestehende React-/TypeScript-Studio-App, Weltkarte, Stättenwerk-Prototypen und offenen PRs bleiben unangetastet. Dieser Prototyp ist ein separater, statischer Technikversuch unter **studio/public/world-engine/**. Eine spätere Integration erfolgt über einen eigenen Runtime-Einstieg und gemeinsame stabile IDs, nicht durch Ersetzen des bestehenden Kartenmodells.
