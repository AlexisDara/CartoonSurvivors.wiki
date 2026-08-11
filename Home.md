![alt](url)# Escuela Técnica N° 35 D.E. 18 Ing. Eduardo Latzina

![Logo Escuela Técnica](https://github.com/AlexisDara/CartoonSurvivors/blob/master/imagenes/logo_colegio.png)

**Fecha:** 23/06/26

**Integrantes del grupo de trabajo:**
* Nombre y apellido: Juan Pablo Ali Cigno
* Nombre y apellido: Alexis Daraio
* Nombre y apellido: Valentino Cullari

---

## Índice
1. [Introducción](#1-introducción)
   - [1.1 Objetivo](#11-objetivo)
   - [Tecnologías a utilizar](#tecnologías-a-utilizar)
   - [1.2.1 Alcance mínimo](#121-alcance-mínimo)
   - [1.2.2 Alcance esperable](#122-alcance-esperable)
   - [1.2.3 Alcance deseable](#123-alcance-deseable)
2. [Descripción de la propuesta](#2-descripción-de-la-propuesta)
   - [2.1 Tácticas de trabajo](#21-tácticas-de-trabajo)
   - [2.2 Modalidad en red](#22-modalidad-en-red)
   - [2.3 Testeo de la modalidad en red](#23-testeo-de-la-modalidad-en-red)
3. [Aportes](#3-aportes)
4. [Aprobación](#4-aprobación)

---

## 1 Introducción
El proyecto consiste en el desarrollo de un videojuego de supervivencia y acción en 2D inspirado en el género Roguelite con cámara vista-superior/top-down. La propuesta toma como referencia los títulos “Vampire Survivors” y “Megabonk”, adoptando mecánicas centradas en la supervivencia frente a grandes cantidades de enemigos, la progresión constante del personaje y la toma de decisiones estratégicas durante cada partida. Además, se incorporará un sistema multijugador cooperativo de hasta dos jugadores, permitiendo afrontar los desafíos en equipo y promoviendo la coordinación y la complementariedad entre los personajes.

Los jugadores deberán enfrentarse a oleadas continuas de enemigos e intentar sobrevivir durante un tiempo determinado. Una vez alcanzado ese límite, los jugadores serán eliminados por un enemigo invencible que marcará el fin de la partida. Esto no significa que pierdan, sino que lograron superar el escenario.

A medida que avance la partida, la dificultad aumentará progresivamente mediante la mejora de las estadísticas enemigas y el incremento de la cantidad de apariciones, obligando a los jugadores a adaptar constantemente sus estrategias para mantenerse con vida.

Durante cada partida, los jugadores obtendrán experiencia, oro y una baja probabilidad de conseguir monedas plateadas al derrotar enemigos. La experiencia permitirá subir de nivel y mejorar sus armas, mientras que el oro podrá utilizarse para adquirir objetos pasivos que incrementen sus posibilidades de supervivencia. Por su parte, las monedas plateadas servirán para acceder a la tienda de mejoras permanentes disponible en el menú de inicio.

El jugador comenzará con un personaje predefinido y podrá adquirir nuevos personajes en la tienda utilizando monedas plateadas y cumpliendo determinados requisitos, como completar un nivel específico. Cada personaje contará con un arma propia que se desbloqueará al obtener dicho personaje y, una vez desbloqueada, podrá ser utilizada también por los demás personajes del juego.

### 1.1 Objetivo
Desarrollar un videojuego de supervivencia y acción en 2D, con perspectiva de vista superior (top-down), inspirado en el género Roguelite, utilizando el lenguaje Java y el framework LibGDX. El juego contará con un modo multijugador cooperativo para hasta dos jugadores, quienes deberán enfrentarse a oleadas continuas de enemigos y sobrevivir durante un tiempo determinado mediante la obtención de mejoras y la toma de decisiones estratégicas.

El proyecto tiene como finalidad aplicar los conocimientos adquiridos durante la formación técnica, integrando conceptos de programación orientada a objetos, desarrollo de videojuegos, manejo de eventos, gestión de recursos multimedia y sincronización multijugador dentro de una aplicación interactiva de complejidad media-alta.

El género Roguelite se caracteriza por combinar desafíos de alta dificultad y derrotas frecuentes con sistemas de progresión permanente, permitiendo que los jugadores conserven determinadas mejoras o recursos entre partidas y generando una sensación de avance constante.

### Tecnologías a utilizar
* **Lenguaje:** Java 21.
* **Framework:** LibGDX versión 1.14.2.
* **GitHub**
* **Trello**
* **Tiled**

### 1.2.1 Alcance mínimo
Lo mínimo que se requiere para que el juego funcione.

**Jugabilidad**
* Modo multijugador cooperativo para hasta dos jugadores.
* Sistema de supervivencia basado en oleadas continuas de enemigos.
* Sistema de experiencia y subida de nivel:
  * La experiencia será obtenida automáticamente al eliminar enemigos.
  * La experiencia requerida para alcanzar cada nuevo nivel aumentará progresivamente.
* Sistema de vida y daño para jugador y enemigo

**Personajes**
* Dos personaje jugable

**Enemigos**
* Enemigos básicos que se acercaran al jugador
* Enemigo invencible “Muerte” (marca el fin de la partida)

**Equipamiento**
* Un arma con ataque automático

**Escenarios**
* Un mapa jugable.

**Interfaz**
* Menú principal.
* Menú de pausa.
* Menú de configuración.
* Menú de Game Over.
* Contador del tiempo de supervivencia de la partida.
* HUD básico con la vida y el nivel del jugador

### 1.2.2 Alcance esperable
Lo que nos gustaría implementar dentro del juego.

**Jugabilidad**
* En partidas multijugador, la dificultad aumentará respecto al modo individual mediante un incremento de efectos negativos, tales como una mayor generación de enemigos y una reducción de determinadas bonificaciones obtenidas durante la partida y en la experiencia obtenida.
* Sistema de reaparición de jugadores:
  * Cuando un jugador sea derrotado, el otro deberá sobrevivir durante un tiempo determinado para permitir su reaparición.
  * Durante el período de derrota, el jugador no obtendrá oro.
  * El tiempo necesario para la reaparición aumentará progresivamente según la cantidad de veces que el jugador haya sido derrotado.
  * Si ambos jugadores son derrotados simultáneamente o antes de que finalice el tiempo de reaparición del compañero, la partida finalizará con derrota.
* Incremento progresivo de la dificultad mediante el aumento de la cantidad de enemigos generados y el escalado de sus atributos a medida que transcurre la partida.
* Sistema de mejora de armas y objetos pasivos:
  * Al subir de nivel, el jugador deberá seleccionar una recompensa entre distintas opciones disponibles.
  * Si dispone de espacios libres, podrá elegir entre obtener nuevas armas/objetos pasivos o mejorar las/os actuales.
  * En caso contrario, solamente podrá mejorar el equipamiento ya adquirido.
* Sistema de ataques críticos:
  * Cada personaje contará con una probabilidad propia de realizar ataques críticos.
  * Los ataques críticos infligen un daño mayor al daño base.
* Sistema de drops:
  * Los enemigos tendrán probabilidad de dejar recursos al ser derrotados, estos serán sumados directamente al inventario del jugador.
* Sistema de cofres:
  * Los cofres otorgarán objetos pasivos o mejoras para los ya obtenidos.
* Sistema de equipamiento en multijugador:
  * En el modo individual, el jugador dispondrá de cuatro espacios para armas y cuatro espacios para objetos pasivos.
  * En el modo cooperativo, los jugadores contarán con dos espacios para armas y dos espacios para objetos pasivos.
* Desbloqueo de nuevos escenarios al superar el actual (sobreviviendo hasta la aparición de la “Muerte”).

**Personajes**
* Dos personajes jugables.
* Cada personaje contará con una estadística mejorada que podrá ir aumentando a medida que suban de nivel.

**Enemigos**
* Implementación de tres categorías de enemigos:
  * Enemigos básicos;
  * Jefes;
  * Enemigo invencible (“Muerte”).
* Todos los enemigos contarán con atributos base definidos, tales como vida, velocidad y daño.
* Los atributos de los enemigos aumentarán progresivamente en función del tiempo transcurrido en la partida.
* Los jefes aparecerán de forma periódica durante la partida, serán más fuertes que un enemigo base, pero no contarán con mecánicas especiales.
* La cantidad de enemigos generados aumentará gradualmente conforme avance la partida.

**Equipamiento**
* Cuatro armas diferentes.
* Cuatro objetos pasivos capaces de modificar atributos del jugador.

**Escenarios**
* Dos mapas jugables con ambientación diferenciada.
* Cada escenario contará con su propio conjunto de enemigos.

**Interfaz**
* Indicador de enemigos eliminados.
* Interfaz de subida de nivel y selección de recompensas.
* Interfaz de apertura de cofres.
* Menú de tienda.

**Apartado audiovisual**
* Menú de selección de personaje.
* Menú de selección de mapa.
* Música de fondo durante la navegación por menús y las partidas.
* Efectos de sonido asociados a acciones y eventos relevantes del juego.

### 1.2.3 Alcance deseable
Lo que nos gustaría agregar para hacer el juego bien completo.

**Personajes**
* Incorporación de cuatro personajes adicionales a los disponibles inicialmente.
* Cada nuevo personaje contará con atributos diferenciados y un estilo de juego propio.

**Escenarios**
* Incorporación de cuatro mapas adicionales con ambientación diferenciada.
* Cada escenario podrá incluir variaciones en la distribución de enemigos y en la experiencia de juego.

**Jugabilidad**
* Sistema de logros que recompense al jugador por cumplir objetivos específicos dentro del juego.
* Implementación de una habilidad activa exclusiva para cada personaje.
* Obtención de monedas de plata al derrotar enemigos.
* Tienda en la que se podrán gastar las monedas de plata en mejoras permanentes y nuevos personajes.

**Equipamiento**
* Incorporación de ocho armas adicionales y ocho objetos pasivos adicionales.

**Enemigos**
* Método específico para derrotar al enemigo especial "Muerte".
* Incorporación de "Super Muerte" (enemigo inmortal final).

**Interfaz**
* Sistema de ranking.

---

## 2 Descripción de la propuesta
Al comenzar una partida, el jugador seleccionará un personaje y un escenario. Una vez dentro del mapa, visualizará a su personaje desde una vista superior, desplazándose libremente por el escenario mientras evita a los enemigos.

### Movimiento y controles
El movimiento del personaje se realizará mediante las teclas W, A, S y D. Los menús se podrán recorrer utilizando el cursor del mouse y seleccionando las opciones correspondientes mediante clic izquierdo. La tecla ESC permitirá pausar la partida.

### Sistema de combate
El combate estará basado en ataques automáticos. Cada personaje realizará ataques de forma periódica sin necesidad de apuntar manualmente.

### Enemigos y oleadas
Los enemigos aparecerán continuamente y la dificultad aumentará progresivamente. Existirán tres categorías:
1. **Enemigos básicos:** Se dirigen al jugador.
2. **Jefes o minijefes:** Aparecerán periódicamente.
3. **"Muerte":** Enemigo especial tras alcanzar el tiempo objetivo.

### Experiencia y subida de nivel
La experiencia será obtenida automáticamente al eliminar enemigos. Al subir de nivel, la acción se pausará temporalmente para seleccionar recompensas.

### Objetos pasivos y cofres
Proporcionarán beneficios permanentes durante la *run* actual.

### Recursos y progresión permanente
* **Oro:** Utilizado durante la partida.
* **Monedas plateadas:** Recurso permanente para la tienda.

### Personajes
Inicialmente dos personajes jugables con atributos diferenciados. Cada personaje desbloqueado incorporará un arma exclusiva.

### Escenarios
Dos escenarios diferenciados inicialmente.

### Modo multijugador cooperativo
* Compartirán la misma partida en tiempo real.
* La dificultad aumenta en comparación al modo individual.
* El juego no se congelará al pausar o abrir cofres (vulnerabilidad).
* Equipamiento compartido.
* Experiencia compartida (ambos suben de nivel).
* Sistema de reaparición (sobrevivir un tiempo para revivir al compañero).

### Finalización de la partida
Finaliza por derrota (muerte de ambos) o por completar el tiempo objetivo.

### 2.1 Tácticas de trabajo
**Metodología:** Incremental.
**Herramientas:** Git, GitHub, Trello, Tiled, LibGDX.
**Organización:** Kanban (Pendiente, En desarrollo, En revisión, Finalizado).

### 2.2 Modalidad en red
Arquitectura cliente-servidor con servidor explícito (LAN). Los clientes envían acciones (movimiento, selección) y el servidor sincroniza el estado.

### 2.3 Testeo de la modalidad en red
Pruebas incrementales: Conexión, Movimiento, Enemigos, Combate, Progresión, Cooperativo, Rendimiento.

---

## 3 Aportes 
* **Modo multijugador cooperativo:** Sistema de reaparición y coordinación.
* **Compra de cofres:** Incentivo de exploración.
* **Selección de recompensas:** Toma de decisiones.
* **Habilidades activas:** Participación directa del jugador.
* **Identidad de personajes:** Atributos diferenciados.

**Referencias:** "Vampire Survivors" y "Megabonk".

![Referencia Visual](https://github.com/AlexisDara/CartoonSurvivors/blob/master/imagenes/ap1.png)

---

## 4 Aprobación 
Esto deja constancia de la aceptación del tema propuesto. 

**Firma:** __________________________
**Aclaración:** __________________________
**Fecha:** __________________________