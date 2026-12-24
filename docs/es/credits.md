<!-- Este archivo lo escribe flight-world (paginas/, npm run paginas): los cambios hechos aquí se pierden -->

<p align="center">
  <a href="../../README.md"><b>← Planeador</b></a>
</p>

<p align="center">
  <a href="aircraft.md">Los aparatos</a> ·
  <a href="launch.md">Cómo se despega</a> ·
  <a href="flying.md">Cómo se vuela</a> ·
  <a href="controls.md">Mandos</a> ·
  <a href="world.md">El mundo</a> ·
  <a href="weather.md">El tiempo</a> ·
  <a href="vr.md">Realidad virtual</a> ·
  <a href="multiplayer.md">Volar con amigos</a> ·
  <a href="install.md">Instalar</a> ·
  <b>Créditos</b>
</p>

<p align="center">
  <b>Español</b> · <a href="../en/credits.md"><b>English</b></a> · <a href="../pt/credits.md"><b>Português</b></a> · <a href="../it/credits.md"><b>Italiano</b></a> · <a href="../fr/credits.md"><b>Français</b></a> · <a href="../de/credits.md"><b>Deutsch</b></a>
</p>

# Créditos

Creado por **Mario** · blog y otros proyectos en [creativecode.es](https://creativecode.es/) · si te gusta,
[invítame a un café en Ko-fi](https://ko-fi.com/mario_creativecode) ☕

## Mapas y datos

- **Fotos aéreas**: PNOA © Instituto Geográfico Nacional ([scne.es](https://www.scne.es)), IGN France, swisstopo, USGS,
  USDA, GSI Japan y los demás organismos nacionales y regionales que las publican (la lista completa, con sus licencias,
  en *Créditos*, dentro del juego); donde no llegan, Esri World Imagery.
- **Relieve**: [Mapterhorn](https://mapterhorn.com/attribution), que reúne los modelos abiertos de cada país, y
  Copernicus DEM. Google Photorealistic 3D Tiles © Google.
- **Edificios, formas de tejado, agua, puentes, obstáculos, teleféricos, bosques y las calles, vías y puertos del
  tráfico** © colaboradores de OpenStreetMap (ODbL), teselas de [OpenFreeMap](https://openfreemap.org) / OpenMapTiles.
  Las formas de tejado de fuera de España y los edificios vistos por satélite (Microsoft y Google) llegan a través de
  [Overture Maps](https://overturemaps.org).
- **Edificios de los registros oficiales**: © [Dirección General del Catastro](https://www.catastro.hacienda.gob.es)
  (datos INSPIRE), BD TOPO® © IGN France, © swisstopo, ACT Luxemburgo, © 3DBAG, ETAK Estonia, RÚIAN © ČÚZK, Stadt Wien,
  PLATEAU (Japón) y Lands Department de Hong Kong.
- **Alturas**: WSF3D © DLR y GHS-BUILT-H © Unión Europea, JRC (CC BY 4.0) · [EUBUCCO](https://eubucco.com) v0.2 (ODbL).
- **Tipo de suelo y de bosque**: © ESA WorldCover 2021 y Copernicus Global Land Service (CC BY 4.0).
- **Tendidos eléctricos** © colaboradores de OpenStreetMap (ODbL): en España, del volcado de
  [Geofabrik](https://download.geofabrik.de); fuera, teselas de [Open Infrastructure Map](https://openinframap.org).
- **Tipo de los puentes** (colgante, atirantado, arco, celosía): [Wikidata](https://www.wikidata.org) (CC0).
- **Mapa del mundo**: aeródromos de [OurAirports](https://ourairports.com/data/) (dominio público), pistas, laderas de
  vuelo libre y búsqueda de lugares © colaboradores de OpenStreetMap (OpenFreeMap y
  [Nominatim](https://nominatim.openstreetmap.org)) y [GeoNames](https://www.geonames.org) (CC BY 4.0).
- **Tiempo real**: datos meteorológicos de [Open-Meteo.com](https://open-meteo.com/)
  ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es)).

## Voces de la radio

Modelos de [Piper](https://huggingface.co/rhasspy/piper-voices), con [ONNX Runtime Web](https://onnxruntime.ai):

- `es_ES-sharvard` (corpus Sharvard, [Universidad de Edimburgo](https://datashare.ed.ac.uk/handle/10283/574), CC BY 3.0)
- `en_US-libritts_r` ([LibriTTS-R](https://www.openslr.org/141/), CC BY 4.0)
- `pt_PT-tugão` ([NabuCasa](https://github.com/NabuCasa/voice-datasets), CC0)
- `it_IT-paola` ([Paola Persico](https://huggingface.co/datasets/paolapersico1/Voice-Dataset-Italian), CC0)
- `fr_FR-mls` y `de_DE-mls` ([Multilingual LibriSpeech](https://www.openslr.org/94/), CC BY 4.0)

## Programas

[3d-tiles-renderer](https://github.com/NASA-AMMOS/3DTilesRendererJS) (NASA-AMMOS),
[three-geospatial](https://github.com/takram-design-engineering/three-geospatial) (takram) para la atmósfera y las
nubes, [Three.js](https://threejs.org), [Rapier](https://rapier.rs), [Tauri](https://tauri.app),
[straight-skeleton](https://github.com/StrandedKitty/straight-skeleton) (vHawk, MIT) para los tejados y
[fflate](https://github.com/101arrowz/fflate) para descomprimir los datos del Catastro.

## Los aparatos

- **Los modelos 3D** están calcados sobre fotos y tres vistas de [Wikimedia Commons](https://commons.wikimedia.org) y de
  sus fabricantes. La física sale de los manuales de vuelo, las hojas de datos de tipo de EASA, la LBA, la FAA y la
  autoridad checa, los folletos de los fabricantes y las polares de [XCSoar](https://xcsoar.org).
- **Schleicher ASK 21**: manual de vuelo y de mantenimiento, hoja de datos EASA.A.221 y Nota Técnica 4b de Schleicher.
- **Schleicher ASW 20**: hoja de datos de la LBA (314), manuales y el ensayo en vuelo de R. H. Johnson (*Soaring*, mayo de
  1978), con sus polares para cada flap y el efecto de los mosquitos (*Technical Soaring*, 1977).
- **Schempp-Hirth Duo Discus**: polar medida por Idaflieg y el DLR en 1994.
- **SG 38**: manual de vuelo de la réplica D-7038 del BWLV, con los planos de 1938.
- **Perlan 2**: datos del Proyecto Perlan y D. Johnson, «The Perlan 2 Glider» (*Soaring*, mayo de 2019).
- **AK-X**: datos publicados por la Akaflieg Karlsruhe.
- **Discus-2c FES**: manuales de LZ design, el fabricante de su motor.

Donde un fabricante no publica una cifra, es una estimación a partir de aparatos parecidos.

## La física del vuelo a vela

- **Torno**: ley de tensión y alturas de suelta de la tesis de C. Santel (RWTH Aachen, 2008).
- **Gomas**: *Glider Flying Handbook* de la FAA.
- **Térmicas**: modelo de M. J. Allen (NASA Dryden, AIAA 2006-1510), con las medidas de Lenschow y Stephens (1980).
- **Nota de la toma**: manual del instructor de la BGA.
- **Escuela en Ocaña**: Guía VFR de ENAIRE y procedimientos locales de vuelo del aeródromo.
