---

---
------------
En inteligencia artificial, muchos problemas pueden formularse como la búsqueda de un camino desde un estado inicial hasta un estado objetivo dentro de un espacio de estados.
Resolver el problema implica explorar sistemáticamente las posibles configuraciones del entorno hasta encontrar una solución válida.

> Antes de incorporar heurísticas o conocimiento adicional, es necesario comprender las estrategias más básicas de exploración

![[laberinto.png|300]] ![[15-puzzle.png|313]]

![[map.png]]

## Introducción
En Inteligencia Artificial, muchos problemas pueden modelarse como **problemas de búsqueda en un espacio de estados**.  
La idea central es simple: partimos de un **estado inicial**, el agente puede ejecutar **acciones** que transforman ese estado en otros posibles, y el objetivo es encontrar una **secuencia de acciones** que conduzca a un **estado objetivo**.

Este enfoque permite formalizar problemas muy distintos (rompecabezas, planificación, navegación, juegos, etc.) bajo una misma estructura matemática y algorítmica.

Un problema de búsqueda se define mediante los siguientes componentes:
- **Agente (agent):**  
    Entidad que percibe su entorno y actúa sobre él con el objetivo de alcanzar un estado deseado.
- **Estado (state):**  
    Representa una configuración concreta del entorno relevante para el problema. Describe “cómo están las cosas” en un momento dado.
- **Estado inicial (initial state):**  
    Estado desde el cual comienza la ejecución del agente.
- **Acciones (actions):**  
    Conjunto de decisiones o movimientos que el agente puede ejecutar desde un estado determinado.
- **Modelo de transición (transition model):**  
    Función que describe cómo cambia el estado al aplicar una acción. Formalmente, indica qué estado resulta de ejecutar una acción en un estado dado.
- **Espacio de estados (state space):**  
    Conjunto de todos los estados que pueden alcanzarse desde el estado inicial mediante alguna secuencia de acciones.
- **Estado objetivo (goal state):**  
    Criterio que permite determinar si el problema ha sido resuelto. Un estado satisface el objetivo si cumple ciertas condiciones predefinidas.
- **Costo de ruta (path cost):**  
    Valor numérico asociado a una secuencia de acciones. Permite comparar soluciones, por ejemplo para encontrar la más corta, la más barata o la más eficiente.

### Ejemplo: el 8-puzzle como problema de búsqueda
El **8-puzzle** es un clásico problema de búsqueda en Inteligencia Artificial. Consiste en un tablero de 3×3 con ocho fichas numeradas y un espacio vacío. El objetivo es mover las fichas hasta alcanzar una configuración determinada, utilizando el menor número posible de movimientos.

Basandonos en las definiciones anteriores, modelemos el problema:

#### 1. Agente

El **agente** es el solucionador del rompecabezas.  
Su tarea es decidir qué ficha mover en cada paso para alcanzar el estado objetivo.

#### 2. Estado

Un **estado** es una configuración completa del tablero en un momento dado.

Ejemplo de estado:
```
3 8 1 
6 2 5 
_ 4 7
```
Cada estado describe exactamente la posición de todas las fichas y del espacio vacío.

#### 3. Estado inicial

Es la configuración desde la cual comienza el problema:
```
3 8 1
6 2 5
_ 4 7
```
Este es el punto de partida del agente.

#### 4. Acciones

Las **acciones** posibles son mover el espacio vacío en una de las direcciones permitidas:
Las **acciones** posibles son mover el espacio vacío en una de las direcciones permitidas:
- Arriba
- Abajo
- Izquierda
- Derecha
(Siempre que el movimiento sea válido dentro del tablero).

Por ejemplo, desde el estado inicial, el espacio vacío puede moverse **arriba** o **derecha**.

#### 5. Modelo de transición

El **modelo de transición** define el resultado de aplicar una acción en un estado.

Ejemplo:
- Acción: mover el vacío hacia arriba
- Resultado:
```
3 8 1 
_ 2 5 
6 4 7
```
Formalmente:  `Transition(estado, acción) → nuevo estado`

#### 6. Espacio de estados

El **espacio de estados** está formado por **todas las configuraciones alcanzables** desde el estado inicial sea mediante cualquier secuencia válida de movimientos.

En el 8-puzzle:
- Existen 9! configuraciones posibles.
- Solo **la mitad** son alcanzables desde un estado dado (por una propiedad de paridad).
El algoritmo de búsqueda explora este espacio hasta encontrar el objetivo.

#### 7. Estado objetivo

En este caso, el estado objetivo es:
```
1 2 3
8 _ 4
7 6 5
```
El problema se considera resuelto cuando el agente alcanza exactamente esta configuración.

#### 8. Costo de ruta

El **costo de ruta** suele definirse como:
- Costo 1 por cada movimiento.

De esta forma:
- El costo total de una solución es la cantidad de movimientos realizados.
- El objetivo típico es minimizar este costo (encontrar la solución más corta).

> Es importante entender que si bien existen varias soluciones para un mismo problema partiendo del mismo estado y con el mismo objetivo, no todas son OPTIMAS. 
> Es importante que nuestra IA encuentre la solución mas optima y no la primera

### Nodos 
Los problemas de búsqueda suelen representarse mediante **grafos de búsqueda**.  
En este contexto, un **nodo** no es simplemente un estado, sino una estructura que encapsula información adicional necesaria para el algoritmo.

Un nodo contiene:
- **Estado (state):**  
    La configuración del problema que el nodo representa.
- **Padre (parent):**  
    Referencia al nodo desde el cual se generó este nodo. Permite reconstruir la solución una vez alcanzado el objetivo.
- **Acción (action):**  
    Acción aplicada sobre el nodo padre para obtener este nodo.
- **Costo de ruta (path cost):**  
    Costo acumulado desde el estado inicial hasta este nodo, calculado como la suma de los costos de las acciones aplicadas.

> Es importante destacar que **dos nodos distintos pueden representar el mismo estado**, pero con diferentes costos, padres o profundidades.

### Frontera (Frontier)

La **frontera** (_frontier_) es el **conjunto de nodos generados pero aún no explorados**.
Intuitivamente, la frontera representa:
>* “los nodos que ya conocemos, pero todavía no hemos expandido”.*


La frontera es una **estructura de datos clave**, ya que:
- Define qué nodo se explora a continuación.
- Determina el comportamiento del algoritmo de búsqueda.

Según el algoritmo, la frontera puede implementarse como:

- una **pila** (DFS),
- una **cola** (BFS),
- una **cola con prioridad** (UCS, A*).

### Algoritmo básico de búsqueda (esquema general)
Muchos algoritmos de búsqueda comparten el siguiente esquema general:

1. Inicializamos la **frontera** conteniendo únicamente el nodo correspondiente al estado inicial.
2. Creamos un conjunto de **nodos visitados** (inicialmente vacío).
3. Repetimos:
    - Si la frontera está vacía, **no existe solución**.
    - Extraemos un nodo de la frontera.
    - Si el estado del nodo satisface la condición de objetivo, **devolvemos la solución** y terminamos.
    - Agregamos el nodo al conjunto de visitados.
    - **Expandimos** el nodo:  
        generamos sus nodos sucesores y los agregamos a la frontera **solo si no se encuentran ni en la frontera ni en el conjunto de visitados**.

### Búsqueda en profundidad (Depth-First Search, DFS)
#### Definición

La **búsqueda en profundidad (DFS)** explora el espacio de estados **profundizando lo máximo posible por un camino antes de retroceder**.

Conceptualmente:

> “Avanzar todo lo que se pueda hacia adelante antes de probar alternativas”.

#### Implementación
- La frontera se implementa como una **pila (LIFO)**.
- El último nodo agregado es el primero en explorarse.

#### Características

- Puede encontrar soluciones rápidamente si el objetivo está “profundo”.
- **No garantiza encontrar la solución más corta**.
- Puede quedar atrapado en ramas profundas o infinitas (si no se controla).
- Requiere poca memoria comparado con BFS.

![[DFS.gif]]

### Búsqueda en anchura (Breadth-First Search, BFS)

#### Definición

La **búsqueda en anchura (BFS)** explora el espacio de estados **nivel por nivel**, expandiendo primero todos los nodos a una cierta profundidad antes de avanzar a la siguiente.

Conceptualmente:
> “Explorar primero todas las soluciones cercanas al inicio”.

#### Implementación
- La frontera se implementa como una **cola (FIFO)**.
- El primer nodo agregado es el primero en explorarse.

#### Características
- **Garantiza encontrar la solución más corta** (si todos los costos son iguales).
- Explora de forma sistemática todo el espacio cercano al inicio.
- Puede requerir **mucha memoria**, ya que mantiene muchos nodos en la frontera.
![[bfs.gif]]

### Comparación rápida

| Algoritmo | Estructura de frontera | Encuentra solución óptima | Uso de memoria |
| --------- | ---------------------- | ------------------------- | -------------- |
| DFS       | Pila (LIFO)            | ❌ No                      | Bajo           |
| BFS       | Cola (FIFO)            | ✅ Sí (costos uniformes)   | Alto           |

