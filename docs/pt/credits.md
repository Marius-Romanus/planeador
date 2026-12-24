<!-- Este archivo lo escribe flight-world (paginas/, npm run paginas): los cambios hechos aquí se pierden -->

<p align="center">
  <a href="../../README.pt.md"><b>← Planeador</b></a>
</p>

<p align="center">
  <a href="aircraft.md">Os aparelhos</a> ·
  <a href="launch.md">Como se descola</a> ·
  <a href="flying.md">Como se voa</a> ·
  <a href="controls.md">Comandos</a> ·
  <a href="world.md">O mundo</a> ·
  <a href="weather.md">O tempo</a> ·
  <a href="vr.md">Realidade virtual</a> ·
  <a href="multiplayer.md">Voar com amigos</a> ·
  <a href="install.md">Instalar</a> ·
  <b>Créditos</b>
</p>

<p align="center">
  <a href="../es/credits.md"><b>Español</b></a> · <a href="../en/credits.md"><b>English</b></a> · <b>Português</b> · <a href="../it/credits.md"><b>Italiano</b></a> · <a href="../fr/credits.md"><b>Français</b></a> · <a href="../de/credits.md"><b>Deutsch</b></a>
</p>

# Créditos

Criado por **Mario** · blogue e outros projetos em [creativecode.es](https://creativecode.es/) · se gostas,
[paga-me um café no Ko-fi](https://ko-fi.com/mario_creativecode) ☕

## Mapas e dados

- **Fotos aéreas**: PNOA © Instituto Geográfico Nacional ([scne.es](https://www.scne.es)), IGN France, swisstopo,
  USGS, USDA, GSI Japan e os outros organismos nacionais e regionais que as publicam (a lista completa, com as
  licenças, em *Créditos*, dentro do jogo); onde não chegam, Esri World Imagery.
- **Relevo**: [Mapterhorn](https://mapterhorn.com/attribution), que reúne os modelos abertos de cada país, e
  Copernicus DEM. Google Photorealistic 3D Tiles © Google.
- **Edifícios, formas dos telhados, água, pontes, obstáculos, teleféricos, florestas e as ruas, vias e portos do
  trânsito** © contribuidores do OpenStreetMap (ODbL), mosaicos do [OpenFreeMap](https://openfreemap.org) /
  OpenMapTiles. As formas dos telhados fora de Espanha e os edifícios vistos por satélite (Microsoft e Google)
  chegam através do [Overture Maps](https://overturemaps.org).
- **Edifícios dos registos oficiais**: © [Dirección General del Catastro](https://www.catastro.hacienda.gob.es)
  (dados INSPIRE), BD TOPO® © IGN France, © swisstopo, ACT Luxemburgo, © 3DBAG, ETAK Estónia, RÚIAN © ČÚZK,
  Stadt Wien, PLATEAU (Japão) e Lands Department de Hong Kong.
- **Alturas**: WSF3D © DLR e GHS-BUILT-H © União Europeia, JRC (CC BY 4.0) · [EUBUCCO](https://eubucco.com) v0.2
  (ODbL).
- **Tipo de solo e de floresta**: © ESA WorldCover 2021 e Copernicus Global Land Service (CC BY 4.0).
- **Linhas elétricas** © contribuidores do OpenStreetMap (ODbL): em Espanha, a partir dos extratos da
  [Geofabrik](https://download.geofabrik.de); fora, mosaicos do [Open Infrastructure Map](https://openinframap.org).
- **Tipo das pontes** (suspensa, atirantada, em arco, de treliça): [Wikidata](https://www.wikidata.org) (CC0).
- **Mapa-múndi**: aeródromos do [OurAirports](https://ourairports.com/data/) (domínio público), pistas, encostas de
  voo livre e pesquisa de locais © contribuidores do OpenStreetMap (OpenFreeMap e
  [Nominatim](https://nominatim.openstreetmap.org)) e [GeoNames](https://www.geonames.org) (CC BY 4.0).
- **Tempo real**: dados meteorológicos de [Open-Meteo.com](https://open-meteo.com/)
  ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

## Vozes da rádio

Modelos do [Piper](https://huggingface.co/rhasspy/piper-voices), com o [ONNX Runtime Web](https://onnxruntime.ai):

- `es_ES-sharvard` (corpus Sharvard, [Universidade de Edimburgo](https://datashare.ed.ac.uk/handle/10283/574), CC BY 3.0)
- `en_US-libritts_r` ([LibriTTS-R](https://www.openslr.org/141/), CC BY 4.0)
- `pt_PT-tugão` ([NabuCasa](https://github.com/NabuCasa/voice-datasets), CC0)
- `it_IT-paola` ([Paola Persico](https://huggingface.co/datasets/paolapersico1/Voice-Dataset-Italian), CC0)
- `fr_FR-mls` e `de_DE-mls` ([Multilingual LibriSpeech](https://www.openslr.org/94/), CC BY 4.0)

## Programas

[3d-tiles-renderer](https://github.com/NASA-AMMOS/3DTilesRendererJS) (NASA-AMMOS),
[three-geospatial](https://github.com/takram-design-engineering/three-geospatial) (takram) para a atmosfera e as
nuvens, [Three.js](https://threejs.org), [Rapier](https://rapier.rs), [Tauri](https://tauri.app),
[straight-skeleton](https://github.com/StrandedKitty/straight-skeleton) (vHawk, MIT) para os telhados e
[fflate](https://github.com/101arrowz/fflate) para descomprimir os dados do Catastro.

## Os aparelhos

- **Os modelos 3D** estão desenhados sobre fotos e três vistas da
  [Wikimedia Commons](https://commons.wikimedia.org) e dos seus fabricantes. A física vem dos manuais de voo, das
  fichas de dados de tipo da EASA, da LBA, da FAA e da autoridade checa, dos folhetos dos fabricantes e das
  polares do [XCSoar](https://xcsoar.org).
- **Schleicher ASK 21**: manual de voo e de manutenção, ficha de dados EASA.A.221 e Nota Técnica 4b da
  Schleicher.
- **Schleicher ASW 20**: ficha de dados da LBA (314), manuais e o ensaio em voo de R. H. Johnson (*Soaring*, maio
  de 1978), com as suas polares para cada flap e o efeito dos mosquitos (*Technical Soaring*, 1977).
- **Schempp-Hirth Duo Discus**: polar medida pela Idaflieg e pelo DLR em 1994.
- **SG 38**: manual de voo da réplica D-7038 da BWLV, com os desenhos de 1938.
- **Perlan 2**: dados do Projeto Perlan e D. Johnson, «The Perlan 2 Glider» (*Soaring*, maio de 2019).
- **AK-X**: dados publicados pela Akaflieg Karlsruhe.
- **Discus-2c FES**: manuais da LZ design, o fabricante do seu motor.

Onde um fabricante não publica um número, é uma estimativa a partir de aparelhos parecidos.

## A física do voo à vela

- **Guincho**: lei de tensão e alturas de largada da tese de C. Santel (RWTH Aachen, 2008).
- **Elásticos**: *Glider Flying Handbook* da FAA.
- **Térmicas**: modelo de M. J. Allen (NASA Dryden, AIAA 2006-1510), com as medições de Lenschow e Stephens (1980).
- **Nota da aterragem**: manual do instrutor da BGA.
- **Escola em Ocaña**: Guia VFR da ENAIRE e procedimentos locais de voo do aeródromo.
