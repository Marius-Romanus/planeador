<a name="espanol"></a>

<p align="center">
  <img src="docs/img/cabecera.png" alt="Planeador · Vuela un planeador sobre el mundo real" />
</p>

<p align="center">
  <b>Español</b> · <a href="#english"><b>English</b></a> · <a href="README.pt.md"><b>Português</b></a> · <a href="README.it.md"><b>Italiano</b></a> · <a href="README.fr.md"><b>Français</b></a> · <a href="README.de.md"><b>Deutsch</b></a>
</p>

<p align="center">
  <b>En desarrollo.</b> Todavía no hay versión para descargar: será gratis, para Windows y Linux, y se
  actualizará sola, como <a href="https://github.com/Marius-Romanus/autogiro">Autogiro</a>.
</p>

<p align="center">
  Hecho con ❤️ por <a href="https://creativecode.es/"><b>Mario</b></a> · más proyectos en
  <a href="https://creativecode.es/"><b>creativecode.es</b></a> ·
  <a href="https://ko-fi.com/mario_creativecode">☕ invítame a un café</a>
</p>

---

Un simulador de vuelo a vela para quien quiera saber cómo se vuela un planeador de verdad. Sube con el
torno o detrás de la avioneta, busca las térmicas bajo los cúmulos, vira dentro de ellas para ganar altura
y vuelve al campo sin motor, con la senda en los aerofrenos. Es de la misma familia que
[Autogiro](https://github.com/Marius-Romanus/autogiro): comparte con él el planeta en 3D, el tiempo, el
tráfico y el multijugador, y los dos juegos se ven entre sí en los aeródromos.

- **Física de planeador.** El ala se calcula por franjas, cada una con su velocidad y su ángulo de
  ataque: de ahí salen solas la guiñada adversa, la pérdida que empieza por un tramo del ala y la flotada
  cerca del suelo. Las prestaciones se han contrastado con el manual de vuelo y la hoja de datos de EASA
  del ASK 21: fineza 34 a unos 90 km/h, pérdida entre 65 y 74 km/h según el peso y una caída mínima de
  0,65 m/s.
- **Torno o remolque.** Lo eliges en el menú. El torno, al otro extremo de la pista, recoge el cable y te
  sube como a una cometa: con 1000 m de cable se suelta a unos 400 m, como en los ensayos de la RWTH de
  Aquisgrán. La remolcadora, una Robin DR400, te lleva a la altura que pidas y mueve las alas para que
  sueltes. El cable y la cuerda tienen su fusible: si tiras demasiado, se rompen.
- **Térmicas de verdad.** De día y con sol salen burbujas de aire caliente, más fuertes en verano y
  sobre los campos secos, ninguna sobre el agua ni de noche. Derivan con el viento y la base de los cúmulos
  sale del punto de rocío. Con 17 m de envergadura, en el borde de una térmica un ala
  sube más que la otra: el planeador te dice de qué lado está. El **variómetro acústico** pita al subir,
  más agudo cuanto más sube, para virar mirando fuera.
- **Escuela de vuelo a vela.** En el menú, la pestaña «Escuela» trae nueve ejercicios del curso de piloto
  de planeador (licencia SPL), en su orden: vuelo recto con el hilo centrado, virajes coordinados,
  pérdida, lanzamiento con torno, remolque, rotura del cable, circuito y toma, toma en el punto con
  aerofrenos y la primera térmica. Se vuelan en Ocaña (LEOC), el campo de la escuela nacional de vuelo sin
  motor, con su circuito de veleros al sur de la pista, o en la pista que elijas en el mapa. Al acabar, el
  instructor te dice si apruebas y qué corregir.
- **Nota de cada toma.** También en vuelo libre, con lo que miraría un instructor de vuelo a vela: si
  has tocado con las dos ruedas a la vez y el planeador aguantado, a cuánta velocidad respecto a la de
  pérdida, con las alas niveladas, con qué velocidad vertical, la deriva y dónde. Nota de 0 a 10 y un
  consejo para la siguiente.
- **El mundo real.** En toda España vuelas sobre la ortofoto del PNOA y el relieve de 5 m del IGN, con
  los edificios de OpenStreetMap y del Catastro con sus tejados, y los árboles sacados de la propia foto.
  En todo el planeta hay mar, lagos y ríos, montañas para volar en ladera, puentes y tendidos eléctricos
  en 3D.
- **Cielo de verdad.** Atmósfera física, nubes volumétricas con su sombra, la hora y la fecha que
  quieras, viento y turbulencia, temperatura y presión, visibilidad, lluvia, niebla y nieve. El botón
  **«Tiempo real»** trae el tiempo de ahora mismo en tu salida. Las laderas de barlovento suben y las de
  sotavento bajan.
- **Sal desde cualquier punto del planeta.** Un globo terráqueo con más de 48 000 aeródromos y todas sus
  pistas, un buscador, y más de 170 sitios emblemáticos para salir en vuelo: el Cervino, los fiordos
  noruegos, el Teide, Ordesa, la Patagonia… Un planeador sale en vuelo a 700 m sobre el suelo.
- **Con amigos.** Crea una sala, pasa el código y volad juntos hasta 8 pilotos, con chat y radio de voz;
  también con los que vuelan autogiros.
- **Repetición del vuelo.** Con `F4` vuelves a ver los últimos 20 minutos desde cualquier cámara, y te
  llevas la traza en **GPX** o en **KML** para verla en Google Earth.
- **Accidentes con su porqué.** Si te pasas de la velocidad máxima las alas entran en bataneo y se
  rompen; si recoges de golpe a mucha velocidad, el ala cede; si una punta toca el suelo, el planeador
  hace el caballito. El parte te dice qué ha pasado.
- **Teclado, ratón, mando o joystick/HOTAS**, todo configurable en *Menú › Mandos*. Con teclado, la ayuda
  al pilotaje lleva el hilo de lana centrado y calma el cabeceo; se puede quitar.

<table>
  <tr>
    <td width="50%"><img src="docs/img/torno.jpg" alt="ASK 21 subiendo con el torno en Ocaña" /></td>
    <td width="50%"><img src="docs/img/remolque.jpg" alt="ASK 21 remolcado por una Robin DR400" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Lanzamiento con torno en Ocaña: el cable va hasta el torno, al final de la pista</sub></td>
    <td align="center"><sub>Remolcado por la DR400, justo por encima de su estela</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/img/termica.jpg" alt="ASK 21 virando sobre la sierra de Gredos" /></td>
    <td width="50%"><img src="docs/img/cervino.jpg" alt="ASK 21 junto al Cervino" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Virando bajo los cúmulos sobre la sierra de Gredos</sub></td>
    <td align="center"><sub>A 3700 m junto al Cervino, en los Alpes</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/img/instrumentos.jpg" alt="Relojes durante el remolque" /></td>
    <td width="50%"><img src="docs/img/menu.jpg" alt="Menú del juego" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Remolcado a 115 km/h subiendo a 2,3 m/s: anemómetro, altímetro, variómetro y rumbo</sub></td>
    <td align="center"><sub>El menú: torno o remolque, altura de suelta y variómetro acústico</sub></td>
  </tr>
</table>

## Los aparatos

<table>
  <tr>
    <td width="50%"><img src="docs/img/ask21.jpg" alt="Schleicher ASK 21" /></td>
    <td width="50%"></td>
  </tr>
  <tr>
    <td><b>Schleicher ASK 21 (1979)</b> · el biplaza de escuela en tándem de Alexander Schleicher, muy
    extendido en los clubes: 17 m de envergadura, cola en T, fineza 34, aerofrenos en el extradós
    y rueda principal fija. Se lleva solo o con pasajero (600 kg de peso máximo).</td>
    <td></td>
  </tr>
</table>

La remolcadora es una **Robin DR400/180R**, con su modelo 3D, su motor y su vuelo; de momento la lleva el
juego, no se pilota.

## Instalar

Todavía no hay versión para descargar. Cuando la haya, aquí estará el instalador para Windows y Linux,
como el de [Autogiro](https://github.com/Marius-Romanus/autogiro#instalar), y el juego se actualizará solo.

## Tu primer vuelo

Con torno, que es lo más rápido:

1. Comprueba que los **aerofrenos** están dentro (mantén `R` hasta el tope).
2. Pulsa `N`: el ayudante engancha el cable y nivela las alas, y el torno lo tensa.
3. **«¡Fuera!»**: el planeador acelera a 100 km/h en tres o cuatro segundos y despega solo. Palanca casi
   neutra y alas niveladas.
4. Los primeros 50 m, **poco asiento**. Después tira **poco a poco** hasta subir empinado, entre 90 y
   110 km/h (nunca más de 150).
5. Arriba el cable tira del morro hacia abajo: **baja el morro** y suelta con `N`.

Para tomar: vuelve al campo con 200 m de sobra, base y final a **90 km/h** y la senda con los
**aerofrenos** (`F` los saca, `R` los mete). A un metro del suelo, recoge poco a poco y posa la rueda
principal con el morro algo alto. Con `G` tienes la guía paso a paso en pantalla, también para el remolque.

## Cómo se vuela (y por qué es distinto)

- **Sin motor, la altura es tu combustible.** La velocidad se lleva con la palanca: a unos 90 km/h llegas
  más lejos (34 m por cada metro que bajas), a unos 75 caes lo mínimo. Por debajo de 70 estás cerca de la
  pérdida.
- **Las térmicas se buscan y se centran.** Cuando el variómetro pite, vira con 30–45° de alabeo a
  80–85 km/h. El ala que se levanta sola te dice de qué lado está el centro: vira hacia ella. Aprieta el
  viraje donde más sube y ábrelo donde menos.
- **Manos y pies a la vez.** El alerón que baja frena más y el morro se va hacia fuera del viraje: el
  **hilo de lana** de la cúpula te lo dice. Pedal hacia donde apunta el hilo hasta centrarlo.
- **Los aerofrenos son tu gas en la toma.** Sacados del todo, el ASK 21 baja con una senda de 1:5; a
  medias, corriges. El final de su recorrido frena la rueda.
- **El torno tiene sus reglas.** Cerca del suelo no se tira fuerte, porque si el cable se rompe hay que
  bajar el morro enseguida y aterrizar delante. Remolcado, no te subas por encima de la avioneta: le
  levantas la cola.
- **El aire cambia el vuelo.** La temperatura, el QNH y la humedad cambian la densidad del aire: con
  calor y en altura todo va más deprisa respecto al suelo, aunque el anemómetro marque lo mismo. El viento
  entiende el terreno: las laderas de cara al viento suben y las de detrás bajan y zarandean.

## Mandos

| Tecla | Acción |
|---|---|
| `W` `S` / `↑` `↓` | Palanca adelante / atrás. **Se queda donde la dejas**; `Inicio` la centra |
| `A` `D` / `←` `→` | Palanca izquierda / derecha |
| `Q` `E` | Pedales |
| `F` / `R` (mantener) | Sacar / meter los aerofrenos (al final de su recorrido, freno de rueda) |
| `N` | Enganchar el cable o la cuerda en la salida; soltarlo en el aire |
| `Y` `H` | Compensador (morro abajo / arriba) |
| `G` | Guía de pilotaje (torno o remolque, vuelo y toma) |
| `C` / `V` | Cambiar de cámara / mirar atrás |
| Ratón (arrastrar, rueda) | Mirar, zoom |
| `K` | Ratón como palanca |
| `Intro` | Chat (en multijugador) |
| `º` (mantener) | Hablar por la radio (en multijugador) |
| `I` / `F1` / `Esc` / `Retroceso` | Instrumentos / ayuda / menú / reiniciar |
| `F4` | Repetición del vuelo |
| `F11` | Pantalla completa |

**Todas las teclas y los botones del mando se cambian en *Menú › Mandos*.** Con un mando o un HOTAS, la
palanca de gas lleva los aerofrenos (atrás, fuera) si no les das un eje propio.

## Volar con amigos

En el menú, **Multijugador**: escribe tu nombre y pulsa **Crear sala**. Te da un código de 4 letras; tus
amigos lo escriben y pulsan **Unirse**. Quien crea la sala elige el lugar, la hora y el tiempo para todos,
y cada uno su aparato: en la misma sala pueden volar planeadores y autogiros. Todos encontráis las mismas
térmicas en el mismo sitio. Hay chat y radio de voz con el alcance de una radio de verdad. Cómo jugar en
la misma wifi o por Internet: en la [página de Autogiro](https://github.com/Marius-Romanus/autogiro#volar-con-amigos).

## Escenario

El mismo mundo que [Autogiro](https://github.com/Marius-Romanus/autogiro#escenario): en España, la
ortofoto PNOA y el relieve de 5 m del IGN, edificios de OpenStreetMap y del Catastro con sus tejados,
árboles y unos 35 monumentos con su propio modelo 3D; fuera de España, imágenes de satélite de Esri; en
todo el mundo, agua con oleaje y reflejos, puentes, tendidos eléctricos (se choca con ellos), mangas de
viento y tráfico por las calles. Con una clave gratuita de Google, el 3D fotorrealista de Google en
cualquier parte del planeta.

## Créditos

Creado por **Mario** · blog y otros proyectos en [creativecode.es](https://creativecode.es/) ·
si te gusta, [invítame a un café en Ko-fi](https://ko-fi.com/mario_creativecode) ☕

- Ortofoto PNOA y MDT05 © Instituto Geográfico Nacional ([scne.es](https://www.scne.es)), CC BY 4.0 ·
  imágenes Esri World Imagery · relieve global Mapzen / AWS Terrain Tiles · Google Photorealistic 3D Tiles © Google.
- Edificios, formas de tejado, agua, puentes, tendidos eléctricos y las calles, vías y puertos del tráfico
  © colaboradores de OpenStreetMap (ODbL), teselas de [OpenFreeMap](https://openfreemap.org) / OpenMapTiles,
  [Geofabrik](https://download.geofabrik.de) y [Open Infrastructure Map](https://openinframap.org), y
  © [Dirección General del Catastro](https://www.catastro.hacienda.gob.es) (datos INSPIRE de edificios).
  Formas de tejado de fuera de España a través de [Overture Maps](https://overturemaps.org); tipo de los
  puentes de [Wikidata](https://www.wikidata.org) (CC0).
- Mapa del mundo: aeródromos de [OurAirports](https://ourairports.com/data/) (dominio público), pistas y
  búsqueda de lugares © colaboradores de OpenStreetMap (OpenFreeMap y [Nominatim](https://nominatim.openstreetmap.org)).
- Tiempo real: datos meteorológicos de [Open-Meteo.com](https://open-meteo.com/)
  ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es)).
- [3d-tiles-renderer](https://github.com/NASA-AMMOS/3DTilesRendererJS) (NASA-AMMOS),
  [three-geospatial](https://github.com/takram-design-engineering/three-geospatial) (takram) para
  atmósfera y nubes, [Three.js](https://threejs.org), [Rapier](https://rapier.rs), [Tauri](https://tauri.app),
  [straight-skeleton](https://github.com/StrandedKitty/straight-skeleton) (vHawk, MIT) y
  [fflate](https://github.com/101arrowz/fflate). Lista completa en la
  [página de Autogiro](https://github.com/Marius-Romanus/autogiro#créditos).
- Schleicher ASK 21: manual de vuelo y de mantenimiento, hoja de datos de tipo de EASA (A.221), Nota
  Técnica 4b de Schleicher, polar de [XCSoar](https://xcsoar.org) y fotos y tres vistas de
  [Wikimedia Commons](https://commons.wikimedia.org). Nota de la toma según el manual del instructor de
  la BGA.
- Torno: ley de tensión y alturas de suelta de la tesis de C. Santel (RWTH Aachen, 2008).
- Térmicas: modelo de M. J. Allen (NASA Dryden, AIAA 2006-1510), con las medidas de Lenschow y Stephens (1980).
- Robin DR400: fotos y tres vistas de Wikimedia Commons.
- Escuela en Ocaña: Guía VFR de ENAIRE y procedimientos locales de vuelo del aeródromo.

## Licencia

Planeador es gratis para jugar, estudiar y modificar con cualquier fin **no comercial**: uso personal,
aficionados, clubes, escuelas y asociaciones sin ánimo de lucro. **No se permite venderlo ni usarlo para
ganar dinero** (tampoco versiones modificadas) sin permiso del autor. Si lo compartes o publicas una versión
modificada, tiene que ir con la licencia y el aviso de autoría: *Copyright (c) 2026 Mario (creativecode.es)*.
Texto completo en el [LICENSE](https://github.com/Marius-Romanus/flight-world/blob/main/LICENSE) de
flight-world ([PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0)).
Para un uso comercial, escríbeme a través de [creativecode.es](https://creativecode.es/).

El código del juego está en [flight-world](https://github.com/Marius-Romanus/flight-world), junto con el de
los demás juegos de la familia.

---

<a name="english"></a>

<p align="center">
  <img src="docs/img/cabecera-en.png" alt="Planeador · Fly a glider over the real world" />
</p>

<p align="center">
  <a href="#espanol"><b>Español</b></a> · <b>English</b> · <a href="README.pt.md"><b>Português</b></a> · <a href="README.it.md"><b>Italiano</b></a> · <a href="README.fr.md"><b>Français</b></a> · <a href="README.de.md"><b>Deutsch</b></a>
</p>

<p align="center">
  <b>In development.</b> There is no version to download yet: it will be free, for Windows and Linux, and
  it will update itself, like <a href="https://github.com/Marius-Romanus/autogiro">Autogiro</a>.
</p>

<p align="center">
  Made with ❤️ by <a href="https://creativecode.es/"><b>Mario</b></a> · more projects at
  <a href="https://creativecode.es/"><b>creativecode.es</b></a> ·
  <a href="https://ko-fi.com/mario_creativecode">☕ buy me a coffee</a>
</p>

A gliding simulator for anyone who wants to know how a real glider (sailplane) flies. Go up on the winch
or behind the tug, look for thermals under the cumulus, circle in them to climb, and come back to the
field with no engine, flying the approach on the airbrakes. It belongs to the same family as
[Autogiro](https://github.com/Marius-Romanus/autogiro): it shares the 3D planet, the weather, the traffic
and multiplayer with it, and the two games see each other at the airfields.

- **Glider physics.** The wing is computed in strips, each with its own airspeed and angle of attack:
  adverse yaw, a stall that starts on one part of the wing and the float in ground effect all come out by
  themselves. The performance has been checked against the ASK 21 flight manual and its EASA type
  certificate data sheet: a 34:1 glide at about 90 km/h, a stall between 65 and 74 km/h depending on
  weight and a minimum sink of 0.65 m/s.
- **Winch or aerotow.** You choose in the menu. The winch, at the far end of the runway, reels the cable
  in and takes you up like a kite: with 1000 m of cable you release at about 400 m, as in the tests at
  RWTH Aachen. The tug, a Robin DR400, takes you to the height you ask for and rocks its wings for you to
  release. Cable and rope have their weak link: pull too hard and they break.
- **Real thermals.** On sunny days bubbles of warm air rise, stronger in summer and over dry fields, none
  over water or at night. They drift with the wind, and the cumulus base comes from the dew point. With a 17 m span, at the edge of a thermal one wing lifts more than the other: the glider
  tells you which side it is on. The **audio variometer** beeps in lift, higher the stronger the climb, so
  you can circle with your eyes outside.
- **Gliding school.** In the menu, the «School» tab has nine exercises from the glider pilot course (SPL
  licence), in order: straight flight with the yaw string centred, coordinated turns, stall, winch launch,
  aerotow, cable break, circuit and landing, spot landing with airbrakes and your first thermal. They are
  flown at Ocaña (LEOC), the field of Spain's national gliding school, with its glider circuit south of the
  runway, or at any runway you pick on the map. At the end the instructor tells you whether you passed and
  what to fix.
- **A grade for every landing.** In free flight too, with what a gliding instructor would look at:
  whether you touched down on both wheels at once with the glider held off, how fast compared with the
  stall, wings level, how hard, the drift and where. A grade from 0 to 10 and a tip for the next one.
- **The real world.** All over Spain you fly over the PNOA orthophoto and the IGN 5 m terrain, with the
  OpenStreetMap and Cadastre buildings and their roofs, and trees taken from the photo itself. All over the
  planet there are seas, lakes and rivers, mountains for ridge soaring, and 3D bridges and power lines.
- **A real sky.** Physical atmosphere, volumetric clouds with their shadows, any time and date, wind and
  turbulence, temperature and pressure, visibility, rain, fog and snow. The **«Live weather»** button
  brings the weather right now at your departure. Windward slopes lift and lee slopes sink.
- **Start anywhere on the planet.** A globe with more than 48,000 airfields and all their runways, a
  search box, and more than 170 iconic places to start in the air: the Matterhorn, the Norwegian fjords,
  the Teide, Ordesa, Patagonia… A glider starts in the air 700 m above the ground.
- **With friends.** Create a room, share the code and fly together, up to 8 pilots, with chat and voice
  radio; with gyro pilots too.
- **Flight replay.** `F4` replays the last 20 minutes from any camera, and you can take the track away as
  **GPX** or **KML** to see it in Google Earth.
- **Crashes with a reason.** Go past the never-exceed speed and the wings flutter and break; pull up hard
  at high speed and the wing fails; let a wing tip touch the ground and the glider ground-loops. The report
  tells you what happened.
- **Keyboard, mouse, gamepad or joystick/HOTAS**, all configurable in *Menu › Controls*. On the keyboard,
  the flying aid keeps the yaw string centred and calms the pitch; it can be turned off.

<table>
  <tr>
    <td width="50%"><img src="docs/img/torno.jpg" alt="ASK 21 climbing on the winch at Ocaña" /></td>
    <td width="50%"><img src="docs/img/remolque.jpg" alt="ASK 21 towed by a Robin DR400" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Winch launch at Ocaña: the cable runs to the winch at the end of the runway</sub></td>
    <td align="center"><sub>On tow behind the DR400, just above its wake</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/img/termica.jpg" alt="ASK 21 circling over the Sierra de Gredos" /></td>
    <td width="50%"><img src="docs/img/cervino.jpg" alt="ASK 21 by the Matterhorn" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Circling under the cumulus over the Sierra de Gredos</sub></td>
    <td align="center"><sub>At 3700 m by the Matterhorn, in the Alps</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/img/instrumentos.jpg" alt="Gauges on tow" /></td>
    <td width="50%"><img src="docs/img/menu.jpg" alt="The game menu" /></td>
  </tr>
  <tr>
    <td align="center"><sub>On tow at 115 km/h climbing at 2.3 m/s: airspeed, altimeter, variometer and heading</sub></td>
    <td align="center"><sub>The menu: winch or aerotow, release height and audio variometer</sub></td>
  </tr>
</table>

## The aircraft

<table>
  <tr>
    <td width="50%"><img src="docs/img/ask21.jpg" alt="Schleicher ASK 21" /></td>
    <td width="50%"></td>
  </tr>
  <tr>
    <td><b>Schleicher ASK 21 (1979)</b> · Alexander Schleicher's tandem two-seat trainer, common in gliding
    clubs: 17 m span, T-tail, 34:1 glide, upper-surface airbrakes and a fixed main
    wheel. Flown solo or with a passenger (600 kg maximum weight).</td>
    <td></td>
  </tr>
</table>

The tug is a **Robin DR400/180R**, with its own 3D model, engine and flight; for now the game flies it,
you don't.

## Install

There is no version to download yet. When there is, the Windows and Linux installers will be here, like
[Autogiro's](https://github.com/Marius-Romanus/autogiro#install), and the game will update itself.

## Your first flight

With the winch, which is the quickest:

1. Make sure the **airbrakes** are closed (hold `R` to the stop).
2. Press `N`: the helper hooks the cable on and levels the wings, and the winch takes up the slack.
3. **«All out!»**: the glider reaches 100 km/h in three or four seconds and lifts off by itself. Stick
   almost neutral and wings level.
4. For the first 50 m, **a shallow climb**. Then pull back **gradually** into a steep climb, between 90
   and 110 km/h (never above 150).
5. At the top the cable pulls the nose down: **lower the nose** and release with `N`.

To land: come back to the field with 200 m to spare, base and final at **90 km/h**, and fly the glide
path on the **airbrakes** (`F` opens them, `R` closes them). A metre above the ground, round out gently and
put the main wheel down with the nose slightly high. `G` shows the step-by-step guide on screen, for
aerotow too.

## How it flies (and why it is different)

- **With no engine, height is your fuel.** Speed is flown with the stick: at about 90 km/h you go
  furthest (34 m for every metre you sink), at about 75 you sink the least. Below 70 you are close to the
  stall.
- **Thermals have to be found and centred.** When the variometer beeps, circle with 30–45° of bank at
  80–85 km/h. The wing that lifts by itself tells you which side the core is on: turn towards it. Tighten
  the turn where it climbs best and open it where it climbs least.
- **Hands and feet together.** The down-going aileron drags more and the nose swings out of the turn:
  the **yaw string** on the canopy shows it. Rudder towards where the string points until it is centred.
- **The airbrakes are your throttle on the approach.** Fully out, the ASK 21 comes down on a 1:5 path;
  halfway, you adjust. The end of their travel brakes the wheel.
- **The winch has its rules.** Never pull hard near the ground, because if the cable breaks you have to
  lower the nose at once and land ahead. On tow, never climb above the tug: you lift its tail.
- **The air changes the flight.** Temperature, QNH and humidity change the air density: on hot days and
  high up everything is faster over the ground, even though the airspeed indicator reads the same. The
  wind understands the terrain: slopes facing the wind lift and those behind sink and shake you.

## Controls

| Key | Action |
|---|---|
| `W` `S` / `↑` `↓` | Stick forward / back. **It stays where you leave it**; `Home` centres it |
| `A` `D` / `←` `→` | Stick left / right |
| `Q` `E` | Rudder pedals |
| `F` / `R` (hold) | Open / close the airbrakes (at the end of their travel, wheel brake) |
| `N` | Hook the cable or rope on at the launch point; release it in the air |
| `Y` `H` | Trim (nose down / up) |
| `G` | Flying guide (winch or aerotow, flight and landing) |
| `C` / `V` | Change camera / look back |
| Mouse (drag, wheel) | Look, zoom |
| `K` | Mouse as stick |
| `Enter` | Chat (in multiplayer) |
| `` ` `` (hold) | Talk on the radio (in multiplayer) |
| `I` / `F1` / `Esc` / `Backspace` | Instruments / help / menu / reset |
| `F4` | Flight replay |
| `F11` | Full screen |

**Every key and gamepad button can be changed in *Menu › Controls*.** With a gamepad or HOTAS, the
throttle lever works the airbrakes (back is open) unless you give them their own axis.

## Flying with friends

In the menu, **Multiplayer**: type your name and press **Create room**. It gives you a 4-letter code;
your friends type it and press **Join**. Whoever creates the room picks the place, time and weather for
everyone, and each pilot their own aircraft: gliders and gyros can fly in the same room. You all find the
same thermals in the same places. There is chat and voice radio with the range of a real radio. How to
play on the same wifi or over the Internet: see [Autogiro's page](https://github.com/Marius-Romanus/autogiro#flying-with-friends).

## Scenery

The same world as [Autogiro](https://github.com/Marius-Romanus/autogiro#scenery): in Spain, the PNOA
orthophoto and the IGN 5 m terrain, OpenStreetMap and Cadastre buildings with their roofs, trees and
about 35 monuments with their own 3D model; outside Spain, Esri satellite imagery; all over the world,
water with waves and reflections, bridges, power lines (you can hit them), windsocks and traffic in the
streets. With a free Google key, Google's photorealistic 3D anywhere on the planet.

## Credits

Made by **Mario** · blog and other projects at [creativecode.es](https://creativecode.es/) ·
if you like it, [buy me a coffee on Ko-fi](https://ko-fi.com/mario_creativecode) ☕

- PNOA orthophoto and MDT05 © Instituto Geográfico Nacional ([scne.es](https://www.scne.es)), CC BY 4.0 ·
  Esri World Imagery · global terrain Mapzen / AWS Terrain Tiles · Google Photorealistic 3D Tiles © Google.
- Buildings, roof shapes, water, bridges, power lines and the streets, railways and ports used by the
  traffic © OpenStreetMap contributors (ODbL), tiles from [OpenFreeMap](https://openfreemap.org) /
  OpenMapTiles, [Geofabrik](https://download.geofabrik.de) and [Open Infrastructure Map](https://openinframap.org),
  and © [Dirección General del Catastro](https://www.catastro.hacienda.gob.es) (INSPIRE building data).
  Roof shapes outside Spain via [Overture Maps](https://overturemaps.org); bridge types from
  [Wikidata](https://www.wikidata.org) (CC0).
- World map: airfields from [OurAirports](https://ourairports.com/data/) (public domain), runways and
  place search © OpenStreetMap contributors (OpenFreeMap and [Nominatim](https://nominatim.openstreetmap.org)).
- Live weather: weather data by [Open-Meteo.com](https://open-meteo.com/)
  ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- [3d-tiles-renderer](https://github.com/NASA-AMMOS/3DTilesRendererJS) (NASA-AMMOS),
  [three-geospatial](https://github.com/takram-design-engineering/three-geospatial) (takram) for the
  atmosphere and clouds, [Three.js](https://threejs.org), [Rapier](https://rapier.rs), [Tauri](https://tauri.app),
  [straight-skeleton](https://github.com/StrandedKitty/straight-skeleton) (vHawk, MIT) and
  [fflate](https://github.com/101arrowz/fflate). Full list on
  [Autogiro's page](https://github.com/Marius-Romanus/autogiro#credits).
- Schleicher ASK 21: flight and maintenance manuals, EASA type certificate data sheet (A.221),
  Schleicher Technical Note 4b, the [XCSoar](https://xcsoar.org) polar, and photos and three-view drawings
  from [Wikimedia Commons](https://commons.wikimedia.org). Landing grade after the BGA instructor manual.
- Winch: tension law and release heights from C. Santel's thesis (RWTH Aachen, 2008).
- Thermals: M. J. Allen's model (NASA Dryden, AIAA 2006-1510), with Lenschow and Stephens' measurements (1980).
- Robin DR400: photos and three-view drawings from Wikimedia Commons.
- School at Ocaña: ENAIRE's VFR guide and the airfield's local flying procedures.

## License

Planeador is free to play, study and modify for any **non-commercial** purpose: personal use, hobbyists,
clubs, schools and non-profit associations. **You may not sell it or use it to make money** (modified
versions included) without the author's permission. If you share it or publish a modified version, it must
carry the licence and the notice: *Copyright (c) 2026 Mario (creativecode.es)*. Full text in flight-world's
[LICENSE](https://github.com/Marius-Romanus/flight-world/blob/main/LICENSE)
([PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0)). For commercial
use, write to me through [creativecode.es](https://creativecode.es/).

The game's code is in [flight-world](https://github.com/Marius-Romanus/flight-world), together with the
other games of the family.
