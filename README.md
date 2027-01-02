<p align="center"><a href="https://zargch.github.io/soachatown/"><img src="portada-og.jpg" alt="Soachington City: el parque principal de Soacha en 3D" width="820"></a></p>

# Soachington City

Antes se llamaba SoachaTown.

Soacha y Sibaté en 3D, en el navegador: a pie, en carro, en buseta, en TransMilenio o en helicóptero. Gratis, sin cuenta y sin instalar nada.

**[Jugar](https://zargch.github.io/soachatown/)** · [Página del juego](https://soachatown.web.app/) · [Novedades de cada versión](CHANGELOG.md) · [Descargar una versión](https://github.com/Zargch/soachatown/releases)

## Qué tiene

- Las calles, las lomas y las casas de Soacha, hechas con mapas abiertos y datos públicos, hasta el Salto del Tequendama.
- 42 misiones, trabajos, turnos de policía, apartamentos para comprar, hambre, hospitales y persecuciones.
- Buses de Soacha, TransMilenio (G45, S45, B46 y S46) y un helicóptero en la azotea de Mercurio.
- Día, noche, lluvia, ciclovía los domingos y partidos en el estadio.

## Controles

| | Computador | Celular |
| --- | --- | --- |
| Moverse o manejar | `W` `A` `S` `D` | Palanca de la izquierda |
| Entrar, subir, hablar | `E` | El botón blanco que aparece |
| Mapa | `G` | Tocar el mapa pequeño |
| Cámara | `C` | Arrastrar con el dedo |
| Helicóptero: subir y bajar | `Espacio` y `Mayús` | Botones Subir y Bajar |

## Qué hay en este repositorio

Es el juego ya armado, tal como se publica: el código está comprimido. Para probarlo en su equipo basta con servir la carpeta:

```
git clone --depth 1 https://github.com/Zargch/soachatown
cd soachatown
python -m http.server 8000
```

y abrir <http://localhost:8000>.

¿Encontró un error o falta su cuadra? [Escríbalo aquí](https://github.com/Zargch/soachatown/issues).

## Créditos

Creado por **Zargch Studio** con Claude, de Anthropic. Es una obra derivada de [Bogotown](https://github.com/juliannunezbarrero/bogotown), de Julián Núñez, con licencia [MIT](LICENSE); el autor original no la respalda. Mapa © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright), Overture Maps, IGAC, Alcaldía de Soacha y Copernicus. La lista completa, con sus licencias, está en [CREDITS.md](CREDITS.md).

Las historias, los personajes y los negocios son inventados. No es un producto oficial de TransMilenio, de la Policía ni de ningún comercio.
