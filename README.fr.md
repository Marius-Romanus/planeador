<a name="top"></a>

<p align="center">
  <img src="docs/img/cabecera-fr.png" alt="Planeador · Pilotez un planeur au-dessus du monde réel" />
</p>

<p align="center">
  <a href="README.md#espanol"><b>Español</b></a> · <a href="README.md#english"><b>English</b></a> · <a href="README.pt.md"><b>Português</b></a> · <a href="README.it.md"><b>Italiano</b></a> · <b>Français</b> · <a href="README.de.md"><b>Deutsch</b></a>
</p>

<p align="center">
  <b>En développement.</b> Il n'y a pas encore de version à télécharger : il sera gratuit, pour Windows, Mac et
  Linux, et se mettra à jour tout seul, comme <a href="https://github.com/Marius-Romanus/autogiro">Autogiro</a>.
</p>

<p align="center">
  Fait avec ❤️ par <a href="https://creativecode.es/"><b>Mario</b></a> · d'autres projets sur
  <a href="https://creativecode.es/"><b>creativecode.es</b></a> ·
  <a href="https://ko-fi.com/mario_creativecode">☕ offrez-moi un café</a>
</p>

---

Un simulateur de vol à voile pour tous ceux qui veulent savoir comment on pilote un vrai planeur. Montez
au treuil ou derrière l'avion remorqueur, cherchez les thermiques sous les cumulus, spiralez dedans pour
prendre de la hauteur et revenez au terrain sans moteur, en tenant le plan d'approche aux aérofreins. Il
est de la même famille qu'[Autogiro](https://github.com/Marius-Romanus/autogiro) : il partage avec lui la
planète en 3D, la météo, le trafic et le multijoueur, et les deux jeux se voient l'un l'autre sur les
aérodromes.

- **Deux planeurs Schleicher.** L'**ASK 21**, le biplace école des clubs, et l'**ASW 20**, le monoplace de
  compétition de 15 m : **volets** de courbure avec leur manette, **train rentrant** et **ballast d'eau**
  dans les ailes, qui va plus vite entre les thermiques et se largue en vol avec son sillage blanc.
- **Une physique de planeur.** L'aile est calculée par tranches, chacune avec sa vitesse et son angle
  d'incidence : le lacet inverse, le décrochage qui commence sur une partie de l'aile et le flottement
  près du sol en découlent tout seuls. Les performances ont été vérifiées avec les manuels de vol, les
  fiches de données et, pour l'ASW 20, avec les polaires mesurées pour chaque position des volets :
  l'ASK 21 plane à 34 pour 1 à environ 90 km/h et l'ASW 20 à 42 à environ 100. Sous la pluie l'aile se
  mouille et plane moins bien, et les après-midi chauds le bord d'attaque se couvre de moustiques.
- **Treuil ou remorquage.** Vous choisissez dans le menu. Le treuil, à l'autre bout de la piste, enroule
  le câble et vous fait monter comme un cerf-volant : avec 1000 m de câble, vous larguez vers 400 m, comme
  lors des essais de la RWTH d'Aix-la-Chapelle. Le remorqueur, un Robin DR400, vous emmène à la hauteur
  demandée et bat des ailes pour que vous larguiez. Le câble et la corde ont leur fusible : si vous tirez
  trop, ils cassent.
- **De vraies thermiques.** De jour et au soleil montent des bulles d'air chaud, plus fortes en été et selon
  le sol en dessous (davantage sur la roche, les villages et les champs secs, moins sur la forêt), aucune
  au-dessus de l'eau ni la nuit. Elles dérivent avec le vent, et la base des cumulus découle du point de
  rosée. Avec 17 m d'envergure, au bord d'un thermique une aile monte plus que l'autre : le planeur vous dit
  de quel côté il se trouve. Le **variomètre sonore** bipe à la montée, plus aigu à mesure que ça monte,
  pour spiraler en regardant dehors. Les oiseaux profitent aussi des thermiques : là où ils spiralent, l'air
  monte.
- **Des thermiques à vue, si vous voulez.** Dans le menu, vous choisissez l'aide : **Élève** dessine l'air,
  avec une hélice de couleur dans chaque thermique et les pentes que le vent fait monter ; **Indices**
  marque seulement le thermique qu'un instructeur vous montrerait ; **Normal**, comme en vrai.
- **École de vol à voile.** Dans le menu, l'onglet « École » propose neuf exercices de la formation de
  pilote de planeur (licence SPL), dans l'ordre : vol rectiligne avec le fil au milieu, virages
  coordonnés, décrochage, lancement au treuil, remorqué, rupture de câble, tour de piste et atterrissage,
  atterrissage de précision aux aérofreins et le premier thermique. Ils se volent à Ocaña (LEOC), le
  terrain de l'école nationale espagnole de vol à voile, avec son circuit planeurs au sud de la piste, ou
  sur la piste de votre choix sur la carte. À la fin, l'instructeur vous dit si vous avez réussi et ce
  qu'il faut corriger.
- **Une note pour chaque atterrissage.** En vol libre aussi, avec ce que regarderait un instructeur de
  vol à voile : si vous avez touché des deux roues à la fois avec le planeur tenu, à quelle vitesse par
  rapport à celle de décrochage, ailes à plat, avec quelle vitesse verticale, la dérive et où. Une note de
  0 à 10 et un conseil pour le suivant.
- **Le monde réel.** Vous volez au-dessus des meilleures photos aériennes et du meilleur relief de chaque
  pays (en France, ceux de l'IGN), avec ses bâtiments, leurs toits et des arbres tirés de la photo
  elle-même. Sur toute la planète, il y a des mers, des lacs et des rivières, des montagnes pour le vol de
  pente, et des ponts, des lignes électriques, des éoliennes, des antennes et des téléphériques en 3D.
- **Un vrai ciel.** Atmosphère physique, nuages volumétriques avec leur ombre, l'heure et la date de votre
  choix, vent et turbulence, température et pression, visibilité, pluie, brouillard et neige. Le bouton
  **« Météo réelle »** importe la météo du moment à votre point de départ. Les pentes au vent portent et
  celles sous le vent font descendre.
- **Partez de n'importe où sur la planète.** Un globe terrestre avec plus de 48 000 aérodromes et toutes
  leurs pistes, un champ de recherche et plus de 170 sites célèbres pour partir en vol : le Cervin, les
  fjords norvégiens, le Teide, Ordesa, la Patagonie… Un planeur part en vol à 700 m au-dessus du sol.
- **Entre amis.** Créez un salon, partagez le code et volez ensemble, jusqu'à 8 pilotes, avec chat et
  radio vocale ; avec ceux qui volent en autogire aussi.
- **Replay du vol.** Avec `F4`, vous revoyez les 20 dernières minutes depuis n'importe quelle caméra, et
  vous emportez la trace en **GPX** ou en **KML** pour la voir dans Google Earth.
- **Des accidents qui ont leur raison.** Si vous dépassez la vitesse maximale, les ailes entrent en
  flottement et cassent ; si vous faites une ressource brutale à grande vitesse, l'aile cède ; si un saumon
  touche le sol, le planeur fait un cheval de bois. Le rapport vous dit ce qui s'est passé.
- **Des pilotes à bord** : plusieurs, hommes et femmes, avec bonnet, casquette ou casque copiés sur les
  vrais, et avec les mains et les pieds sur le manche et le palonnier : ce que vous bougez, ils le
  bougent. Avec un passager, on voit les deux.
- **Clavier, souris, manette ou joystick/HOTAS**, tout est configurable dans *Menu › Commandes*. Au
  clavier, l'assistance au pilotage garde le fil de laine au milieu et calme le tangage ; on peut la
  désactiver. En haut, l'ASW 20 affiche un bouton par système (volets, ballast et train), jaune quand il
  est actif.

<table>
  <tr>
    <td width="50%"><img src="docs/img/torno.jpg" alt="ASK 21 en montée au treuil à Ocaña" /></td>
    <td width="50%"><img src="docs/img/remolque.jpg" alt="ASK 21 remorqué par un Robin DR400" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Lancement au treuil à Ocaña : le câble va jusqu'au treuil, au bout de la piste</sub></td>
    <td align="center"><sub>En remorqué derrière le DR400, juste au-dessus de son sillage</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/img/termica.jpg" alt="ASW 20 en spirale au-dessus de la sierra de Gredos" /></td>
    <td width="50%"><img src="docs/img/aprendiz.jpg" alt="Thermiques dessinés en mode Élève" /></td>
  </tr>
  <tr>
    <td align="center"><sub>L'ASW 20 en spirale dans un thermique au-dessus de la sierra de Gredos, volets en 4</sub></td>
    <td align="center"><sub>En mode «Élève» on voit l'air : du jaune au rouge plus ça monte</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/img/cervino.jpg" alt="ASW 20 vidangeant son ballast d'eau au-dessus de Zermatt" /></td>
    <td width="50%"><img src="docs/img/pilotos.jpg" alt="ASK 21 avec deux pilotes au-dessus d’Ordesa" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Vidange du ballast d'eau au-dessus de Zermatt, le Cervin droit devant</sub></td>
    <td align="center"><sub>Deux à bord de l'ASK 21 au-dessus de la vallée d'Ordesa</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/img/cabina.jpg" alt="Cockpit de l'ASW 20 en virage" /></td>
    <td width="50%"><img src="docs/img/menu.jpg" alt="Le menu du jeu avec les options de l'appareil" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Depuis le cockpit de l'ASW 20 : la main sur le manche, les pieds sur le palonnier ; en haut, volets et ballast</sub></td>
    <td align="center"><sub>Le menu : chaque planeur avec son lancement, ses aides et son ballast</sub></td>
  </tr>
</table>

## Les appareils

<table>
  <tr>
    <td width="50%"><img src="docs/img/asw20.jpg" alt="Schleicher ASW 20" /></td>
    <td width="50%"><img src="docs/img/ask21.jpg" alt="Schleicher ASK 21" /></td>
  </tr>
  <tr>
    <td><b>Schleicher ASW 20 (1977)</b> · le monoplace de compétition de 15 m d'Alexander Schleicher :
    volets de courbure (de −9° pour la vitesse à +55° pour l'atterrissage), train rentrant, ballast d'eau
    dans les ailes (jusqu'à 105 l, 454 kg de masse maximale) et finesse 42. Pour quand vous savez déjà
    voler celui de l'école.</td>
    <td><b>Schleicher ASK 21 (1979)</b> · le biplace école en tandem d'Alexander Schleicher, très répandu
    dans les clubs : 17 m d'envergure, empennage en T, finesse 34, aérofreins à l'extrados et roue
    principale fixe. Il se vole seul ou avec un passager (600 kg de masse maximale). C'est celui
    avec lequel on commence.</td>
  </tr>
</table>

Le remorqueur est un **Robin DR400/180R**, avec son modèle 3D, son moteur et son vol ; pour l'instant, c'est
le jeu qui le pilote, pas vous. Si vous partez aérofreins sortis, il vous prévient par radio et, si vous ne
les rentrez pas, il interrompt le décollage et largue le câble.

## Installation

Il n'y a pas encore de version à télécharger. Quand il y en aura une, l'installateur pour Windows, Mac et Linux
sera ici, comme celui d'[Autogiro](https://github.com/Marius-Romanus/autogiro/blob/main/README.fr.md#installation),
et le jeu se mettra à jour tout seul.

## Votre premier vol

Au treuil, c'est le plus rapide :

1. Vérifiez que les **aérofreins** sont rentrés (maintenez `R` jusqu'en butée).
2. Appuyez sur `N` : l'aide accroche le câble et tient les ailes à plat, et le treuil reprend le mou.
3. **« Envoyez ! »** : le planeur atteint 100 km/h en trois ou quatre secondes et décolle tout seul.
   Manche presque au neutre et ailes à plat.
4. Les 50 premiers mètres, **montée douce**. Ensuite, tirez **progressivement** jusqu'à monter fort,
   entre 90 et 110 km/h (jamais plus de 150).
5. En haut, le câble tire le nez vers le bas : **baissez le nez** et larguez avec `N`.

Pour atterrir : revenez au terrain avec 200 m de marge, étape de base et finale à **90 km/h**, et le plan
d'approche aux **aérofreins** (`F` les sort, `R` les rentre). À un mètre du sol, arrondissez peu à peu et
posez la roue principale avec le nez un peu haut. Avec `G`, vous avez le guide pas à pas à l'écran, pour le
remorqué aussi.

## Comment ça vole (et pourquoi c'est différent)

- **Sans moteur, la hauteur est votre carburant.** La vitesse se tient au manche : vers 90 km/h vous allez
  le plus loin (34 m pour chaque mètre perdu), vers 75 vous descendez le moins. Sous 70, vous êtes près du
  décrochage.
- **Les thermiques se cherchent et se centrent.** Quand le variomètre bipe, spiralez avec 30–40°
  d'inclinaison à 85–90 km/h. L'aile qui se soulève toute seule vous indique de quel côté est le cœur :
  virez vers elle. Serrez le virage là où ça monte le plus et ouvrez-le là où ça monte le moins.
- **Mains et pieds ensemble.** L'aileron qui s'abaisse freine davantage et le nez part vers l'extérieur du
  virage : le **fil de laine** sur la verrière vous le montre. Palonnier du côté où pointe le fil jusqu'à
  le ramener au milieu.
- **Les aérofreins sont vos gaz à l'atterrissage.** Sortis en entier, l'ASK 21 descend sur un plan de 1:5 ;
  à mi-course, vous corrigez. La fin de leur course freine la roue.
- **Le treuil a ses règles.** Près du sol, on ne tire pas fort, car si le câble casse il faut baisser le
  nez aussitôt et se poser droit devant. En remorqué, ne montez pas au-dessus du remorqueur : vous lui
  soulevez la queue.
- **L'air change le vol.** La température, le QNH et l'humidité changent la densité de l'air : par forte
  chaleur et en altitude, tout va plus vite par rapport au sol, même si l'anémomètre indique la même
  chose. Le vent connaît le relief : les pentes face au vent portent, celles de derrière font descendre et
  secouent.

## Commandes

| Touche | Action |
|---|---|
| `W` `S` / `↑` `↓` | Manche en avant / en arrière. **Il reste là où vous le laissez** ; `Début` le recentre |
| `A` `D` / `←` `→` | Manche à gauche / à droite |
| `Q` `E` | Palonnier |
| `F` / `R` (maintenir) | Sortir / rentrer les aérofreins (en fin de course, frein de roue) |
| `N` | Accrocher le câble ou la corde au départ ; le larguer en vol |
| `Y` `H` | Trim (à piquer / à cabrer) |
| `U` / `J` | ASW 20 : manette des volets en avant / en arrière |
| `B` | ASW 20 : ouvrir ou fermer le robinet du ballast d'eau |
| `T` | ASW 20 : train sorti / rentré |
| `G` | Guide de pilotage (treuil ou remorqué, vol et atterrissage) |
| `C` / `V` | Changer de caméra / regarder derrière |
| Souris (glisser, molette) | Regarder autour, zoomer |
| `K` | Souris comme manche |
| `Entrée` | Chat (multijoueur) |
| `²` (maintenir) | Parler à la radio (multijoueur ; la touche à gauche du 1) |
| `I` / `F1` / `Esc` / `Retour arrière` | Instruments / aide / menu / recommencer |
| `F4` | Replay du vol |
| `F11` | Plein écran |

**Toutes les touches et tous les boutons de la manette se changent dans *Menu › Commandes*.** Avec une
manette ou un HOTAS, la manette des gaz commande les aérofreins (en arrière, sortis) si vous ne leur donnez
pas un axe à eux. Si la molette de la souris fait office de gaz, sur un planeur elle sort les aérofreins
(vers vous) et les rentre (vers l'avant).

## Voler entre amis

Dans le menu, **Multijoueur** : saisissez votre nom et cliquez sur **Créer un salon**. Vous obtenez un code
de 4 lettres ; vos amis le saisissent et cliquent sur **Rejoindre**. Celui qui crée le salon choisit le
lieu, l'heure et la météo pour tout le monde, et chacun son appareil : dans le même salon peuvent voler des
planeurs et des autogires. Vous trouvez tous les mêmes thermiques au même endroit. Il y a un chat et une
radio vocale avec la portée d'une vraie radio. Comment jouer sur le même Wi-Fi ou par Internet : sur la
[page d'Autogiro](https://github.com/Marius-Romanus/autogiro/blob/main/README.fr.md#voler-entre-amis).

## Décor

Le même monde qu'[Autogiro](https://github.com/Marius-Romanus/autogiro/blob/main/README.fr.md#décor) : la
meilleure orthophoto et le meilleur relief de chaque pays, des bâtiments avec leurs toits, des arbres et
près de 140 monuments et aéroports avec leur propre modèle 3D ; de l'eau avec vagues et reflets, des ponts,
des lignes électriques, des éoliennes, des antennes et des téléphériques (vous pouvez les percuter), des
manches à air et de la circulation dans les rues. Avec une clé Google gratuite, la 3D photoréaliste de
Google partout sur la planète. Les pistes allument leurs feux la nuit et par brouillard, avec leur PAPI, et
les aérodromes espagnols de vol à voile d'Ocaña, Fuentemilanos et La Cerdanya ont leur propre modèle, avec
leurs hangars et leurs planeurs stationnés.

## Crédits

Créé par **Mario** · blog et autres projets sur [creativecode.es](https://creativecode.es/) ·
si le jeu vous plaît, [offrez-moi un café sur Ko-fi](https://ko-fi.com/mario_creativecode) ☕

- Photos aériennes : BD ORTHO® © IGN France, PNOA © Instituto Geográfico Nacional
  ([scne.es](https://www.scne.es)), swisstopo, USGS, USDA, GSI Japan et les autres organismes nationaux et
  régionaux qui les publient (la liste complète, avec leurs licences, est dans *Crédits*, dans le jeu) ;
  au-delà, Esri World Imagery. Relief : [Mapterhorn](https://mapterhorn.com/attribution), qui réunit les
  modèles ouverts de chaque pays, et Copernicus DEM. Google Photorealistic 3D Tiles © Google.
- Bâtiments d'autres pays : BD TOPO® © IGN France, © swisstopo, ACT Luxembourg, © 3DBAG, ETAK Estonie, RÚIAN
  © ČÚZK, Stadt Wien, PLATEAU (Japon) et Lands Department de Hong Kong. Hauteurs : WSF3D © DLR et
  GHS-BUILT-H © Union européenne, JRC (CC BY 4.0) · [EUBUCCO](https://eubucco.com) v0.2 (ODbL). Nature du
  sol et type de forêt : © ESA WorldCover 2021 et Copernicus Global Land Service (CC BY 4.0).
- Bâtiments, formes de toits, eau, ponts, lignes électriques, ainsi que les rues, voies ferrées et ports du
  trafic © contributeurs d'OpenStreetMap (ODbL), tuiles d'[OpenFreeMap](https://openfreemap.org) / OpenMapTiles,
  [Geofabrik](https://download.geofabrik.de) et [Open Infrastructure Map](https://openinframap.org), et
  © [Dirección General del Catastro](https://www.catastro.hacienda.gob.es) (données de bâtiments INSPIRE).
  Formes de toits hors d'Espagne via [Overture Maps](https://overturemaps.org) ; type des ponts de
  [Wikidata](https://www.wikidata.org) (CC0).
- Carte du monde : aérodromes d'[OurAirports](https://ourairports.com/data/) (domaine public), pistes et
  recherche de lieux © contributeurs d'OpenStreetMap (OpenFreeMap et [Nominatim](https://nominatim.openstreetmap.org))
  et [GeoNames](https://www.geonames.org) (CC BY 4.0).
- Météo réelle : données météo d'[Open-Meteo.com](https://open-meteo.com/)
  ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- [3d-tiles-renderer](https://github.com/NASA-AMMOS/3DTilesRendererJS) (NASA-AMMOS),
  [three-geospatial](https://github.com/takram-design-engineering/three-geospatial) (takram) pour
  l'atmosphère et les nuages, [Three.js](https://threejs.org), [Rapier](https://rapier.rs), [Tauri](https://tauri.app),
  [straight-skeleton](https://github.com/StrandedKitty/straight-skeleton) (vHawk, MIT) et
  [fflate](https://github.com/101arrowz/fflate). Liste complète sur la
  [page d'Autogiro](https://github.com/Marius-Romanus/autogiro/blob/main/README.fr.md#crédits).
- Schleicher ASK 21 : manuel de vol et d'entretien, fiche de données du certificat de type de l'EASA
  (A.221), Note technique 4b de Schleicher, polaire de [XCSoar](https://xcsoar.org) et photos et plans
  trois vues de [Wikimedia Commons](https://commons.wikimedia.org). Note de l'atterrissage d'après le
  manuel de l'instructeur de la BGA.
- Schleicher ASW 20 : fiche de données du certificat de type de la LBA (314), manuel de vol et d'entretien
  et essai en vol de R. H. Johnson (*Soaring*, mai 1978), avec ses polaires pour chaque position des volets
  et l'effet des moustiques (*Technical Soaring*, 1977).
- Treuil : loi de tension et hauteurs de largage tirées de la thèse de C. Santel (RWTH Aachen, 2008).
- Thermiques : modèle de M. J. Allen (NASA Dryden, AIAA 2006-1510), avec les mesures de Lenschow et Stephens (1980).
- Robin DR400 : photos et plans trois vues de Wikimedia Commons.
- École à Ocaña : guide VFR d'ENAIRE et procédures locales de vol de l'aérodrome.

## Licence

Vous pouvez jouer à Planeador, l'étudier et le modifier librement à toute fin **non commerciale** : usage
personnel, amateurs, clubs, écoles et associations à but non lucratif. **Vous ne pouvez pas le vendre ni
l'utiliser pour gagner de l'argent** (versions modifiées comprises) sans l'autorisation de l'auteur. Si vous le
partagez ou publiez une version modifiée, celle-ci doit porter la licence et la mention de copyright :
*Copyright (c) 2026 Mario (creativecode.es)*.
Texte complet dans le [LICENSE](https://github.com/Marius-Romanus/flight-world/blob/main/LICENSE) de
flight-world ([PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0)).
Pour un usage commercial, contactez-moi via [creativecode.es](https://creativecode.es/).

Le code du jeu se trouve dans [flight-world](https://github.com/Marius-Romanus/flight-world), avec celui
des autres jeux de la famille.
