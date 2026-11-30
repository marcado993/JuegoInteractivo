# NOOB SWARM · Game Design Document

**Versión 1.0 · 30 de noviembre de 2026 · Curso 2026B-Sof-Jueg-Gr3**

![Portada de NOOB SWARM: la nave del Noob se enfrenta al enjambre de ladrillos corruptos](docs/arte/portada.jpg)

## Índice

1. [Portada y ficha técnica](#1-portada-y-ficha-técnica)
2. [Pilares de diseño y experiencia](#2-pilares-de-diseño-y-experiencia-mda)
3. [Core loop y mecánicas](#3-core-loop-y-mecánicas)
4. [Narrativa, mundo y personajes](#4-narrativa-mundo-y-personajes)
5. [Niveles y progresión](#5-diseño-de-niveles-y-progresión)
6. [Arte, audio y UI/UX](#6-dirección-de-arte-audio-y-uiux)
7. [Alcance técnico y producción](#7-alcance-técnico-y-plan-de-producción)

---

## 1. Portada y ficha técnica

| Campo | Definición |
|---|---|
| **Título** | NOOB SWARM |
| **Integrante y roles** | Luis Guerrero: diseño, programación, narrativa, arte y audio (proyecto individual) |
| **Género** | Shooter de arena 2D con vista cenital, disparo automático y progresión persistente |
| **Plataforma** | Web HTML5 en escritorio y celular (GitHub Pages e itch.io) |
| **Público objetivo** | De 10 años en adelante. Jugadores casuales de juegos de bloques que buscan partidas de 3 a 10 minutos; estudiantes de software |
| **Estilo visual** | 2D vectorial de juguete: ladrillos con tachuelas, colores planos y contorno grueso |
| **Controles** | Teclado o pantalla táctil |
| **Jugar** | https://marcado993.github.io/JuegoInteractivo/naves/ |
| **Página en itch.io** | https://marcado993.itch.io/noob-swarm |
| **Código** | https://github.com/marcado993/JuegoInteractivo |

### Elevator pitch

> NOOB SWARM es un shooter de arena donde un piloto novato maneja una nave de ladrillos contra un enjambre de bloques corruptos.
> La nave dispara sola: tú esquivas, juntas monedas y, cada vez que caes, vuelves más fuerte hasta derrocar al Rey Ladrillo.

---

## 2. Pilares de diseño y experiencia (MDA)

### Tres reglas innegociables

| # | Pilar | Regla que obliga | Qué descarta |
|---|---|---|---|
| 1 | **Esquivar es jugar** | La habilidad está en posicionarse y usar el dash. El disparo es siempre automático. | Apuntado manual, recarga de munición, combos de botones |
| 2 | **Cada ¡OOF! suma** | Morir nunca borra monedas, mejoras, naves ni récord. | Vidas limitadas, pérdida de inventario, pagar por revivir |
| 3 | **Legible de un vistazo** | Cada enemigo se reconoce por color, forma y movimiento antes de que llegue. | Enemigos que solo se diferencian por sus números, efectos que tapen la pantalla |

### De la mecánica a la emoción

| Mecánica | Dinámica que provoca | Estética (emoción) |
|---|---|---|
| Disparo automático y dash con invulnerabilidad | Bailar alrededor de la horda y atravesar balas en el momento justo | **Desafío** (principal) |
| Monedas que se conservan y la Fábrica | “Una partida más” para comprar la siguiente mejora | **Progreso y dominio** |
| Oleadas cortas, pausa de 2,4 s y jefe cada 5 | La presión sube, afloja y vuelve a subir | **Tensión** |
| Enemigos con nombre de bug, Capitana Compila y el grito ¡OOF! | Perder se siente como un chiste y no como un castigo | **Humor y fantasía** |

---

## 3. Core loop y mecánicas

### Bucle principal

```mermaid
flowchart LR
    A([1 · Esquivar y disparar]) --> B([2 · Recoger monedas])
    B --> C([3 · Limpiar la ola])
    C --> D([4 · Mejorar en la Fábrica])
    D --> A
    A -- vida en 0 --> E([¡OOF!])
    E -- se conserva todo --> D
```

| Escala | Qué hace el jugador |
|---|---|
| **Segundo a segundo** | Se mueve para mantener distancia, usa el dash para cruzar balas y pasa sobre las monedas |
| **Minuto a minuto** | Limpia olas cada vez más grandes, cobra el bono y decide qué comprar |
| **Sesión** | Intenta llegar más lejos que su récord; cada 5 olas vence a un jefe y entra a un mundo nuevo |

### Tabla de mecánicas

| Mecánica | Input | Regla | Feedback al jugador |
|---|---|---|---|
| Movimiento | Flechas o WASD · arrastrar el dedo | Velocidad según la nave (280 a 340 px/s), +6 % por nivel de Velocidad. No sale de la arena | La nave gira hacia su objetivo y deja estela naranja |
| Dash | Espacio · botón DASH | Impulso de 170 ms a 840 px/s, invulnerable 260 ms, recarga de 900 ms | Partículas cian, sonido de impulso y barra de recarga |
| Disparo automático | Ninguno | Apunta al enemigo más cercano a 480 px o menos. Daño 1 + 0,5 por nivel de Daño. Cadencia de 160 a 270 ms según la nave, −8 % por nivel | Balas amarillas, destello blanco en el enemigo y sonido |
| Recibir daño | Ninguno | Resta vida según el atacante y da 900 ms de invulnerabilidad. Reinicia el combo | Sacudida, destello rojo, sonido “oof” y parpadeo |
| Monedas | Tocar o acercarse | Cada baja suelta monedas. El imán atrae desde 110 px, +60 por nivel. Desaparecen a los 14 s | “+N” flotante y doble campanilla |
| Combo | Ninguno | Cada baja suma. Se rompe a los 2,6 s sin bajas o al recibir daño. Multiplica monedas: ×1, ×2 desde 8 y ×3 desde 16 | Texto “COMBO N · MONEDAS xM” |
| Curación | Tocar bloque verde | +12 de vida. Cae con 12 % de probabilidad (siempre en el Tanque) y dura 9 s | “+12 vida”, partículas verdes y sonido |
| Bono de ola | Ninguno | Al limpiar la ola: 15 × número de ola en monedas y +15 de vida | Cartel “OLA SUPERADA” y fanfarria |
| La Fábrica (tienda) | E y teclas 1 a 5 · botón $ | Detiene la acción. Se compran mejoras o naves con monedas | Sonido de compra o de error; precio en rojo si no alcanza |
| Pausa | P o ESC · botón II | Congela física y temporizadores. Permite abrir Fábrica, historia o salir al menú | Menú de pausa y música atenuada |
| Historia | H | Abre cuatro páginas: origen, personajes, enemigos y mundos | Visor con navegación |

![La Fábrica: cinco mejoras y seis naves](docs/capturas/04-fabrica.png)

### Economía: mejoras

| Mejora | Efecto por nivel | Costos por nivel (monedas) |
|---|---|---|
| Daño | +0,5 de daño | 60 · 120 · 220 · 380 · 600 · 900 |
| Cadencia | −8 % entre disparos | 60 · 120 · 220 · 380 · 600 |
| Vida máxima | +20 de vida | 50 · 100 · 180 · 300 · 480 |
| Velocidad | +6 % | 50 · 100 · 180 · 300 |
| Imán de monedas | +60 px de alcance | 40 · 90 · 160 · 260 |

### Naves

| Nave | Costo | Vida | Velocidad | Balas por disparo | Cadencia (ms) |
|---|---:|---:|---:|---:|---:|
| Nave Noob | 0 | 100 | 300 | 1 | 260 |
| Rayo Rojo | 200 | 100 | 340 | 2 | 240 |
| Tanque Verde | 450 | 160 | 280 | 3 | 270 |
| Dorada | 900 | 130 | 320 | 3 | 200 |
| Cósmica | 1600 | 150 | 330 | 5 | 220 |
| Arcoíris | 3000 | 200 | 340 | 5 | 160 |

### Victoria, derrota y qué pasa al fallar

| Situación | Condición | Resultado |
|---|---|---|
| **Victoria** | Limpiar la ola 25 (derrotar al Rey Ladrillo Supremo) | Pantalla “¡BASEPLATE SALVADA!” y modo infinito opcional |
| **Derrota** | La vida llega a 0 | Pantalla “¡OOF!” con ola alcanzada, monedas, bajas, récord y un consejo de la Capitana |
| **Reintento** | Espacio o tocar la pantalla | Se empieza en la ola 1 **conservando** monedas, mejoras, naves y récord |
| **Abandonar** | Pausa → Menú principal | Se pierde la ola en curso; el progreso queda guardado |

![Pantalla de derrota](docs/capturas/06-game-over.png)

---

## 4. Narrativa, mundo y personajes

### Premisa

![El Maestro Brick pulsa DEPLOY y nace el Glitch](docs/arte/deploy.jpg)

La **Baseplate Galáctica** era un universo de ladrillos perfecto, construido por el Maestro Brick. Un viernes a las 5:59 de la tarde, el Maestro pulsó DEPLOY sin probar nada (“funciona en mi computadora”). De ese error nació el **Glitch**, que corrompe cada ladrillo, le pinta una cara de enojado y lo multiplica. El propio Maestro quedó atrapado y se convirtió en el **Rey Ladrillo**.

La Academia de Pilotos Debug cayó y los veteranos se rindieron porque querían ganar a la primera. Solo queda un alumno en el hangar: **el Noob**, el peor de su promoción, con una nave de ladrillos y una idea simple: fallar, aprender, mejorar y volver a intentarlo. La biblia completa está en [`naves/LORE.md`](naves/LORE.md).

### Protagonista y apoyos

![El Noob y la Capitana Compila en el hangar de la Academia](docs/arte/personajes.jpg)

| Personaje | Rol | Motivación | Qué hace en el juego |
|---|---|---|---|
| **El Noob** | Protagonista jugable | Demostrar que se puede aprender a base de intentos | Se mueve, hace dash y dispara automáticamente. Grita ¡OOF! al caer |
| **Capitana Compila** | Mentora holográfica | Que el Noob no se rinda como los demás | Da un consejo en la derrota y cierra la victoria |
| **La Fábrica Automática** | Tienda | Seguir produciendo aunque no quede nadie | Cambia monedas por mejoras y naves |

### Enemigos: cada uno es un bug real

Todos aparecen entre 520 y 640 px de la nave, con 0,4 s de gracia sin causar daño. En las fórmulas, *n* es el número de ola.

| Enemigo (bug) | Desde | Vida | Velocidad (px/s) | Daño | Comportamiento | Monedas |
|---|---|---|---|---|---|---|
| **Bug Menor** (rojo) | Ola 1 | 1 + ⌊n/4⌋ | 105 + 4n | 15 | Persigue en línea recta y se rompe al chocar | 3 |
| **Condición de Carrera** (morado) | Ola 2 | 1 + ⌊n/6⌋ | 215 + 4n | 10 | Embiste a gran velocidad y se rompe al chocar | 5 |
| **Deuda Técnica** (naranja) | Ola 3 | 6 + ⌊n/3⌋ | 65 + 4n | 30 | Lento y resistente; al chocar rebota y sigue vivo | 15 |
| **Spam** (verde azulado) | Ola 4 | 3 + ⌊n/4⌋ | 95 + 4n | 15 choque · 12 bala | Se acerca hasta 330 px, retrocede a menos de 240, orbita y dispara cada 1,9 s | 8 |

**Jefe, el Rey Ladrillo** (cada 5 olas): vida 40 + 6n, velocidad 55 + 2n. Avanza hasta 220 px de la nave. Cada 2,4 s lanza 12 balas en círculo (rotando el ángulo) y cada 1,6 s una triple dirigida; cada bala quita 12. Al caer suelta 14 monedas de valor 15 + n.

| Concepto | En el juego |
|---|---|
| ![Arte conceptual del Rey Ladrillo](docs/arte/rey.jpg) | ![El Rey Ladrillo con su barra de vida](docs/capturas/03-jefe.png) |

### Resonancia ludonarrativa

La historia y la mecánica dicen lo mismo, y es lo que se aprende en ingeniería de software:

| En el juego | En el desarrollo |
|---|---|
| Caer y gritar ¡OOF! | Un test que falla |
| Comprar una mejora | Corregir el defecto |
| Volver a intentarlo | Volver a ejecutar las pruebas |
| Jefe cada 5 olas | Prueba de integración |
| El Glitch nace de un deploy sin pruebas | Por qué existen las pruebas y el CI/CD |

---

## 5. Diseño de niveles y progresión

### Estructura de escenas

```mermaid
flowchart LR
    W1[Mundo 1<br/>Baseplate Alfa<br/>olas 1-5] --> W2[Mundo 2<br/>Nebulosa Lag<br/>6-10]
    W2 --> W3[Mundo 3<br/>Cinturón 404<br/>11-15]
    W3 --> W4[Mundo 4<br/>Servidor Caído<br/>16-20]
    W4 --> W5[Mundo 5<br/>El Núcleo<br/>21-25]
    W5 --> V((Victoria))
    V --> I[Modo infinito]
```

El juego usa **una sola arena** de 2400 × 1800 px. Cada mundo cambia el color del cielo, el nombre y el jefe, y sube los números. Así el alcance es realista y la dificultad se controla con datos.

### Curva de dificultad

| Mundo | Objetivo | Novedad o reto que introduce | Tamaño de grupo | Jefe (vida) |
|---|---|---|---|---|
| 1 · Baseplate Alfa | Aprender y sobrevivir | Ola 1: moverse; ola 2: corredor; ola 3: tanque; ola 4: balas enemigas | 1 a 2 | Rey Ladrillo 1.0 (70) |
| 2 · Nebulosa Lag | Dominar el dash | Grupos de 3 y enemigos más veloces que obligan a esquivar | 3 a 4 | Rey Ladrillo 2.0 Turbo (100) |
| 3 · Cinturón 404 | Invertir en la Fábrica | La vida enemiga sube y desde la ola 13 aparecen grupos cada 300 ms (el mínimo) | 4 a 6 | Emperador 404 (130) |
| 4 · Servidor Caído | Controlar el espacio | Varios artilleros a la vez: las balas cruzan desde distintos lados | 6 a 7 | El Glitch Original (160) |
| 5 · El Núcleo | Rematar | Grupos de hasta 9 y hasta 60 enemigos vivos | 8 a 9 | Rey Ladrillo Supremo v∞ (190) |

| Regla de oleada | Fórmula |
|---|---|
| Enemigos por ola normal | 8 + 5n |
| Enemigos en ola de jefe | 6 + 2n, más el jefe |
| Enemigos por grupo | 1 + ⌊n/3⌋ |
| Intervalo entre grupos | máx(300, 800 − 40n) ms |
| Máximo simultáneo | 60 |

### Greybox de la arena

![Mapa de la arena: inicio, anillo de aparición, enemigos, jefe, coleccionables y meta](docs/mapa-nivel.svg)

**Ejemplo, ola 5:** el jugador empieza en el centro con 16 enemigos en camino y el Rey Ladrillo 1.0. Mientras esquiva el círculo de 12 balas con el dash, recoge monedas de los enemigos menores. Al derrotar al jefe llueven monedas y comienza el Mundo 2.

---

## 6. Dirección de arte, audio y UI/UX

### Arte

**Estilo:** 2D vectorial de juguete. Todo se construye con ladrillos con tachuelas, sombra inferior, brillo superior y contorno oscuro. Los enemigos tienen cara de enojados para leerse como amenaza sin violencia realista. Tipografía: **Fredoka**.

![Paleta de cinco colores](docs/paleta.svg)

### Moodboard

| Héroe y acción | Villano | Origen del conflicto |
|---|---|---|
| ![Referencia: la nave azul del Noob rodeada de ladrillos enojados](docs/arte/portada.jpg) | ![Referencia: el Rey Ladrillo entre fallos digitales morados](docs/arte/rey.jpg) | ![Referencia: la grieta morada del Glitch en la sala de control](docs/arte/deploy.jpg) |
| Azul contra una horda cálida: el héroe se distingue siempre | Silueta enorme, corona dorada y morado de corrupción: peligro | Atardecer cálido roto por morado: el error invade lo que funcionaba |

Imágenes de referencia generadas con Google Gemini (IA). Dentro del juego el arte se dibuja por código.

![Partida: la nave esquiva enemigos y recoge monedas](docs/capturas/02-partida.png)

### Audio

Todo el audio se sintetiza en tiempo real con WebAudio, sin archivos.

**Música:** synth espacial a 128 BPM, progresión La menor, Fa, Do, Sol. Capas: ola 1 bombo, platillo y bajo; desde la ola 2 arpegio; desde la ola 4 caja y acordes. Baja de volumen en pausa y se detiene al morir.

| Efecto | Cuándo suena | Carácter |
|---|---|---|
| Disparo | Cada ráfaga | Clic agudo muy suave |
| Baja | Enemigo destruido | Golpe grave descendente |
| Daño (“oof”) | La nave recibe un golpe | Dos tonos que caen |
| Moneda | Al recoger | Doble campanilla |
| Curación | Bloque verde | Tono ascendente |
| Dash | Impulso | Barrido ascendente |
| Ola | Empieza una ola | Tres notas hacia arriba |
| Jefe | Aparición y ráfaga circular | Alarma grave |
| Victoria | Ola o jefe superado | Fanfarria de cuatro notas |
| Derrota | Fin de partida | Tres notas que se apagan |
| Compra / error | Fábrica | Campanilla / zumbido |

### UI y HUD

![Boceto del HUD con doce elementos numerados](docs/boceto-hud.svg)

| Pantalla | Contenido |
|---|---|
| Menú principal | Título, premisa en una línea, controles, récord, monedas, acceso a historia |
| HUD de juego | Mundo y ola, vida, monedas, recarga del dash, minimapa, combo, vida del jefe |
| Pausa | Continuar, Fábrica, historia, menú principal |
| Fábrica | Cinco mejoras con nivel y precio, seis naves, estadísticas de la nave actual |
| Game over | Ola, monedas, bajas, récord, consejo y botón de reintento |
| Victoria | Resumen y paso al modo infinito |

```mermaid
flowchart TD
    M[Menú principal] -->|primera vez| H[Historia]
    H --> J[Juego]
    M --> J
    J <-->|P / ESC| P[Pausa]
    J <-->|E| F[La Fábrica]
    J -->|vida 0| O[Game over]
    O -->|Espacio| J
    J -->|ola 25| V[Victoria]
    V --> J
    P -->|Q| M
```

| Menú | Pausa |
|---|---|
| ![Menú principal](docs/capturas/01-menu.png) | ![Menú de pausa](docs/capturas/05-pausa.png) |

**Accesibilidad:** los enemigos se distinguen por forma además de color, se puede silenciar con M y todo funciona con una mano en pantalla táctil. Pendiente: opción para reducir sacudidas y destellos.

---

## 7. Alcance técnico y plan de producción

### Motor y herramientas

| Área | Elección |
|---|---|
| Motor | Phaser 3.80.1 (Arcade Physics), JavaScript, cargado por CDN |
| Gráficos | Texturas dibujadas por código al iniciar |
| Audio | WebAudio: efectos y secuenciador propios |
| Guardado | `localStorage` del navegador |
| Repositorio | GitHub: `marcado993/JuegoInteractivo` |
| Publicación | GitHub Pages e itch.io |
| CI/CD | GitHub Actions con butler (revisa el juego en cada push; publica en itch.io al guardar la API key) |
| Asistencia con IA | Claude (Anthropic) como ayuda de programación y redacción; Google Gemini para las ilustraciones de referencia |

### Matriz MoSCoW

| Prioridad | Contenido | Estado |
|---|---|---|
| **Must have** | Movimiento y dash, disparo automático, cuatro enemigos, jefe, 25 olas, victoria y derrota, HUD, Fábrica, guardado, pausa | Implementado |
| **Must have** | Página web del juego y publicación en GitHub Pages | Implementado |
| **Should have** | Página del juego en itch.io | Implementado |
| **Should have** | Publicación automática en itch.io (falta la API key) | Pendiente |
| **Should have** | Ajuste de dificultad con pruebas de jugadores | Pendiente |
| **Should have** | Control de volumen y opción para reducir sacudidas | Pendiente |
| **Could have** | Un patrón de ataque distinto para cada jefe | Futuro |
| **Won’t have** | Multijugador, cuentas o servidor, compras reales, anuncios, 3D, cinemáticas | Fuera de alcance |

### Hitos

| Fecha (2026) | Hito | Estado |
|---|---|---|
| 28 oct | Primer prototipo Phaser publicado (NEON SWARM) | Hecho |
| 4 nov | NOOB SWARM: naves, enemigos, jefe y Fábrica | Hecho |
| 18 nov | Lore completo, landing page y diapositivas del taller T.05 | Hecho |
| 30 nov | GDD, pausa y condición de victoria | Hecho |
| 30 nov | Página del juego en itch.io | Hecho |
| Siguiente | Pruebas con jugadores y publicación automática | Pendiente |

### Riesgos

| Riesgo | Impacto | Respuesta |
|---|---|---|
| La dificultad no se ha probado con suficientes personas | Frustración o aburrimiento | Observar a cinco jugadores y ajustar fórmulas de oleada |
| Muchos enemigos en celulares modestos | Caídas de rendimiento | Tope de 60 enemigos; reducirlo si hace falta |
| Dependencia del CDN | El juego no carga sin conexión o si el CDN falla | Incluir Phaser en el repositorio |
