# Credits and licenses

The [MIT](LICENSE) license covers our own code. Everything on this page keeps the license chosen by its authors.

## Map and data

| Source | What we use | License |
| --- | --- | --- |
| © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), partly through Geofabrik and BBBike extracts | Streets, names, parks, shops, boundaries, TransMilenio, El Dorado, Guaymaral, gated blocks, business names and trades across the city | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| Unidad Administrativa Especial de Catastro Distrital (UAECD) | Buildings, lots, blocks and address plates in Bogotá | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Instituto Distrital de Recreación y Deporte (IDRD) | Ciclovía: routes, stretches and opening hours. Adapted to the streets of the game | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| IDECA and UAECD | Digital terrain model of Bogotá 2025 | CC BY 4.0 |
| Gobernación de Cundinamarca and Instituto Geográfico Agustín Codazzi (IGAC), [basic cartography of Soacha at 1:2,000](https://www.arcgis.com/home/item.html?id=8f775f58ed6c476ca8d5a19ba367f290), 2018 | Contour lines and spot heights in Soacha | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Secretaría Distrital de Planeación. Made by SIGLA S.A.S. (Contract 1047 of 2024), published by IDECA | Urban orthoimage of Bogotá 2025 and urban perimeter | CC BY 4.0 |
| Jardín Botánico de Bogotá José Celestino Mutis, SIGAU | Urban trees | Bogotá open data |
| TransMilenio S.A. | Station plans and GTFS | Open data |
| IDU, DADEP and Secretaría Distrital de Movilidad | Pedestrian bridges, street furniture and traffic lights | Bogotá open data |
| Aeronáutica Civil | Runway measurements at Guaymaral (AIP, AD 2 SKGY) | |
| [Terrain Tiles by Mapzen](https://registry.opendata.aws/terrain-tiles/) (SRTM, NASA and USGS) | Terrain outside the city | [Attributions](https://github.com/tilezen/joerd/blob/master/docs/attribution.md) |

The data was reprojected, cropped and simplified. Data derived from OpenStreetMap, in `dist/` and in `source/`, is shared under ODbL 1.0.

The houses, 2026 street nomenclature and neighborhood names of Soacha are adapted from the public layers of the Alcaldía Municipal de Soacha (cadastral constructions 2025, NOMENCLATURA_2026 and neighborhoods), published on ArcGIS Online without an explicit license; see `source/soacha/oficial/README.md`. No owner, valuation or registry data was downloaded. Buildings missing there come from Overture Maps and OpenStreetMap.

The ground and hill colors of Soacha (`dist/ciudad/soacha_suelo*.webp`, `dist/soachaPiso.js`) contain modified Copernicus Sentinel data 2026, processed in `source/soacha/satelite.py` and `piso.py`.

The terrain of Soacha is an adaptation of the IGAC cartography (triangulated, smoothed and blended with the terrain around it) and is shared under CC BY-SA 4.0: `source/soacha/datos/cotas.json.gz` and, in `dist/ciudad/urbana/mdt/`, the pages from -15 to -12 by 20 to 22, `-16_20`, `-11_19`, `-11_20` and `-12_19`, and over Altos de Cazucá the ones written by `relieve.py --altos`, and the part of `dist/ciudad/urbana/horizonte.bin` over Soacha.

The road to El Charquito and the Salto del Tequendama comes from OpenStreetMap (ODbL). The IGAC cartography does not reach that stretch: its terrain starts from the SRTM relief above, and the canyon, the rock ledges and the falls were shaped by hand in `source/salto/relieve.py`. They are an approximation, not a survey.

## Models, textures and sound

- **Vehicles, weapons and other models:** the full list, with the author, license and source of each one, is in [dist/autos/creditos.html](dist/autos/creditos.html). They are CC BY 4.0.
- **Ambulance:** made in code for this project (`source/autos/ambulancia.py`), MIT.
- **Potholes, garbage bags and construction mesh:** made in code for this project (`source/calle/lamina.py`), MIT.
- **Ferrari 458 Italia:** [vicent091036](https://sketchfab.com/models/57bf6cc56931426e87494f554df1dab6), CC BY 4.0.
- **Pedestrians:** Business Man, Business Woman, Casual Man and Casual Woman by [vinish.dev](https://vinish.dev/free-3d-models/people), CC BY 4.0.
- **People:** [Microsoft Rocketbox Avatar Library](https://github.com/microsoft/Microsoft-Rocketbox), [MIT](dist/rocketbox.txt).
- **Llama in Plaza de Bolívar:** [llama_lowpoly](https://sketchfab.com/3d-models/llama-lowpoly-18260e48162e460b8b1afad157f19366) by enteraya, CC BY 4.0.
- **Tree leaves:** [EZ Tree](https://github.com/dgreenheck/ez-tree) by Daniel Greenheck, [MIT](dist/greenheck.txt).
- **Textures and skies:** [Poly Haven](https://polyhaven.com/license) and [ambientCG](https://ambientcg.com), CC0.
- **Sports car engine:** [Generic V8 Engine Sound](https://opengameart.org/content/generic-v8-engine-sound) by DerMeehdrescher / Meehdrescher Studios. Our adaptation, `dist/calle/v8.bin`, is [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Monumento al Silencio (*16 Torres*, Eduardo Ramírez Villamizar, 1973):** our own model of the public sculpture, made in code from measurements over the Catastro orthoimages (UAECD).
- **Announcements and crowd murmur:** synthetic voices by ElevenLabs. The announcements are fictional.
- **Rendering engine:** [Three.js](https://threejs.org), [MIT](dist/three.txt).

Third party models were reduced, split into parts and recolored for the game.

## Soachington City (formerly SoachaTown)

Soachington City is a derivative of [Bogotown](https://github.com/juliannunezbarrero/bogotown) by Julián Núñez (MIT). It is not endorsed by the original author.

Building footprints for Soacha and Sibaté: [Overture Maps Foundation](https://overturemaps.org), with data from OpenStreetMap contributors, Microsoft and Google, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Streets, places and the TransMilenio construction corridor: © OpenStreetMap contributors, ODbL 1.0. Billiard halls and tejo courts: approximate locations from OpenStreetMap, Overture Maps and public lists of tejo courts; the ones marked `inventado` in `dist/juegosDatos.js`, all interiors and the people inside are fictional.

Parks, courts, playgrounds, street furniture, bus routes and bus stops in Soacha are adapted from [OpenStreetMap](https://www.openstreetmap.org/copyright) (ODbL 1.0) by `source/soacha/parques.py` and `source/soacha/buses.py`. Where the map has no detail, courts, furniture, stops and route paths were placed by hand or by rule and are approximate. The bus companies are fictional.

On-board TransMilenio announcements for Soacha and the general notices (`dist/calle/tm/`): synthesized with [Chatterbox Multilingual](https://github.com/resemble-ai/chatterbox) by Resemble AI (MIT) using its built-in voice. They are fictional and do not use the voice of the real system.

The festive music (`dist/musicaFiesta.js`) is synthesized in the browser; no recordings are used. "Campana sobre campana" (traditional carol), the refrain of "Tutaina" (traditional Colombian carol), "Jingle Bells" (J. Pierpont, 1857), "Silent Night" (F. X. Gruber, 1818) and "Auld Lang Syne" (traditional) are public-domain or traditional melodies arranged for this game as cumbia, porro, merengue and pasillo. "Cumbia del Varón del Sol", "La parrandera de Terreros", "Porro del Tequendama" and "Merengue de la Trece" are original pieces by Zargch Studio. Commercial songs are not included.

The stage screen shows the flag of Soacha as a local reference. The event is fictional: it is neither organized nor sponsored by the Alcaldía de Soacha, whose logo is not used.

The helicopters are original models built in code. The police one takes the Bell 407 of Colombia's National Police as a reference; the official crest is not reproduced. The helipad on the roof of Mercurio is fictional.
