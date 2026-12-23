# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Clon del arcade Asteroids en canvas HTML5 y JavaScript (ES6+), sin dependencias, bundler ni `package.json`. Demo publicada: https://klerith.github.io/claude-asteroids/

Los textos de la interfaz, los comentarios del código y la documentación están en español.

## Comandos

- Ejecutar: abrir `index.html` en el navegador, o `npx serve .` y visitar http://localhost:3000
- Comprobar sintaxis: `node --check game.js`

No hay build, linter ni tests. Los cambios de comportamiento se verifican jugando en el navegador.

## Arquitectura

Toda la lógica vive en `game.js`, cargado como script clásico (sin módulos) desde `index.html`.

- **Bucle:** `loop` calcula `dt` en segundos (con tope de 0.05), llama a `update(dt)` y luego a `draw()`. Velocidades y temporizadores se expresan por segundo. La excepción es `DRAG` de la nave, que se aplica por frame, así que la frenada depende de la tasa de refresco.
- **Estado:** variables globales (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `state`, `deadTimer`, `powerUp`, `destroyed`, `powerUpAt`), inicializadas por `initGame()`.
- **Máquina de estados:** `state` es `'playing'`, `'dead'` (espera de reaparición: asteroides y partículas siguen moviéndose) o `'gameover'` (solo partículas; Espacio reinicia). `update` sale antes de tiempo en los dos últimos.
- **Entidades:** `Bullet`, `Asteroid`, `Ship`, `Particle` y `PowerUp` comparten `update(dt)`, `draw()` y el flag `dead`. Las listas se filtran por `dead` en `update`; no se eliminan elementos mientras se recorren. El orden en `draw()` define las capas.
- **Asteroides:** `RADII`, `SPEEDS` y `POINTS` son tablas indexadas por tamaño (1 a 3; el índice 0 no se usa). Los fragmentos de `split()` se acumulan aparte y se añaden después de resolver las colisiones bala-asteroide.
- **Power-up:** solo existe el Disparo Triple. El asteroide destruido número `powerUpAt` suelta un `PowerUp`, así que sale una vez por partida. `ship.tripleTimer` se inicializa en el constructor y no en `reset()` para conservarlo al pasar de nivel; `killShip()` lo anula.
- **Espacio toroidal:** las posiciones se envuelven con `wrap()` (las partículas no). `dist()` no tiene en cuenta el envolvimiento, por lo que no hay colisiones a través de los bordes.
- **Entrada:** `keys` refleja las teclas mantenidas; `pressed(code)` consume una pulsación única. Una pulsación no consumida queda pendiente: un Espacio pulsado durante `'dead'` dispara al reaparecer.
- **Tamaño:** `W` y `H` (800×600) están duplicados en los atributos del `<canvas>` en `index.html`; hay que cambiar ambos.

## README

`README.md` describe los controles y la puntuación. Su mención de tipos especiales de asteroides (estrella fugaz) no corresponde a nada implementado en `game.js`.
