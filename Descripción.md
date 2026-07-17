# Descripción de la propuesta

En esta sección se describe el funcionamiento general del videojuego, sus principales mecánicas, la metodología de desarrollo adoptada por el equipo y la implementación del modo multijugador.

---

# Índice

- [Descripción general](#descripción-general)
- [Movimiento y controles](#movimiento-y-controles)
- [Sistema de combate](#sistema-de-combate)
- [Enemigos y oleadas](#enemigos-y-oleadas)
- [Experiencia y subida de nivel](#experiencia-y-subida-de-nivel)
- [Objetos pasivos y cofres](#objetos-pasivos-y-cofres)
- [Recursos y progresión permanente](#recursos-y-progresión-permanente)
- [Personajes](#personajes)
- [Escenarios](#escenarios)
- [Modo multijugador cooperativo](#modo-multijugador-cooperativo)
- [Finalización de la partida](#finalización-de-la-partida)
- [Tácticas de trabajo](#tácticas-de-trabajo)
- [Modalidad en red](#modalidad-en-red)
- [Testeo de la modalidad en red](#testeo-de-la-modalidad-en-red)

---

# Descripción general

Al comenzar una partida, el jugador seleccionará un personaje y un escenario. Una vez dentro del mapa, visualizará a su personaje desde una vista superior, desplazándose libremente por el escenario mientras evita a los enemigos que aparecerán constantemente desde puntos de generación establecidos.

La interfaz mostrará información relevante para la partida, incluyendo la vida del personaje, el nivel alcanzado, la experiencia acumulada, el tiempo transcurrido desde el inicio de la partida, la cantidad de enemigos eliminados, el oro, las monedas plateadas, las armas obtenidas junto a su nivel y los objetos pasivos.

<p align="right"><a href="#índice"> Volver al índice</a></p>

---

# Movimiento y controles

El movimiento del personaje se realizará mediante las teclas **W, A, S y D**.

Los menús podrán recorrerse utilizando el cursor del mouse y seleccionando las opciones mediante clic izquierdo.

La tecla **ESC** permitirá pausar la partida y acceder al menú de pausa.

En caso de implementarse las habilidades activas contempladas dentro del alcance esperado, estas podrán activarse mediante una tecla específica asignada por defecto.

Cuando el jugador suba de nivel o abra un cofre, la selección de recompensas se realizará mediante el mouse, pausando la partida hasta seleccionar una mejora.

<p align="right"><a href="#índice"> Volver al índice</a></p>

---

# Sistema de combate

El combate estará basado en ataques automáticos.

Cada personaje realizará ataques de forma periódica sin necesidad de apuntar manualmente, permitiendo que el jugador concentre su atención en el desplazamiento y en la toma de decisiones respecto a la progresión del personaje.

Cada personaje contará con una probabilidad propia de realizar ataques críticos, los cuales infligen un daño mayor al normal.

A lo largo de la partida podrán obtenerse nuevas armas o mejorar las ya equipadas. Las mejoras permitirán incrementar atributos como el daño, la velocidad de ataque o el alcance.

<p align="right"><a href="#índice"> Volver al índice</a></p>

---

# Enemigos y oleadas

Los enemigos aparecerán continuamente durante toda la partida e intentarán acercarse al jugador para infligir daño mediante contacto.

La dificultad aumentará progresivamente mediante dos mecanismos:

- Incremento de la cantidad de enemigos generados.
- Mejora gradual de sus estadísticas.

Existirán tres categorías principales de enemigos:

- Enemigos básicos.
- Jefes o mini-jefes.
- La **Muerte**, enemigo especial que aparece al finalizar el tiempo.

La aparición de jefes supondrá un aumento temporal de la dificultad y ofrecerá mayores recompensas.

<p align="right"><a href="#índice"> Volver al índice</a></p>

---

# Experiencia y subida de nivel

La experiencia será obtenida automáticamente al eliminar enemigos.

Cada nivel requerirá una mayor cantidad de experiencia que el anterior.

Al subir de nivel, el juego se pausará temporalmente y se mostrará un menú con distintas recompensas entre las cuales el jugador deberá seleccionar una.

Las recompensas podrán incluir:

- Nuevas armas.
- Mejoras para armas existentes.
- Objetos pasivos.

<p align="right"><a href="#índice"> Volver al índice</a></p>

---

# Objetos pasivos y cofres

Los objetos pasivos proporcionarán beneficios permanentes durante la partida.

Durante la partida podrán obtenerse cofres como recompensa.

Al abrirlos, el jugador recibirá mejoras adicionales para sus armas u objetos pasivos mediante una interfaz específica.

<p align="right"><a href="#índice"> Volver al índice</a></p>

---

# Recursos y progresión permanente

Los enemigos podrán dejar:

- Oro.
- Monedas plateadas.

El oro permitirá adquirir objetos durante la partida.

Las monedas plateadas podrán utilizarse en la tienda principal para desbloquear personajes y mejoras permanentes.

De esta forma, aunque una partida termine en derrota, el jugador conservará parte de su progreso.

<p align="right"><a href="#índice"> Volver al índice</a></p>

---

# Personajes

Inicialmente estarán disponibles dos personajes jugables.

Cada uno contará con atributos diferenciados y un arma exclusiva.

Una vez desbloqueada, dicha arma podrá ser utilizada por el resto de los personajes.

<p align="right"><a href="#índice"> Volver al índice</a></p>

---

# Escenarios

El juego contará inicialmente con dos escenarios diferenciados.

Cada mapa presentará una ambientación propia y un conjunto particular de enemigos.

<p align="right"><a href="#índice"> Volver al índice</a></p>

---

# Modo multijugador cooperativo

El juego podrá jugarse de manera cooperativa entre dos personas.

Ambos jugadores compartirán la misma partida en tiempo real.

Las acciones sincronizadas incluirán:

- Movimiento.
- Enemigos.
- Recursos.
- Cofres.
- Experiencia.
- Derrota y reaparición.

En el modo cooperativo:

- La dificultad aumentará.
- La experiencia será compartida.
- El equipamiento disponible será compartido.
- El oro y las monedas plateadas serán individuales.

Cuando un jugador sea derrotado, el otro deberá sobrevivir un tiempo determinado para permitir su reaparición.

Si ambos son derrotados simultáneamente, la partida finalizará.

<p align="right"><a href="#índice"> Volver al índice</a></p>

---

# Finalización de la partida

Una partida podrá finalizar de dos maneras:

- Derrota de todos los jugadores.
- Supervivencia hasta la aparición de la **Muerte**.

Al finalizar se mostrará una pantalla de Game Over con estadísticas de la partida.

<p align="right"><a href="#índice"> Volver al índice</a></p>

---

# Tácticas de trabajo

## Metodología de desarrollo

El desarrollo será incremental, priorizando siempre el alcance mínimo.

## Herramientas de trabajo

- Git y GitHub
- Trello
- Tiled
- LibGDX

## Organización de tareas

Se utilizará un tablero Kanban dividido en:

- Pendiente
- En desarrollo
- En revisión
- Finalizado

## División inicial de tareas

- Valentino Cullari → Sistema de armas y pasivas.
- Juan Pablo Ali Cigno → Movimiento del jugador y enemigos.
- Alexis Daraio → HUD y sistema inicial de niveles.

La distribución podrá modificarse según las necesidades del proyecto.

## Planificación por etapas

1. Movimiento.
2. Enemigos.
3. Combate.
4. Sistema de niveles.
5. Cofres.
6. Interfaz.
7. Cooperativo.
8. Reaparición.
9. Apartado audiovisual.
10. Pruebas y optimización.

<p align="right"><a href="#índice"> Volver al índice</a></p>

---

# Modalidad en red

El modo cooperativo utilizará una arquitectura **Cliente-Servidor**.

El servidor será responsable de mantener el estado principal de la partida.

Los clientes enviarán las acciones realizadas por los jugadores.

El servidor procesará dichas acciones y sincronizará continuamente el estado actualizado con ambos clientes.

El objetivo mínimo será permitir partidas cooperativas para dos jugadores mediante una red LAN.

Como alcance deseable se evaluará extender el funcionamiento a Internet.

<p align="right"><a href="#índice"> Volver al índice</a></p>

---

# Testeo de la modalidad en red

Las pruebas se realizarán utilizando dos clientes conectados a un servidor.

Las etapas de prueba serán:

| Etapa | Aspecto |
|-------|---------|
| 1 | Conexión cliente-servidor |
| 2 | Movimiento |
| 3 | Enemigos |
| 4 | Combate |
| 5 | Progresión |
| 6 | Cooperativo |
| 7 | Rendimiento |

El orden de las pruebas seguirá una metodología incremental, validando primero los sistemas fundamentales y luego incorporando funcionalidades más complejas.

---
**Anterior sección:** [Introducción](Introducción)

**Siguiente sección:** [Aportes](Aportes)

**Volver al inicio:**[Inicio](Home)