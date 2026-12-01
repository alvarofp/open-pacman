# SPEC 01 — Cuatro fantasmas con personalidades distintas

> **Estado:** Implementado
> **Depende de:** —
> **Fecha:** 2026-11-29
> **Objetivo:** Añadir cuatro fantasmas con comportamientos de movimiento distintos, donde Blinky persigue agresivamente a Pac-Man.

## Alcance

**Incluye:**

- Reemplazar los 2 fantasmas actuales (`hunter`, `random`) por 4 fantasmas: Blinky, Pinky, Inky y Clyde.
- Definir una personalidad de movimiento distinta para cada fantasma, evaluada en cada intersección.
- Blinky persigue agresivamente a Pac-Man (perseguidor directo).
- Posiciones iniciales fijas de los 4 fantasmas dentro de la pen y salida escalonada por retardo fijo.
- Mantener la mecánica actual de colisión, vidas, reinicio de posiciones y condiciones de victoria/derrota.
- Actualizar el renderizado para identificar visualmente a los 4 fantasmas por su color clásico.

**Fuera de alcance (para futuras specs):**

- Power pellets, modo frightened, comer fantasmas y puntuación por fantasma comido.
- Modos scatter/chase por temporizador global al estilo arcade original.
- Animaciones de muerte, sprites por dirección distintos al estilo arcade, o sonidos.
- IA avanzada fiel al arcade original (bug de Pinky hacia arriba, vector de Inky con Blinky, etc.).
- Nuevos niveles, progresión de dificultad o cambios en el laberinto.

## Modelo de datos

Se modifica `src/js/maze.js` para definir los 4 puntos de inicio:

```js
// maze.js
const GHOST_STARTS = [
  { x: 13, y: 14, kind: 'blinky', exitDelayMs: 0 },
  { x: 14, y: 14, kind: 'pinky',  exitDelayMs: 3000 },
  { x: 12, y: 14, kind: 'inky',   exitDelayMs: 6000 },
  { x: 15, y: 14, kind: 'clyde',  exitDelayMs: 9000 },
];
```

Se amplía el estado de cada fantasma en `src/js/game.js`:

```js
// game.js - forma de cada fantasma en game.ghosts
{
  x: number,           // posición en celdas (puede ser fraccionaria entre celdas)
  y: number,
  dir: 'left' | 'right' | 'up' | 'down',
  speed: number,       // celdas por frame, igual que hoy: 0.1
  kind: 'blinky' | 'pinky' | 'inky' | 'clyde',
  exitDelayMs: number, // retardo antes de salir de la pen
  released: boolean,   // true cuando ya puede salir / ya salió de la pen
  releaseAt: number,   // timestamp absoluto (performance.now) en el que se libera
}
```

`createGame()` y `resetPositions()` calculan `releaseAt = performance.now() + exitDelayMs` y fijan `released = exitDelayMs === 0`.

No se añaden nuevas estructuras globales fuera de `game`. No hay persistencia entre sesiones.

## Plan de implementación

1. **Actualizar definiciones en `src/js/maze.js`.** Reemplazar `GHOST_STARTS` por los 4 fantasmas con `kind` y `exitDelayMs`. Verificación manual: la consola no muestra errores al cargar; `window.GHOST_STARTS` tiene 4 entradas.

2. **Ampliar creación y reinicio de fantasmas en `src/js/game.js`.** En `createGame()` crear 4 fantasmas con los nuevos campos (`released`, `releaseAt`). En `resetPositions()` restaurar posición, dirección `up`, `released` y `releaseAt` según `exitDelayMs`. Verificación manual: al iniciar y tras perder una vida, los 4 fantasmas aparecen en sus celdas de pen.

3. **Implementar la salida escalonada de la pen en `src/js/game.js`.** Añadir lógica para que un fantasma no liberado permanezca dentro de la pen hasta que `performance.now() >= releaseAt`; al liberarse, se marca `released = true` y se le permite atravesar la puerta (tile `3`) para salir hacia arriba. La salida se considera completada cuando el fantasma alcanza una celda fuera de la pen (por ejemplo `y <= 11` alineado). Mientras no esté liberado, elige movimientos válidos dentro de la pen sin cruzar la puerta. Verificación manual: Blinky sale de inmediato; Pinky, Inky y Clyde salen aproximadamente a los 3s, 6s y 9s.

4. **Implementar las 4 personalidades en `src/js/game.js`.** Reemplazar `decideGhost()` por una decisión por `kind`, evaluada solo cuando el fantasma está alineado a celda y en intersección, manteniendo la regla de no reversa salvo callejón:
   - **Blinky (agresivo):** objetivo = celda actual de Pac-Man (`Math.round(pacman.x)`, `Math.round(pacman.y)`). Elige la dirección válida que minimiza la distancia Manhattan al objetivo.
   - **Pinky:** objetivo = celda de Pac-Man adelantada 4 celdas en la dirección actual de Pac-Man (`pacman.dir`). Simplificación: sin el bug clásico hacia arriba; si la dirección es nula, usa la celda actual de Pac-Man. Minimiza distancia Manhattan.
   - **Inky:** en cada intersección elige una dirección aleatoria válida entre las opciones sin reversa (si no hay, permite reversa). Comportamiento impredecible.
   - **Clyde:** calcula distancia Manhattan entre su celda y la celda de Pac-Man. Si `dist > 8`, persigue directo como Blinky. Si `dist <= 8`, huye hacia la esquina inferior izquierda objetivo `(1, 29)` minimizando distancia Manhattan a esa esquina.
   En empates de distancia, se mantiene la primera dirección encontrada en el orden de evaluación para comportamiento determinista. Verificación manual: cada fantasma muestra un patrón distinguible en partida.

5. **Actualizar el renderizado en `src/js/render.js`.** Mapear colores por `kind` en lugar de depender solo del índice: Blinky rojo `#ff0000`, Pinky rosa `#ffb8ff`, Inky cian `#00ffff`, Clyde naranja `#ffb852`. Mantener el dibujo actual del cuerpo/ojos. Verificación manual: se ven 4 fantasmas con sus colores clásicos.

6. **Ajuste final y verificación de regresión.** Confirmar que `createGame`, `resetPositions`, colisión, HUD de vidas, ganar/perder y reinicio funcionan igual que antes con 4 fantasmas. Verificación manual: partida completa sin errores de consola.

## Criterios de aceptación

- [ ] Al cargar el juego no hay errores en la consola.
- [ ] Aparecen exactamente 4 fantasmas en la pen al iniciar la partida.
- [ ] Los 4 fantasmas tienen colores distinguibles: Blinky rojo, Pinky rosa, Inky cian, Clyde naranja.
- [ ] Blinky sale de la pen al inicio (retardo 0s) y persigue directamente la posición actual de Pac-Man.
- [ ] Pinky sale tras ~3s y dirige su movimiento hacia 4 celdas por delante de Pac-Man según su dirección.
- [ ] Inky sale tras ~6s y se mueve de forma aleatoria en las intersecciones (sin reversa salvo callejón).
- [ ] Clyde sale tras ~9s; cuando está lejos de Pac-Man (> 8 celdas Manhattan) lo persigue, y cuando está cerca (<= 8) se dirige hacia la esquina `(1, 29)`.
- [ ] Un fantasma no liberado no atraviesa la puerta de la pen antes de su retardo.
- [ ] La colisión entre Pac-Man y cualquiera de los 4 fantasmas resta una vida y reinicia posiciones como antes.
- [ ] Con 0 vidas el estado pasa a `lost`; al comer todos los dots el estado pasa a `won`.
- [ ] Tras perder una vida, los 4 fantasmas vuelven a sus posiciones iniciales y se reaplica la salida escalonada.

## Decisiones

- **Sí:** Reemplazar los 2 fantasmas actuales por 4. El usuario pidió explícitamente 4 fantasmas con comportamientos propios.
- **Sí:** Personalidades "clásicos simplificados". Dan comportamientos distinguibles sin implementar el sistema completo de modos scatter/chase del arcade.
- **Sí:** Blinky como perseguidor agresivo directo a la celda actual de Pac-Man. Cumple el requisito explícito del usuario y reutiliza la idea del `hunter` actual.
- **Sí:** Pinky apunta 4 celdas por delante con simplificación (sin bug de overflow hacia arriba). Mantiene la intención de emboscada con regla fácil de razonar.
- **Sí:** Inky aleatorio en intersecciones. El usuario eligió cambiar Inky/Clyde y aprobó "Inky aleatorio, Clyde tímido"; da variabilidad clara.
- **Sí:** Clyde tímido con umbral Manhattan 8 y esquina objetivo `(1, 29)`. Crea el comportamiento de acercarse/huir que lo distingue del resto.
- **Sí:** Salida escalonada por retardo fijo (0/3/6/9s) con `performance.now()`. Es simple, no depende de dots comidos y es fácil de verificar manualmente.
- **Sí:** Mantener colisión, vidas y ganar/perder como hoy. Limita el alcance a la petición del usuario.
- **No:** Power pellets / modo frightened. Añade estados, sprites, puntuación y reglas extra fuera del alcance pedido.
- **No:** Scatter/chase global por temporizador. Requiere máquina de modos y timings adicionales; se difiere.
- **No:** IA arcade fiel (targeting exacto de Inky con vector de Blinky, bug de Pinky). Complejidad innecesaria para el MVP solicitado.

## Riesgos

| Riesgo | Mitigación |
| --- | --- |
| Los 4 fantasmas se atascan en la puerta o se solapan en la pen | Salida escalonada por retardo; lógica de liberación por fantasma y movimiento dentro de pen hasta `released`. |
| El retardo por `performance.now()` se comporta raro tras pausa implícita del navegador | El MVP no tiene pausa; al volver, los timestamps absolutos hacen que los fantasmas pendientes salgan inmediatamente, lo cual es aceptable. |
| Pinky apunta fuera del grid cuando Pac-Man mira al borde | Acotar el objetivo al rango válido del grid antes de calcular distancia Manhattan. |
| Clyde usa una esquina no transitable | La esquina objetivo `(1, 29)` es celda transitable en el laberinto actual; verificar en implementación. |

## Qué **no** incluye esta spec

- Power pellets, modo frightened ni comer fantasmas.
- Modos scatter/chase por temporizador.
- Cambios de laberinto, nuevos niveles o progresión.
- Sonidos, animaciones nuevas o mejoras visuales más allá del color por fantasma.
- Persistencia de puntuaciones o configuración.

Cada uno de esos puntos, si se aborda, irá en su propia spec.
