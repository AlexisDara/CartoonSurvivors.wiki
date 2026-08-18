<div align="center">
  <img src="https://github.com/AlexisDara/CartoonSurvivors/raw/master/imagenes/logo_colegio.png" alt="Escudo de la Escuela">
</div>

**Fecha:** 23/06/26 

**Integrantes del grupo de trabajo**

* **Nombre y apellido:** Juan Pablo Ali Cigno
* **Nombre y apellido:** Alexis Daraio
* **Nombre y apellido:** Valentino Cullari

---

- [1 Introducción](#1-introducción)
  - [1.1 Objetivo](#11-objetivo)
    - [Tecnologías a utilizar](#tecnologías-a-utilizar)
  - [1.2.1 Alcance mínimo](#121-alcance-mínimo)
    - [Jugabilidad](#jugabilidad)
    - [Personajes](#personajes)
    - [Enemigos](#enemigos)
    - [Equipamiento](#equipamiento)
    - [Escenarios](#escenarios)
    - [Interfaz](#interfaz)
  - [1.2.2 Alcance esperable](#122-alcance-esperable)
    - [Jugabilidad](#jugabilidad-1)
    - [Personajes](#personajes-1)
    - [Enemigos](#enemigos-1)
    - [Equipamiento](#equipamiento-1)
    - [Escenarios](#escenarios-1)
    - [Interfaz](#interfaz-1)
    - [Apartado audiovisual](#apartado-audiovisual)
  - [1.2.3 Alcance deseable](#123-alcance-deseable)
    - [Personajes](#personajes-2)
    - [Escenarios](#escenarios-2)
    - [Jugabilidad](#jugabilidad-2)
    - [Equipamiento](#equipamiento-2)
    - [Enemigos](#enemigos-2)
    - [Interfaz](#interfaz-2)
- [2. Descripción de la propuesta](#2-descripción-de-la-propuesta)
  - [Movimiento y controles](#movimiento-y-controles)
  - [Sistema de combate](#sistema-de-combate)
  - [Enemigos y oleadas](#enemigos-y-oleadas)
  - [Experiencia y subida de nivel](#experiencia-y-subida-de-nivel)
  - [Objetos pasivos y cofres](#objetos-pasivos-y-cofres)
  - [Recursos y progresión permanente](#recursos-y-progresión-permanente)
  - [Personajes](#personajes-3)
  - [Escenarios](#escenarios-3)
  - [Modo multijugador cooperativo](#modo-multijugador-cooperativo)
  - [Finalización de la partida](#finalización-de-la-partida)
  - [2.1 Tácticas de trabajo](#21-tácticas-de-trabajo)
    - [Metodología de desarrollo](#metodología-de-desarrollo)
    - [Herramientas de trabajo](#herramientas-de-trabajo)
    - [Organización de tareas](#organización-de-tareas)
    - [División inicial de tareas](#división-inicial-de-tareas)
    - [Priorización del alcance](#priorización-del-alcance)
    - [Planificación por etapas](#planificación-por-etapas)
  - [2.2 Modalidad en red](#22-modalidad-en-red)
  - [2.3 Testeo de la modalidad en red](#23-testeo-de-la-modalidad-en-red)
- [3 Aportes](#3-aportes)
  - [Modo multijugador cooperativo](#modo-multijugador-cooperativo-1)
  - [Compra de cofres distribuidos por el mapa](#compra-de-cofres-distribuidos-por-el-mapa)
  - [Selección de recompensas](#selección-de-recompensas)
  - [Habilidades activas](#habilidades-activas)
  - [Identidad propia de los personajes](#identidad-propia-de-los-personajes)
- [Referencias:](#referencias)
- [Gráfico o boceto](#gráfico-o-boceto)
- [4 Aprobación](#4-aprobación)

---

# 1 Introducción
El proyecto consiste en el desarrollo de un videojuego de supervivencia y acción en 2D inspirado en el género Roguelite con cámara vista-superior/top-down. La propuesta toma como referencia los títulos “Vampire Survivors” y “Megabonk”, adoptando mecánicas centradas en la supervivencia frente a grandes cantidades de enemigos, la progresión constante del personaje y la toma de decisiones estratégicas durante cada partida. Además, se incorporará un sistema multijugador cooperativo de hasta dos jugadores, permitiendo afrontar los desafíos en equipo y promoviendo la coordinación y la complementariedad entre los personajes.

Los jugadores deberán enfrentarse a oleadas continuas de enemigos e intentar sobrevivir durante un tiempo determinado. Una vez alcanzado ese límite, los jugadores serán eliminados por un enemigo invencible que marcará el fin de la partida. Esto no significa que pierdan, sino que lograron superar el escenario.

A medida que avance la partida, la dificultad aumentará progresivamente mediante la mejora de las estadísticas enemigas y el incremento de la cantidad de apariciones, obligando a los jugadores a adaptar constantemente sus estrategias para mantenerse con vida.

Durante cada partida, los jugadores obtendrán experiencia, oro y una baja probabilidad de conseguir monedas plateadas al derrotar enemigos. La experiencia permitirá subir de nivel y mejorar sus armas, mientras que el oro podrá utilizarse para adquirir objetos pasivos que incrementen sus posibilidades de supervivencia. Por su parte, las monedas plateadas servirán para acceder a la tienda de mejoras permanentes disponible en el menú de inicio.

El jugador comenzará con un personaje predefinido y podrá adquirir nuevos personajes en la tienda utilizando monedas plateadas y cumpliendo determinados requisitos, como completar un nivel específico. Cada personaje contará con un arma propia que se desbloqueará al obtener dicho personaje y, una vez desbloqueada, podrá ser utilizada también por los demás personajes del juego.

## 1.1 Objetivo
Desarrollar un videojuego de supervivencia y acción en 2D, con perspectiva de vista superior (top-down), inspirado en el género Roguelite, utilizando el lenguaje Java y el framework LibGDX. El juego contará con un modo multijugador cooperativo para hasta dos jugadores, quienes deberán enfrentarse a oleadas continuas de enemigos y sobrevivir durante un tiempo determinado mediante la obtención de mejoras y la toma de decisiones estratégicas.

El proyecto tiene como finalidad aplicar los conocimientos adquiridos durante la formación técnica, integrando conceptos de programación orientada a objetos, desarrollo de videojuegos, manejo de eventos, gestión de recursos multimedia y sincronización multijugador dentro de una aplicación interactiva de complejidad media-alta.

El género Roguelite se caracteriza por combinar desafíos de alta dificultad y derrotas frecuentes con sistemas de progresión permanente, permitiendo que los jugadores conserven determinadas mejoras o recursos entre partidas y generando una sensación de avance constante.

### Tecnologías a utilizar
* Lenguaje: Java 21.
* Framework: LibGDX versión 1.14.2.
* GitHub
* Trello
* Tiled

---

## 1.2.1 Alcance mínimo
Lo mínimo que se requiere para que el juego funcione.

### Jugabilidad
* Modo multijugador cooperativo para hasta dos jugadores.
* Sistema de supervivencia basado en oleadas continuas de enemigos.
* Sistema de experiencia y subida de nivel:
  * La experiencia será obtenida automáticamente al eliminar enemigos.
  * La experiencia requerida para alcanzar cada nuevo nivel aumentará progresivamente.
* Sistema de vida y daño para jugador y enemigo

### Personajes
* Dos personaje jugable

### Enemigos
* Enemigos básicos que se acercaran al jugador
* Enemigo invencible “Muerte” (marca el fin de la partida)

### Equipamiento
* Un arma con ataque automático

### Escenarios
* Un mapa jugable.

### Interfaz
* Menú principal.
* Menú de pausa.
* Menú de configuración.
* Menú de Game Over.
* Contador del tiempo de supervivencia de la partida.
* HUD básico con la vida y el nivel del jugador

---

## 1.2.2 Alcance esperable
Lo que nos gustaría implementar dentro del juego

### Jugabilidad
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

### Personajes
* Dos personajes jugables.
* Cada personaje contará con una estadística mejorada que podrá ir aumentando a medida que suban de nivel.

### Enemigos
* Implementación de tres categorías de enemigos:
  1. Enemigos básicos;
  2. Jefes;
  3. Enemigo invencible (“Muerte”).
* Todos los enemigos contarán con atributos base definidos, tales como vida, velocidad y daño.
* Los atributos de los enemigos aumentarán progresivamente en función del tiempo transcurrido en la partida.
* Los jefes aparecerán de forma periódica durante la partida, serán más fuertes que un enemigo base, pero no contarán con mecánicas especiales.
* La cantidad de enemigos generados aumentará gradualmente conforme avance la partida.

### Equipamiento
* Cuatro armas diferentes.
* Cuatro objetos pasivos capaces de modificar atributos del jugador.

### Escenarios
* Dos mapas jugables con ambientación diferenciada.
* Cada escenario contará con su propio conjunto de enemigos.

### Interfaz
* Indicador de enemigos eliminados.
* Interfaz de subida de nivel y selección de recompensas.
* Interfaz de apertura de cofres.
* Menú de tienda.

### Apartado audiovisual
* Menú de selección de personaje.
* Menú de selección de mapa.
* Música de fondo durante la navegación por menús y las partidas.
* Efectos de sonido asociados a acciones y eventos relevantes del juego.

---

## 1.2.3 Alcance deseable
Lo que nos gustaría agregar para hacer el juego bien completo, pero dependerá de la disponibilidad de tiempo y recursos una vez completado el alcance esperado.

### Personajes
* Incorporación de cuatro personajes adicionales a los disponibles inicialmente.
* Cada nuevo personaje contará con atributos diferenciados y un estilo de juego propio.

### Escenarios
* Incorporación de cuatro mapas adicionales con ambientación diferenciada.
* Cada escenario podrá incluir variaciones en la distribución de enemigos y en la experiencia de juego.

### Jugabilidad
* Sistema de logros que recompense al jugador por cumplir objetivos específicos dentro del juego.
* Implementación de una habilidad activa exclusiva para cada personaje, utilizable durante la partida y diferenciada del sistema de ataques automáticos.
* Obtención de monedas de plata al derrotar enemigos.
* Tienda en la que se podrán gastar las monedas de plata en mejoras permanentes que estarán disponibles al empezar de nuevo. 
* Tienda en la que se podrán gastar las monedas de plata en nuevos personajes.

### Equipamiento
* Incorporación de ocho armas adicionales obtenibles durante la partida.
* Incorporación de ocho objetos pasivos adicionales capaces de modificar atributos o comportamientos del jugador.

### Enemigos
* Implementación de un método específico que permita derrotar al enemigo especial denominado "Muerte".
* Incorporación de un enemigo adicional denominado "Super Muerte", este será el final del juego, es un ser inmortal que aparece luego de matar a la “Muerte”.

### Interfaz
* Sistema de ranking para registrar y visualizar los mejores resultados obtenidos por los jugadores.

---

# 2. Descripción de la propuesta
Al comenzar una partida, el jugador seleccionará un personaje y un escenario. Una vez dentro del mapa, visualizará a su personaje desde una vista superior, desplazándose libremente por el escenario mientras evita a los enemigos que aparecerán constantemente desde puntos de generación establecidos (cerca del jugador).

La interfaz mostrará información relevante para la partida, incluyendo la vida del personaje, el nivel alcanzado, la experiencia acumulada, el tiempo transcurrido desde el inicio de la run, la cantidad de enemigos eliminados, el oro, las monedas plateadas, las armas obtenidas junto a su nivel y los objetos pasivos.

### Movimiento y controles
El movimiento del personaje se realizará mediante las teclas W, A, S y D. Los menús se podrán recorrer utilizando el cursor del mouse y seleccionando las opciones correspondientes mediante clic izquierdo.

La tecla ESC permitirá pausar la partida y acceder al menú de pausa. En caso de implementarse las habilidades activas contempladas dentro del alcance esperado, estas podrán activarse mediante una tecla específica asignada por defecto.

Cuando el jugador suba de nivel o abra un cofre, la selección de recompensas se realizará mediante el mouse, eligiendo una de las opciones disponibles en pantalla, pausando la partida hasta seleccionar el aumento.

### Sistema de combate
El combate estará basado en ataques automáticos. Cada personaje realizará ataques de forma periódica sin necesidad de apuntar manualmente, permitiendo que el jugador concentre su atención en el desplazamiento y en la toma de decisiones respecto a la progresión del personaje.

Cada personaje contará con una probabilidad propia de realizar ataques críticos, los cuales infligen un daño mayor al normal.

A lo largo de la partida podrán obtenerse nuevas armas o mejorar las ya equipadas. Las mejoras permitirán incrementar atributos como el daño, la velocidad de ataque o el alcance.

### Enemigos y oleadas
Los enemigos aparecerán continuamente durante toda la partida e intentarán acercarse al jugador para infligir daño mediante contacto.

La dificultad aumentará progresivamente mediante dos mecanismos: el incremento de la cantidad de enemigos generados y la mejora gradual de sus estadísticas, como vida, daño y velocidad.

Existirán tres categorías principales de enemigos:
1. Enemigos básicos, presentes durante la mayor parte de la partida. Estos simplemente se dirigen al jugador.
2. Jefes o minijefes, que aparecerán periódicamente y representarán desafíos superiores a los enemigos comunes. Teniendo un aumento de vida y alguno que otro una habilidad especial como disparar proyectiles.
3. Un enemigo especial denominado "Muerte". Tiene estadísticas demasiado altas y aparece luego de terminar el tiempo.

La aparición de un jefe supondrá un aumento temporal de la dificultad y ofrecerá mayores recompensas al ser derrotado.

Una vez alcanzado el tiempo objetivo de supervivencia, aparecerá la “Muerte”. Si los jugadores logran resistir hasta dicho momento, la partida será considerada completada. Dentro del alcance esperado se contempla la incorporación de mecanismos que permitan enfrentar y derrotar a este enemigo especial.

### Experiencia y subida de nivel
La experiencia será obtenida automáticamente al eliminar enemigos.

Cada nivel requerirá una mayor cantidad de experiencia que el anterior. Al subir de nivel, la acción del juego se pausará temporalmente y se mostrará un menú con distintas recompensas entre las cuales el jugador deberá seleccionar una.

Las opciones disponibles podrán incluir nuevas armas, mejoras para armas ya equipadas u objetos pasivos que alteren las estadísticas del personaje.

### Objetos pasivos y cofres
Los objetos pasivos proporcionarán beneficios permanentes durante la run actual, como incrementos de daño, velocidad, probabilidad de crítico u otras mejoras que favorezcan la supervivencia.

Durante la partida podrán obtenerse cofres como recompensa. Al abrirlos, el jugador recibirá mejoras adicionales para sus armas u objetos pasivos. La apertura del cofre mostrará una interfaz específica donde se revelará la recompensa obtenida.

### Recursos y progresión permanente
Al derrotar enemigos, estos podrán dejar oro o, con una probabilidad menor, monedas plateadas.

El oro será utilizado durante la partida para adquirir objetos pasivos que permitan fortalecer temporalmente al personaje.

Las monedas plateadas constituirán un recurso permanente y podrán utilizarse fuera de las partidas en la tienda principal del juego para desbloquear personajes o adquirir mejoras persistentes.

De esta manera, aunque una partida finalice en derrota, el jugador conservará parte del progreso realizado, obteniendo herramientas que le permitan afrontar futuras partidas con mayores posibilidades de éxito.

### Personajes
Inicialmente estarán disponibles dos personajes jugables, cada uno con atributos diferenciados que modificarán el estilo de juego.

Estas diferencias podrán reflejarse en aspectos como la vida máxima, la probabilidad de golpe crítico, el daño base o el arma inicial disponible.

Cada personaje desbloqueado incorporará además un arma exclusiva. Una vez obtenida, dicha arma podrá ser utilizada por el resto de los personajes en futuras partidas.

### Escenarios
El juego contará inicialmente con dos escenarios diferenciados. Cada mapa presentará una ambientación visual propia y conjuntos particulares de enemigos, promoviendo experiencias distintas entre partidas y favoreciendo la rejugabilidad.

### Modo multijugador cooperativo
El juego podrá jugarse de manera cooperativa entre dos personas.

En el modo cooperativo, ambos jugadores compartirán la misma partida en tiempo real. Esto implica que las acciones realizadas por uno de los jugadores se reflejarán simultáneamente en la pantalla del otro, incluyendo el movimiento de los personajes, la aparición y eliminación de enemigos, la obtención de recursos, la apertura de cofres y los estados de derrota y reaparición.

Para equilibrar la experiencia multijugador, la dificultad aumentará respecto al modo individual mediante una mayor generación de enemigos y la reducción de determinadas bonificaciones.

En el modo cooperativo, al pausar la partida o abrir un cofre, el juego no se congelará como ocurre en el modo individual. Durante ese tiempo, el jugador que se encuentre en el menú permanecerá vulnerable a los ataques enemigos.

Asimismo, el equipamiento disponible será compartido. Mientras que en el modo individual un jugador podrá disponer de cuatro espacios para armas y cuatro para objetos pasivos, en el modo cooperativo dichos espacios serán divididos entre ambos participantes.

En este modo la experiencia es compartida, es decir que ambos jugadores suben de nivel al mismo tiempo, incluso cuando uno está muerto, ambos siguen subiendo de nivel. Pero esto viene con la desventaja de que el subir de nivel es más complicado que en solitario.

Al subir de nivel, a ambos jugadores se les presentará el menú de elección/mejora de arma, por lo que el juego se pausará en cuanto este aparezca dado que el menú no aparecerá por la acción voluntaria de un jugador, a diferencia de cuando se abre un cofre o se abre el menú de pausa.

A diferencia de la experiencia, el oro y las monedas plateadas no se comparten, esto se hace para que el jugador que derrotó más enemigos tenga un beneficio y que ambos jugadores se sientan forzados a ser más activos en el juego.

Cuando uno de los jugadores sea derrotado, el otro deberá sobrevivir durante un período determinado para permitir su reaparición. Durante ese tiempo, el jugador derrotado no obtendrá oro. Si ambos jugadores son eliminados antes de completarse el tiempo de reaparición, la partida finalizará con derrota.

### Finalización de la partida
Una partida podrá finalizar de dos maneras.

La primera ocurrirá cuando todos los jugadores sean derrotados y no sea posible su reaparición, resultando en una derrota.

La segunda se producirá cuando los jugadores logren sobrevivir hasta el tiempo objetivo establecido para la run, considerándose la partida completada.

Al finalizar, se mostrará una pantalla de Game Over con un resumen estadístico que incluirá información como el tiempo sobrevivido, la cantidad de enemigos eliminados y los recursos obtenidos.

---

## 2.1 Tácticas de trabajo

### Metodología de desarrollo
El desarrollo del proyecto se realizará de forma incremental, priorizando la implementación de las funcionalidades pertenecientes al alcance mínimo antes de abordar las características definidas en el alcance esperado.

### Herramientas de trabajo
Para el desarrollo del proyecto se utilizarán las siguientes herramientas:
* Git y GitHub para el control de versiones y el trabajo colaborativo.
* Trello para la organización y seguimiento de tareas.
* Tiled para la creación y edición de mapas.
* LibGDX como framework principal para el desarrollo del videojuego.

### Organización de tareas
La planificación y seguimiento del trabajo se realizará mediante un tablero Kanban en Trello, dividido en las siguientes categorías:
* Pendiente.
* En desarrollo.
* En revisión.
* Finalizado.

### División inicial de tareas
La distribución inicial de responsabilidades entre los integrantes será la siguiente:
* Valentino Cullari: Desarrollo del sistema de armas y pasivas. 
* Juan Pablo Ali Cigno: Movimiento del jugador y enemigo básico.
* Alexis Daraio: HUD del juego y etapa inicial del sistema de niveles.

La distribución podrá modificarse durante el desarrollo según las necesidades del proyecto.

### Priorización del alcance
Las funcionalidades definidas dentro del alcance mínimo tendrán prioridad absoluta durante el desarrollo. Una vez completadas y verificadas, se evaluará la incorporación de las características pertenecientes al alcance esperado.

### Planificación por etapas
El desarrollo se dividirá en las siguientes etapas:
1. Implementación del movimiento y control de personajes.
2. Desarrollo del sistema de enemigos y oleadas.
3. Implementación del sistema de combate y armas automáticas.
4. Desarrollo del sistema de experiencia y subida de nivel.
5. Implementación de cofres y objetos pasivos.
6. Desarrollo de menús e interfaz.
7. Implementación del modo cooperativo.
8. Desarrollo del sistema de reaparición.
9. Integración audiovisual.
10. Pruebas, balance y optimización.

---

## 2.2 Modalidad en red
El modo cooperativo se implementará mediante una arquitectura cliente-servidor con servidor explícito.

El servidor será responsable de mantener el estado principal de la partida, incluyendo jugadores, enemigos, recursos, experiencia, objetos, cofres y condiciones de victoria o derrota.

Cada jugador ejecutará una instancia cliente que se conectará al servidor mediante una red local LAN.

Los clientes enviarán al servidor las acciones realizadas por los jugadores, como movimiento, selección de recompensas o interacción con objetos.

El servidor procesará dichas acciones y sincronizará continuamente el estado actualizado de la partida con ambos clientes. Como la posición de los jugadores, enemigos y cofres; el tiempo de la partida y de reaparición; la barra de experiencia, el menú de elección de arma/mejora (esto no significa que ambos tendrán que escoger entre las mismas opciones, sino que a ambos les aparecerá el menú al mismo tiempo) y el menú de Game Over. 

El objetivo mínimo del proyecto será permitir partidas cooperativas de dos jugadores en una red local, garantizando que ambos visualicen en tiempo real los mismos eventos del juego.

Como alcance deseable, se evaluará la posibilidad de extender el funcionamiento a través de internet.

---

## 2.3 Testeo de la modalidad en red
Con el objetivo de garantizar el correcto funcionamiento del modo multijugador cooperativo, se realizarán pruebas periódicas utilizando dos instancias cliente conectadas a un servidor dentro de una red local.

| Etapa | Aspecto a probar | Objetivo |
|---|---|---|
| 1 | Conexión cliente-servidor | Verificar establecimiento de conexión |
| 2 | Movimiento | Comprobar sincronización de posiciones |
| 3 | Enemigos | Verificar aparición y comportamiento |
| 4 | Combate | Validar daño y eliminación |
| 5 | Progresión | Verificar experiencia y niveles |
| 6 | Cooperativo | Validar reaparición y derrota |
| 7 | Rendimiento | Evaluar estabilidad con múltiples enemigos |

El orden de las pruebas se estableció de forma incremental, priorizando primero la verificación de los sistemas fundamentales sobre los cuales dependen el resto de las funcionalidades. De esta manera, se comenzará validando la comunicación en red y la sincronización básica, para luego avanzar hacia el combate, la progresión del jugador, las mecánicas cooperativas y, finalmente, las pruebas de rendimiento y estabilidad del sistema. Esto permitirá detectar errores de manera temprana y facilitar la integración progresiva de nuevas funcionalidades. 

---

# 3 Aportes 
Si bien el proyecto toma como referencia mecánicas presentes en títulos como “Vampire Survivors" y “Megabonk”, incorpora una serie de características que buscan diferenciar la experiencia de juego y aportar elementos propios.

### Modo multijugador cooperativo
La principal diferencia respecto a los juegos tomados como inspiración es la incorporación de un modo cooperativo para hasta dos jugadores. Este sistema introduce la necesidad de coordinación y trabajo en equipo, ya que ambos participantes deberán administrar sus recursos, apoyarse mutuamente durante el combate y adaptarse a situaciones en las que uno de ellos pueda ser derrotado.

Además, el sistema de reaparición obliga al jugador superviviente a resistir durante un período determinado para recuperar a su compañero, generando momentos de tensión y decisiones estratégicas que no están presentes en las experiencias individuales tradicionales del género.

### Compra de cofres distribuidos por el mapa
Durante la partida existirán cofres ubicados en distintos sectores del escenario que podrán adquirirse utilizando el oro recolectado.

Esta mecánica incentiva la exploración y el desplazamiento por el mapa, ya que los jugadores deberán evaluar si vale la pena exponerse al peligro para acceder a una posible mejora o priorizar su supervivencia inmediata.

### Selección de recompensas
Al abrir un cofre, el jugador deberá elegir una opción entre distintas alternativas disponibles.

Esto incorpora un componente de toma de decisiones que permite adaptar cada partida al estilo de juego deseado, generando una mayor variedad entre runs y favoreciendo la rejugabilidad.

### Habilidades activas
Dentro del alcance esperado se contempla la incorporación de habilidades activas exclusivas para cada personaje.

A diferencia del combate basado únicamente en ataques automáticos, estas habilidades otorgarían una participación más directa al jugador, permitiéndole decidir el momento más conveniente para utilizarlas y aportando una capa adicional de estrategia durante los enfrentamientos.

### Identidad propia de los personajes
Cada personaje presentará atributos diferenciados y contará con un arma asociada a su desbloqueo, promoviendo estilos de juego distintos.

Esto permitirá que los jugadores experimenten estrategias variadas y encuentren combinaciones acordes a sus preferencias, incrementando la diversidad de experiencias disponibles dentro del juego.

---

# Referencias:
Principalmente nos inspiramos de estos dos juegos, en ambos los enemigos se aproximan por oleadas al jugador y este se defiende con armas que se lanzan de manera automática. El jugador puede subir de nivel tanto sus armas, como sus objetos pasivos (en el “Vampire Survivors” aparecen como objetos, mientras que en el “Megabonk” como tomos) hasta cierto límite. 

En ambos juegos aparecen cofres, pero estos dan mejoras aleatorias, como subidas de nivel o ítems que mejoran al jugador.
Ambos finalizan con la aparición de un enemigo demasiado fuerte o una cantidad absurda e insuperable de enemigos que abruman al jugador.

**VAMPIRE SURVIVORS | Full Game | (No Commentary)** 
Hasta el minuto 2:00:0

Este videojuego fue tomado como referencia para las siguientes mecánicas:
* Sistema de supervivencia basado en oleadas continuas de enemigos.
* Ataques automáticos del personaje.
* Sistema de experiencia y subida de nivel.
* Selección de armas y mejoras durante la partida.
* Uso de objetos pasivos y progresión de equipamiento.
* Aparición y apertura de cofres.
* Escalado progresivo de la dificultad.
* Punto de vista del jugador.
* Aparición de un enemigo final ("La Muerte") como condición de finalización de la partida.

**Megabonk Gameplay (No Commentary)**	
Hasta 7:48

Este videojuego fue tomado como referencia para las siguientes mecánicas:
* Cofres con apertura a partir de monedas (oro) generadas al matar enemigos.
* Cofres con drops de pasivas.
* Gestión de recursos y progresión durante la run.
* Monedas especiales (plateadas) para la tienda en el menú.
* La implementación de vida en el HUD.

---

# Gráfico o boceto

![Gameplay Vampire Survivors](https://github.com/AlexisDara/CartoonSurvivors/blob/master/imagenes/ap1.png)

Referencia visual utilizada para representar la perspectiva cenital, la distribución de la interfaz y el estilo general de juego. Fuente: “Vampire Survivors” (referencia externa).

![Menú Level Up](https://github.com/AlexisDara/CartoonSurvivors/blob/master/imagenes/ap2.png)

Referencia visual utilizada para saber cómo van a ser aproximadamente los menús de los cofres o subidas de nivel. Fuente: “Vampire Survivors” (fuente externa).

![Boceto Menú Principal](https://github.com/AlexisDara/CartoonSurvivors/blob/master/imagenes/ap3.png)

Boceto del menú principal realizado con IA

![Boceto HUD](https://github.com/AlexisDara/CartoonSurvivors/blob/master/imagenes/ap4.png)

Boceto del HUD superior hecho con IA, es un aproximado de cómo queremos que quede pero no es el definitivo, faltan agregar cosas a este, como una barra de XP y un inventario con las armas y objetos pasivos.

![Boceto Gameplay](https://github.com/AlexisDara/CartoonSurvivors/blob/master/imagenes/ap5.png)

Boceto de cómo se podría ver el juego una vez realizados los diseños del personaje, enemigos y mapa (foto generada con IA).

---

# 4 Aprobación 
Esto deja constancia de la aceptación del tema propuesto. 

**Firma:**

**Aclaración:**

**Fecha:**