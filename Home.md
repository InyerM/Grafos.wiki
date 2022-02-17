# GRAFOS

En este proyecto podemos encontrar cuatro recorridos de grafos muy reconocidos, podremos formar nuestro propio grafo
y ver los recorridos que este puede hacer, a continuación una explicación de como funciona.

## Bloc de notas
Este proyecto funciona con archivos, por lo que para leer el grafo que ingresa el usuario, necesitaremos de un archivo .txt
en el cuál su contenido cumpla las siguientes normas.

![image](https://user-images.githubusercontent.com/81336145/154529082-e633e929-e103-43bc-9ba5-96754c7469a7.png)

### Ejemplo de archivo

![image](https://user-images.githubusercontent.com/81336145/154529914-6905044e-ee03-40d7-818c-07f32f834be8.png)

## Recorridos
En el proyecto, tenemos los siguientes cuatro recorridos:

* BFS: Formalmente, BFS es un algoritmo de búsqueda sin información, que expande y examina todos los nodos de un árbol sistemáticamente para buscar una solución. El algoritmo no usa ninguna estrategia heurística.

* DFS: Una Búsqueda en profundidad (en inglés DFS o Depth First Search) es un algoritmo de búsqueda no informada utilizado para recorrer todos los nodos de un grafo o árbol (teoría de grafos) de manera ordenada, pero no uniforme. Su funcionamiento consiste en ir expandiendo todos y cada uno de los nodos que va localizando, de forma recurrente, en un camino concreto. Cuando ya no quedan más nodos que visitar en dicho camino, regresa (Backtracking), de modo que repite el mismo proceso con cada uno de los hermanos del nodo ya procesado.

* Dijkstra: La idea subyacente en este algoritmo consiste en ir explorando todos los caminos más cortos que parten del vértice origen y que llevan a todos los demás vértices; cuando se obtiene el camino más corto desde el vértice origen hasta el resto de los vértices que componen el grafo, el algoritmo se detiene. Se trata de una especialización de la búsqueda de costo uniforme y, como tal, no funciona en grafos con aristas de coste negativo (al elegir siempre el nodo con distancia menor, pueden quedar excluidos de la búsqueda nodos que en próximas iteraciones bajarían el costo general del camino al pasar por una arista con costo negativo).

* Kruskall: El algoritmo de Kruskal es un algoritmo de la teoría de grafos para encontrar un árbol recubridor mínimo en un grafo conexo y ponderado. Es decir, busca un subconjunto de aristas que, formando un árbol, incluyen todos los vértices y donde el valor de la suma de todas las aristas del árbol es el mínimo. Si el grafo no es conexo, entonces busca un bosque expandido mínimo (un árbol expandido mínimo para cada componente conexa). Este algoritmo toma su nombre de Joseph Kruskal, quien lo publicó por primera vez en 1956​. Otros algoritmos que sirven para hallar el árbol de expansión mínima o árbol recubridor mínimo son el algoritmo de Prim, el algoritmo del borrador inverso y el algoritmo de Boruvka.

![image](https://user-images.githubusercontent.com/81336145/154531597-d04744c3-f899-42b5-9de1-2bbb01af340a.png)

## Resultados de los recorridos
Teniendo en cuenta el grafo que se creo anteriormente, estos serían los respectivos recorridos.

![image](https://user-images.githubusercontent.com/81336145/154532798-78691cff-fbe7-4926-90b2-8554220f2d18.png)

### BFS

![image](https://user-images.githubusercontent.com/81336145/154532935-ddf54383-9145-4ad4-abf4-5f106dc90576.png)
![image](https://user-images.githubusercontent.com/81336145/154532960-a504cd92-134a-45c7-8979-7639fd85962d.png)

### DFS

![image](https://user-images.githubusercontent.com/81336145/154533182-101d1e02-4099-4017-9b76-b9c6a4215db5.png)
![image](https://user-images.githubusercontent.com/81336145/154533201-fcf88434-65f2-47de-8519-07c6dab42312.png)


### Dijkstra

![image](https://user-images.githubusercontent.com/81336145/154533563-ac932ccd-3d19-414e-a70c-0dd2b549677f.png)
![image](https://user-images.githubusercontent.com/81336145/154545999-64656cfa-533d-4440-8280-590a70555b0e.png)
![image](https://user-images.githubusercontent.com/81336145/154533620-157adb5d-966d-4af5-8720-ae547dfbb7bc.png)

### Kruskal

![image](https://user-images.githubusercontent.com/81336145/154546097-3f7a0a79-595c-4623-91de-b3be5f7041f1.png)

### Conclusión

En conclusión, este proyecto fue realizado para satisfacer las necesidades de realizar algunos recorridos de grafos aprendidos en el curso de estructura de datos, cualquier dato, opinión y crítica constructiva, será muy importante para mí, gracias.








