<!-- Este archivo lo escribe flight-world (paginas/, npm run paginas): los cambios hechos aquí se pierden -->

<p align="center">
  <a href="../../README.md#english"><b>← Planeador</b></a>
</p>

<p align="center">
  <a href="aircraft.md">The aircraft</a> ·
  <a href="launch.md">Launching</a> ·
  <a href="flying.md">How to fly</a> ·
  <a href="controls.md">Controls</a> ·
  <a href="world.md">The world</a> ·
  <a href="weather.md">The weather</a> ·
  <a href="vr.md">Virtual reality</a> ·
  <a href="multiplayer.md">Fly with friends</a> ·
  <a href="install.md">Install</a> ·
  <b>Credits</b>
</p>

<p align="center">
  <a href="../es/credits.md"><b>Español</b></a> · <b>English</b> · <a href="../pt/credits.md"><b>Português</b></a> · <a href="../it/credits.md"><b>Italiano</b></a> · <a href="../fr/credits.md"><b>Français</b></a> · <a href="../de/credits.md"><b>Deutsch</b></a>
</p>

# Credits

Created by **Mario** · blog and other projects at [creativecode.es](https://creativecode.es/) · if you like it,
[buy me a coffee on Ko-fi](https://ko-fi.com/mario_creativecode) ☕

## Maps and data

- **Aerial photos**: PNOA © Instituto Geográfico Nacional ([scne.es](https://www.scne.es)), IGN France, swisstopo,
  USGS, USDA, GSI Japan and the other national and regional bodies that publish them (the full list, with
  licences, is under *Credits* in the game); beyond them, Esri World Imagery.
- **Terrain**: [Mapterhorn](https://mapterhorn.com/attribution), which brings together each country's open models,
  and Copernicus DEM. Google Photorealistic 3D Tiles © Google.
- **Buildings, roof shapes, water, bridges, obstacles, cable cars, forests and the streets, tracks and harbours
  of the traffic** © OpenStreetMap contributors (ODbL), tiles by [OpenFreeMap](https://openfreemap.org) /
  OpenMapTiles. Roof shapes outside Spain and the buildings seen by satellite (Microsoft and Google) come via
  [Overture Maps](https://overturemaps.org).
- **Buildings from official registries**: © [Dirección General del Catastro](https://www.catastro.hacienda.gob.es)
  (INSPIRE data), BD TOPO® © IGN France, © swisstopo, ACT Luxembourg, © 3DBAG, ETAK Estonia, RÚIAN © ČÚZK, Stadt
  Wien, PLATEAU (Japan) and the Hong Kong Lands Department.
- **Heights**: WSF3D © DLR and GHS-BUILT-H © European Union, JRC (CC BY 4.0) · [EUBUCCO](https://eubucco.com)
  v0.2 (ODbL).
- **Land cover and forest type**: © ESA WorldCover 2021 and Copernicus Global Land Service (CC BY 4.0).
- **Power lines** © OpenStreetMap contributors (ODbL): in Spain, from the
  [Geofabrik](https://download.geofabrik.de) extracts; elsewhere, tiles by
  [Open Infrastructure Map](https://openinframap.org).
- **Bridge types** (suspension, cable-stayed, arch, truss): [Wikidata](https://www.wikidata.org) (CC0).
- **World map**: airfields from [OurAirports](https://ourairports.com/data/) (public domain), runways, free-flight hill
  sites and place search © OpenStreetMap contributors (OpenFreeMap and
  [Nominatim](https://nominatim.openstreetmap.org)) and [GeoNames](https://www.geonames.org) (CC BY 4.0).
- **Live weather**: weather data by [Open-Meteo.com](https://open-meteo.com/)
  ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

## Radio voices

[Piper](https://huggingface.co/rhasspy/piper-voices) models, run with [ONNX Runtime Web](https://onnxruntime.ai):

- `es_ES-sharvard` (Sharvard corpus, [University of Edinburgh](https://datashare.ed.ac.uk/handle/10283/574),
  CC BY 3.0)
- `en_US-libritts_r` ([LibriTTS-R](https://www.openslr.org/141/), CC BY 4.0)
- `pt_PT-tugão` ([NabuCasa](https://github.com/NabuCasa/voice-datasets), CC0)
- `it_IT-paola` ([Paola Persico](https://huggingface.co/datasets/paolapersico1/Voice-Dataset-Italian), CC0)
- `fr_FR-mls` and `de_DE-mls` ([Multilingual LibriSpeech](https://www.openslr.org/94/), CC BY 4.0)

## Software

[3d-tiles-renderer](https://github.com/NASA-AMMOS/3DTilesRendererJS) (NASA-AMMOS),
[three-geospatial](https://github.com/takram-design-engineering/three-geospatial) (takram) for the atmosphere
and clouds, [Three.js](https://threejs.org), [Rapier](https://rapier.rs), [Tauri](https://tauri.app),
[straight-skeleton](https://github.com/StrandedKitty/straight-skeleton) (vHawk, MIT) for the roofs and
[fflate](https://github.com/101arrowz/fflate) to unpack the Catastro data.

## The aircraft

- **The 3D models** are traced on photos and three-view drawings from
  [Wikimedia Commons](https://commons.wikimedia.org) and from their makers. The physics comes from flight manuals,
  type certificate data sheets from EASA, the LBA, the FAA and the Czech authority, makers' brochures and the
  [XCSoar](https://xcsoar.org) polars.
- **Schleicher ASK 21**: flight and maintenance manuals, EASA type certificate data sheet (A.221) and Schleicher
  Technical Note 4b.
- **Schleicher ASW 20**: LBA type data sheet (314), manuals and R. H. Johnson's flight test (*Soaring*, May 1978),
  with its polars for each flap setting and the effect of bugs (*Technical Soaring*, 1977).
- **Schempp-Hirth Duo Discus**: polar measured by Idaflieg and the DLR in 1994.
- **SG 38**: flight manual of the BWLV's replica D-7038, with the 1938 drawings.
- **Perlan 2**: data from the Perlan Project and D. Johnson, “The Perlan 2 Glider” (*Soaring*, May 2019).
- **AK-X**: data published by Akaflieg Karlsruhe.
- **Discus-2c FES**: manuals from LZ design, the maker of its motor.

Where a maker does not publish a figure, it is an estimate from similar aircraft.

## The physics of soaring

- **Winch**: tension law and release heights from C. Santel's thesis (RWTH Aachen, 2008).
- **Bungee**: the FAA's *Glider Flying Handbook*.
- **Thermals**: M. J. Allen's model (NASA Dryden, AIAA 2006-1510), with Lenschow and Stephens' measurements (1980).
- **Landing grade**: the BGA instructor manual.
- **School at Ocaña**: ENAIRE's VFR guide and the airfield's local flying procedures.
