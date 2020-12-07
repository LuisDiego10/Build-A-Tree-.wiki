# Welcome to the Build-A-Tree-Wiki!

***


## a. Breve descripción del problema
Este trabajo corresponde a un videojuego al estilo de "Super Smash Bros." donde al menos dos jugadores (máximo 4) estarán en la red con modalidad todos contra todos. Como adición extra, existen tokens que caen del cielo los cuales tienen una forma y valor numérico específico. Los jugadores con estos tokens construirán sus propios árboles, los cuales dan puntos al completarlos. También, hay 3 poderes que caen cada cierto tiempo; el "force push" que permite empujar al otro jugador con fuerza, "shield" el cual es un escudo, y "air-jump" el cual hace que el jugador salte muy alto para recuperarse de una caída. Los jugadores podrán saltar en plataformas, pueden empujar a los otros jugadores a los precipicios con poderes temporales o por colisiones. El juego termina cuando el tiempo se acabe, gana el jugador con más puntos. El servidor estará escrito en Java, llevará el control de los árboles de cada jugador, crear los challenges, llevar el control del tiempo y enviar tokens aleatoriamente los tokens que caen desde el cielo. El cliente estará implementado en pygame y soportará mínimo 2 jugadores en la misma PC.

***


## b. Diagrama de clases

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/Build-A-Tree%20%F0%9F%8C%B3_.png]]

***


## c. Diagrama de arquitectura en formato JPEG o PNG.

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/Diagrama%20de%20arquitectura%20de%20datos.png]]

***


## d. Descripción de las estructuras de datos desarrolladas.
### d.1 Árboles
Los árboles son una de las estructuras de datos no lineales más utilizada. Sirve para representar estructuras de información jerárquicas y direcciones o etiquetas de una manera organizada.
Las partes que lo corresponden son: raíz, nodos, nodos hijos, nodos padres, nodo hermano, hojas y ramas.

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/tiposdenodos.png]]

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/nodospadrehijohermano.png]]

#### d.1.1 BST
El BST es un árbol binario que cumple que el subárbol izquierdo de cualquier nodo (si no está vacío) contiene valores menores que el que contiene dicho nodo, y el subárbol derecho (si no está vacío) contiene valores mayores.

Ventajas:
*Simplicidad de comprensión y gran potencia
*Acelera el proceso de búsqueda 

Desventaja:
*Ineficiencia de tiempo y memoria.

Una de las funciones más importantes en los árboles BST es el proceso de inserción ya que por medio de esta se debe cumplir con el principio de los BST. En Build-A-Tree se realizar la inserción a través de una función recursiva de la siguiente manera.

![Insertion BST](https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/BST%20(Insertion).PNG)

#### d.1.2 AVL
El árbol AVL es un árbol binario de búsqueda que satisface la condición de estar balanceado.
1. Por ser un Árbol Binario de Búsqueda respeta la propiedad de orden en todos sus nodos, es decir, todas las claves en su subárbol izquierdo son menores que la clave del nodo y todas las claves en el subárbol derecho son mayores.
2. La propiedad de balanceo dice que para cada nodo del árbol, la diferencia de altura entre el subárbol izquierdo y el subárbol derecho es a lo sumo 

Ventajas:
*Al estar equilibrado permite completar tareas de búsqueda con mayor rapidez y de forma fiable.

Desventajas:
* Algunas tareas como la inserción y eliminación son lentas.

El AVL al ser un árbol equilibrado requiere de ciertas funciones que permiten mantener el árbol equilibrado, esto es realizado mediante rotaciones como las que se muestran a continuación:

![Left Rotate](https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/AVL%20(left%20rotate).PNG)
![Right Rotate ](https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/AVL%20(right%20rotate).PNG)
 
#### d.1.3 Splay
Es un árbol de búsqueda binario con la propiedad adicional de que los elementos a los que se accedió recientemente son de acceso rápido nuevamente.

Ventajas:
*Rendimiento comparable: el rendimiento promedio de casos es tan eficiente como otros árboles. 
*Pequeña huella de memoria: los árboles Splay no necesitan almacenar ningún dato contable Árbol de extensión. 

Desventajas:
*Costo de operaciones son elevados.

El Splay es un árbol que al igual que el AVL debe mantenerse equilibrado y esto se realiza a través de rotaciones, en Build-A-Tree además de utilizar las rotaciones anteriores, añade una nueva rotación. En este fragmento de código se observa la función principal del árbol donde se ejecutan las principales operaciones de rotación.

![Principal Funtion SPLAY](https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/SPLAY%20(principal).PNG)

#### d.1.4 BTree
Estructura de datos de árbol autoequilibrada que mantiene los datos ordenados y permite búsquedas, acceso secuencial, inserciones y eliminaciones en tiempo logarítmico . El árbol B generaliza el árbol de búsqueda binaria , permitiendo nodos con más de dos hijos.

Ventajas:
*Las operaciones se realizan con mayor rapidez 
*Minimizan las operaciones en el Disco

Desventajas:
* Es complejo de implementar

El árbol B presenta distintas características en cuanto al orden y la cantidad de datos que se almacenan en sus hojas. El siguiente código permite insertar un elemento en una hoja cuando esta se encuentra vacía, misma es utilizada para realizar algunas operaciones de inserción.

![InsertNonFull](https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/BTree(InsertNonFull).PNG)

### d.2 Pygame
Pygame es un conjunto de módulos de Python, que permite la creación de videojuegos en dos dimensiones de una manera sencilla. Orientado al manejo de sprites, y se puede prototipar y desarrollar rápidamente. También se puede utilizar para crear programas multimedia o interfaces gráficas de usuario. Algunas implementaciones de pygame en este proyecto fueron:

#### d.2.1 Sprites
Un sprite es la posibilidad de generar una imagen y agregarla al código. En esta ocasión, los sprites se utilizaron para los personajes y las plataformas. 
##### Personajes
Las imágenes que se utilizaron para la implementación de los personajes son las siguientes:

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/src/main/python/Interface/Player1.png]]
[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/src/main/python/Interface/Player2.png]]


##### Plataformas
Para las plataformas, se utiliza una sola imagen repartida por el escenario, la cual es la siguiente:
[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/src/main/python/Interface/Plataforma.png]]

#### d.2.2 Rects
Pygame utiliza los objetos Rects para manipular y almacenar áreas rectangulares. Estas se pueden crear con la combinación con valores como top, bottom, width o height. Las Rects se le asignó a los sprites para modificar las dimensiones, las coordenadas y detectar las colisiones de los sprites, como se muestra a continuación:

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/Ejemplo%20de%20cambio%20de%20dimensiones.PNG]]
[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/Ejemplo%20de%20cambio%20en%20rects.PNG]]


#### d.2.3 Collitions
Las collitions vienen de la mano con las rects ya que esta función verifica, en este caso, si dos sprites se encuentran en contacto. Se utiliza principalmente para verificar la interacción con los personajes y estos con las plataformas. La siguiente imagen es una representación gráfica de esta función en el código:

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/Ejemplo%20Collide.PNG]]

### d.3 Servidor
El servidor recibe la información de los tokens y de los poderes, y estos mandan la información según los jugadores logran conseguirlos para así ir formando el árbol y conseguir los puntos del challenge.
#### d.3.1 Tokens
Los tokens son creados como también como rects, tiene asignado los diferentes tipos de árboles explicados anteriormente. Para el árbol BST se tiene el token en forma de rombo, para el splay es un triángulo, para el BTree es un cuadrado y por último para el AVL es un círculo. Los tokens están conectados directamente con el servidor, el cual recibe toda la información de estos para formar los árboles y lograr los challenges.
He aquí la clase que se encarga de de la creación de estos:

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/Ejemplo%20de%20Clase%20de%20Tokens.PNG]]

#### d.3.2 Poderes
Los poderes son creados asimismo como rects, cada poder tiene una distinta acción, como el force push que hace que el contrincante se desplace al costado, presionando la tecla correspondiente al poder. Por ejemplo: 
[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/Ejemplo%20poderes.PNG]]





## e. Descripción detallada de los algoritmos desarrollados.
### e.0 Patrones de diseño
Los patrones de diseño son unas técnicas para resolver problemas comunes en el desarrollo de software y otros ámbitos referentes al diseño de interacción o interfaces. Estos identifican problemas en el sistema y proporciona soluciones apropiadas a problemas generales a los que se han enfrentado los desarrolladores.
#### e.0.1 Observer
Consiste en una instancia de un objeto que se mantiene en espera de que suceda una acción y cuando sucede manda un mensaje o realiza una acción en especifico. En Build A Tree esto se ha usado para recibir los mensajes entre servidor y cliente actualizados.
### e.0.2 Movimiento de personajes
El movimiento de personajes se realiza gracias a un algoritmo, el cual cual detecta la tecla oprimida y ejecuta la acción que se le haya asignado. Por ejemplo en la siguiente imagen:

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/Ejemplo%20eventos.PNG]]

Como se puede observar, hay teclas que tienen su función específica, como la "a" que mueve al player 2 hacia la izquierda.


***


## f. Implementaciones externas
### JSON
Json es una API en Java la cual se utiliza para convertir objetos de Java a Json (una serialización) o también de Json a Java (una deserialización). En esta clase, se representa un tipo de dato simple como lo son los Integers, Strings, Double, entre otros. Para Build A Tree este se a usado para serializar los objetos a strings y así poder deserealizarlos al pasarlos por los sockets. Algunas ventajas es que es mucho más fácil de leer que XML, se parsea bastante rápido, es muy ligero en las transmisiones, entre otras.
### Jackson
Jackson es una librería java que permite convertir clases a texto JSON y viceversa. Su funcionalidad es muy similar a Json, sin embargo, cuando hay clases hijas, padres, interfaces o poliformismo es más sencillo utilizar Jackson al registrar previamente la jerarquía de clases. Se utiliza para serializar y deserializar la clase que contiene los datos.
### Log4J
Log4j es una biblioteca que permite a los desarrolladores escribir mensajes de registro cuyo propósito es dejar constancia en una determinada transacción en tiempo de ejecución. Fue uno de los primeros frameworks de log y hoy en día es uno de los más utilizados. En esta ocasión, ayuda a capturar y redactar errores que se lleguen a generar durante la ejecución del programa.
### GitHub
Github es un sistema de gestión de proyectos y control de versiones de código, una plataforma de red social diseñada para desarrolladores. Permite la contribución de un proyecto entre diferentes personas al mismo tiempo al poder modificar, quitar, agregar líneas de código simultáneamente. Se utiliza en este proyecto para planificar y realizar un seguimiento del trabajo, además que permite el trabajo en conjunto de una manera realmente sencilla y cómoda.
### Lucichard
Lucidchart es una herramienta de diagramación que permite colaborar en tiempo real, además de crear diagramas de flujo, organigramas, esquemas de sitios web, diseños UML, mapas mentales, entre otras muchas otras funciones de una manera fácil de comprender y de crear. En esta ocasión, se utilizó para crear los diagramas de clases basados en UML y para la creación del diagrama de arquitectura.

***

## g. Lecciones aprendidas, donde se describan los retos enfrentados por el equipo y la sugerencia de cómo gestionarlos en el futuro.

Durante el desarrollo del proyecto se superaron distintos retos que se interpusieron en el camino, algunos de ellos serían el aprendizaje y la investigación ardua para controlar lo mejor posible las oportunidades que ofrece un lenguaje orientado al desarrollo de videojuegos como lo es pygame, el tener en cuenta la ayuda de las diferentes personas involucradas y tener en consideración el tiempo y el esfuerzo de estas. Otro reto fue la investigación de lo que es pygame en su totalidad, los sprays, los eventos, las rects, entre otras implementaciones, ya que los proyectos anteriormente ejecutados fueron creados en Tkinter, por lo que fue un conocimiento, en su parte, novedoso.

Por supuesto que la gran ejecución de un proyecto verdaderamente extenso llevó a que se tenga un mejor entendimiento a un lenguaje nuevo como lo es python (pygame en otras palabras). Por otro lado, al ser un trabajo en equipo, se aprende a escuchar las ideas que se generan y proponer mejoras en estas, además de comprender y apreciar el esfuerzo que se ha realizado por parte de todos los integrantes del proyecto. 

Estos retos son solo algunos de los muchos que sucedieron en el transcurso de este proyecto, sin embargo, basta con esfuerzo y dedicación para salir adelante y tener un progreso continuo, sacando el tiempo con antelación y entendiendo las responsabilidades de las personas con las que se trabaja. Algunos aspectos a mejorar pudiesen ser; mejorar la eficacia en cuanto a investigación de código se refiere, la implementación del mismo, la organización del tiempo, la expresión de ideas u opiniones que se originen, entre otras muchas otras en las que se pueda aprender de lo hecho y ejecutarlo con una eficacia y organización mejor.
***