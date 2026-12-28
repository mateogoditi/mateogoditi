# Desarrollo de mods para Minecraft

Hago mods de eventos para servidores en **Java** con **Forge** y **GeckoLib**: jefes con animaciones, minijuegos, cinemáticas e interfaces propias.

## Proyecto destacado: patosafio2

Un mod de eventos con unas 11.000 líneas de Java.

### Jefes

| Tiki Guardian | Hydra | Reviil |
|:---:|:---:|:---:|
| <img src="img/tiki.png" width="260"> | <img src="img/hydra.png" width="160"> | <img src="img/reviil.png" width="240"> |

- **Tiki Guardian:** giro, embestida, golpes con ondas expansivas y tajo de espada, configurables desde un panel en el juego. Si suficientes jugadores pisan las placas a la vez, le cae un yunque gigante que lo aturde.
- **Hydra:** tres fases por vida y tres etapas con una, dos y tres hidras que comparten barra. Solo recibe daño de flechas, y su rayo aturde y desordena el inventario.
- **Reviil:** varias formas, agarre con minijuego para liberarse, explosiones en anillos, ráfaga de disparos, falsa muerte y cinemática de entrada.

<p align="center"><img src="img/reviil_title.png" width="420"></p>

| Reviil Prime | Reviil Primigenio |
|:---:|:---:|
| <img src="img/reviil_prime.png" width="240"> | <img src="img/reviil_primigenio.png" width="240"> |

### Minijuegos y eventos

- **TNT Tag:** regiones marcadas con una varita, rondas con mecha y eliminación hasta que queda uno.
- **Tótems Locos:** como las sillas musicales, pero con tótems.
- **Ruleta:** animaciones por color con sonido y avisos en pantalla.
- **Palito de teletransporte:** envía a quien golpees a unas coordenadas guardadas.

### Cómo está hecho

- Entidades animadas con GeckoLib y estado sincronizado entre servidor y clientes.
- Paquetes de red propios para paneles, cinemáticas y minijuegos de teclado.
- Barras de jefe, overlays, partículas y comandos personalizados.

| Comando | Para qué sirve |
|---|---|
| `/panel tiki_guardian`, `/panel hydra`, `/panel reviil` | Controlar cada jefe |
| `/tnttag`, `/totems` | Dirigir los minijuegos |
| `/ruleta` | Lanzar la ruleta |
| `/reviilintro` | Controlar la cinemática |
