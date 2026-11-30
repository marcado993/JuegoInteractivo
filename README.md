# NOOB SWARM

![Portada de NOOB SWARM](docs/arte/portada.jpg)

> Un piloto noob, armado con una nave hecha de ladrillos, debe frenar al enjambre de Ladrillos Corruptos antes de que el Rey Ladrillo convierta toda la galaxia en un error 404.

Shooter de naves estilo juegos de bloques, hecho con **Phaser 3**. Proyecto estudiantil.

- **Página del juego:** https://marcado993.github.io/JuegoInteractivo/
- **Jugar directamente:** https://marcado993.github.io/JuegoInteractivo/naves/
- **itch.io:** https://marcado993.itch.io/noob-swarm
- **Documento de diseño (GDD):** [`GDD.md`](GDD.md)

## Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| `GDD.md` | Game Design Document: pilares, core loop, mecánicas, narrativa, niveles, arte, audio, UI y alcance |
| `index.html` | Landing page (el escaparate): logline, historia, características, sección legal, Muro de Honor y botón JUGAR |
| `naves/` | El juego NOOB SWARM (Phaser 3) y su biblia de lore (`LORE.md`) |
| `docs/` | Diagramas y capturas del GDD |
| `.github/workflows/` | CI/CD: revisa el juego en cada push y lo publica en itch.io cuando está configurado |
| `neon-swarm/` | Versión anterior del juego (NEON SWARM) |
| `imagenes/` | Capturas del juego usadas en la landing page |

## Lore

La historia, los personajes, los cinco mundos y la resonancia ludonarrativa están en [`naves/LORE.md`](naves/LORE.md).

## Ejecutar en local

```bash
python -m http.server 8000
```

Luego abre http://localhost:8000/ en el navegador.

## Aviso

Proyecto estudiantil independiente. No está afiliado, patrocinado ni respaldado por Roblox Corporation ni por The LEGO Group. Las ilustraciones de `docs/arte/` se generaron con Google Gemini (IA) y se retocaron para quitar el texto de marca que aparecía en la portada.
