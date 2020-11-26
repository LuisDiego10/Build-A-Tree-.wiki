# Welcome to the Build-A-Tree-Wiki!

***


## a. Breve descripción del problema
Este trabajo corresponde a un videojuego al estilo de "Super Smash Bros." donde al menos dos jugadores (máximo 4) estarán en la red con modalidad todos contra todos. Como adición extra, existen tokens que caen del cielo los cuales tienen una forma y valor numérico específico. Los jugadores con estos tokens construirán sus propios árboles, los cuales dan puntos al completarlos. También, hay 3 poderes que caen cada cierto tiempo; el "force push" que permite empujar al otro jugador con fuerza, "shield" el cual es un escudo, y "air-jump" el cual hace que el jugador salte muy alto para recuperarse de una caída. Los jugadores podrán saltar en plataformas, pueden empujar a los otros jugadores a los precipicios con poderes temporales o por colisiones. El juego termina cuando el tiempo se acabe, gana el jugador con más puntos. El servidor estará escrito en Java, llevará el control de los árboles de cada jugador, crear los challenges, llevar el control del tiempo y enviar tokens aleatoriamente los tokens que caen desde el cielo. El cliente estará implementado en pygame y soportará mínimo 2 jugadores en la misma PC.

***


## b. Diagrama de clases

***


## c. Diagrama de arquitectura en formato JPEG o PNG.

***


## d. Descripción de las estructuras de datos desarrolladas.

***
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
    `void insertBST(int key){
        root=insertRecursive(root,key);
    }
    Node insertRecursive(Node root,int key){
        //tree is empty
        if (root==null){
            root=new Node(key);
            return root;
        }
        //Traverse Tree
        if (key<root.key)     //insert in the left subtree
            root.left=insertRecursive(root.left, key);
        else if (key>root.key)    //insert in the right subtree
            root.right=insertRecursive(root.right, key);
        // return pointer
        return root;
    }`
[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/tiposdenodos.png]]

#### d.1.2 AVL
El árbol AVL es un árbol binario de búsqueda que satisface la condición de estar balanceado.
1. Por ser un Árbol Binario de Búsqueda respeta la propiedad de orden en todos sus nodos, es decir, todas las claves en su subárbol izquierdo son menores que la clave del nodo y todas las claves en el subárbol derecho son mayores.
2. La propiedad de balanceo dice que para cada nodo del árbol, la diferencia de altura entre el subárbol izquierdo y el subárbol derecho es a lo sumo 

Ventajas:
*Al estar equilibrado permite completar tareas de búsqueda con mayor rapidez y de forma fiable.

Desventajas:
* Algunas tareas como la inserción y eliminación son lentas.

El AVL al ser un árbol equilibrado requiere de ciertas funciones que permiten mantener el árbol equilibrado, esto es realizado mediante rotaciones como las que se muestran a continuación:

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/tiposdenodos.png]]
 
#### d.1.3 Splay
Es un árbol de búsqueda binario con la propiedad adicional de que los elementos a los que se accedió recientemente son de acceso rápido nuevamente.

Ventajas:
*Rendimiento comparable: el rendimiento promedio de casos es tan eficiente como otros árboles. 
*Pequeña huella de memoria: los árboles Splay no necesitan almacenar ningún dato contable Árbol de extensión. 

Desventajas:
*Costo de operaciones son elevados.

El Splay es un árbol que al igual que el AVL debe mantenerse equilibrado y esto se realiza a través de rotaciones, en Build-A-Tree además de utilizar las rotaciones anteriores, añade una nueva rotación. En este fragmento de código se observa la función principal del árbol donde se ejecutan las principales operaciones de rotación.

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/tiposdenodos.png]]

#### d.1.4 BTree
un árbol B es una estructura de datos de árbol autoequilibrada que mantiene los datos ordenados y permite búsquedas, acceso secuencial, inserciones y eliminaciones en tiempo logarítmico . El árbol B generaliza el árbol de búsqueda binaria , permitiendo nodos con más de dos hijos.

Ventajas:
*Las operaciones se realizan con mayor rapidez 
*Minimizan las operaciones en el Disco

Desventajas:
* Es complejo de implementar
El árbol B presenta distintas características como 
[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/tiposdenodos.png]]

## e. Descripción detallada de los algoritmos desarrollados.

***


## f. Implementaciones externas

***

## g. Lecciones aprendidas, donde se describan los retos enfrentados por el equipo y la sugerencia de cómo gestionarlos en el futuro.

***