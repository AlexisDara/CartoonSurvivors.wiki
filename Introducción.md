# Introducción

Esta sección presenta la visión general del proyecto, los objetivos propuestos, las tecnologías que serán utilizadas y el alcance previsto para el desarrollo del videojuego.

---

## Índice

- [Descripción](#descripción)
- [Objetivo](#objetivo)
- [Tecnologías a utilizar](#tecnologías-a-utilizar)
- [Alcance mínimo](#alcance-mínimo)
- [Alcance esperado](#alcance-esperado)
- [Alcance deseable](#alcance-deseable)

---

## Descripción

El proyecto consiste en el desarrollo de un videojuego de supervivencia y acción en 2D inspirado en el género **Roguelite**, con cámara de vista superior (*top-down*). La propuesta toma como referencia los títulos **Vampire Survivors** y **Megabonk**, adoptando mecánicas centradas en la supervivencia frente a grandes cantidades de enemigos, la progresión constante del personaje y la toma de decisiones estratégicas durante cada partida.

Además, se incorporará un sistema multijugador cooperativo para hasta dos jugadores, permitiendo afrontar los desafíos en equipo y promoviendo la coordinación y la complementariedad entre los personajes.

Los jugadores deberán enfrentarse a oleadas continuas de enemigos e intentar sobrevivir durante un tiempo determinado. Una vez alcanzado ese límite, los jugadores serán eliminados por un enemigo invencible que marcará el fin de la partida. Esto no significa que pierdan, sino que lograron superar el escenario.

A medida que avance la partida, la dificultad aumentará progresivamente mediante la mejora de las estadísticas enemigas y el incremento de la cantidad de apariciones, obligando a los jugadores a adaptar constantemente sus estrategias para mantenerse con vida.

Durante cada partida, los jugadores obtendrán experiencia, oro y una baja probabilidad de conseguir monedas plateadas al derrotar enemigos. La experiencia permitirá subir de nivel y mejorar sus armas, mientras que el oro podrá utilizarse para adquirir objetos pasivos que incrementen sus posibilidades de supervivencia. Por su parte, las monedas plateadas servirán para acceder a la tienda de mejoras permanentes disponible en el menú de inicio.

El jugador comenzará con un personaje predefinido y podrá adquirir nuevos personajes en la tienda utilizando monedas plateadas y cumpliendo determinados requisitos, como completar un nivel específico. Cada personaje contará con un arma propia que se desbloqueará al obtener dicho personaje y, una vez desbloqueada, podrá ser utilizada también por los demás personajes del juego.

<p align="right"><a href="#índice">⬆ Volver al índice</a></p>

---

## Objetivo

Desarrollar un videojuego de supervivencia y acción en 2D, con perspectiva de vista superior (*top-down*), inspirado en el género Roguelite, utilizando el lenguaje **Java** y el framework **LibGDX**.

El juego contará con un modo multijugador cooperativo para hasta dos jugadores, quienes deberán enfrentarse a oleadas continuas de enemigos y sobrevivir durante un tiempo determinado mediante la obtención de mejoras y la toma de decisiones estratégicas.

El proyecto tiene como finalidad aplicar los conocimientos adquiridos durante la formación técnica, integrando conceptos de programación orientada a objetos, desarrollo de videojuegos, manejo de eventos, gestión de recursos multimedia y sincronización multijugador dentro de una aplicación interactiva de complejidad media-alta.

El género Roguelite se caracteriza por combinar desafíos de alta dificultad y derrotas frecuentes con sistemas de progresión permanente, permitiendo que los jugadores conserven determinadas mejoras o recursos entre partidas y generando una sensación de avance constante.

<p align="right"><a href="#índice">⬆ Volver al índice</a></p>

---

## Tecnologías a utilizar

| Herramienta | Uso |
|-------------|-----|
| **Java 21** | Lenguaje de programación |
| **LibGDX 1.14.2** | Framework para el desarrollo del videojuego |
| **Git y GitHub** | Control de versiones y trabajo colaborativo |
| **Trello** | Organización y seguimiento de tareas |
| **Tiled** | Diseño y edición de mapas |

<p align="right"><a href="#índice">⬆ Volver al índice</a></p>

---

# Alcance mínimo

Corresponde a las funcionalidades indispensables para considerar el proyecto funcional.

## Jugabilidad

- Modo multijugador cooperativo para hasta dos jugadores.
- Sistema de supervivencia basado en oleadas continuas de enemigos.
- Sistema de experiencia y subida de nivel.
  - La experiencia será obtenida automáticamente al eliminar enemigos.
  - La experiencia requerida para alcanzar cada nuevo nivel aumentará progresivamente.
- Sistema de vida y daño para jugador y enemigo.

## Personajes

- Dos personajes jugables.

## Enemigos

- Enemigos básicos que se acercarán al jugador.
- Enemigo invencible **"Muerte"**, que marcará el final de la partida.

## Equipamiento

- Un arma con ataque automático.

## Escenarios

- Un mapa jugable.

## Interfaz

- Menú principal.
- Menú de pausa.
- Menú de configuración.
- Menú de Game Over.
- Contador del tiempo de supervivencia.
- HUD básico con la vida y el nivel del jugador.

<p align="right"><a href="#índice">⬆ Volver al índice</a></p>

---

# Alcance esperado

Incluye las funcionalidades que se espera implementar una vez completado el alcance mínimo.

*(Aquí copiaría exactamente todas las listas del documento: jugabilidad, personajes, enemigos, equipamiento, escenarios, interfaz y apartado audiovisual.)*

<p align="right"><a href="#índice">⬆ Volver al índice</a></p>

---

# Alcance deseable

Corresponde a las funcionalidades adicionales que podrían incorporarse si el tiempo de desarrollo lo permite.

*(Aquí copiaría exactamente la sección "Alcance deseable" del documento.)*

<p align="right"><a href="#índice">⬆ Volver al índice</a></p>

---

## Continuar leyendo

**Siguiente sección:** [Descripción de la propuesta](Descripción-de-la-propuesta)
**Volver al inicio:**[Inicio](Home)