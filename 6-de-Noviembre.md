Actividad 4
# Algoritmo de Warshall
* Este algoritmo es similar al Floyd 
* Su función es comprobar si existe ruta entre los nodos del grafo 
# Minimal Spanning tree
* Es un grafo no dirigido que es usado para modelos de relación simétrica entre los vértices del grafo 
* Es un subgrafo que tiene todos los vértices cuya suma de aristas suma el peso mínimo
* Si el grafo tiene n vértices, el árbol tiene n-1 aristas
* Si agrego 1 arista automáticamente se crea un ciclo 
* Si todos los vértices están en el árbol es un grafo conectado
* Hay dos formas de obtener el árbol de expansión mínima:
1. Algoritmo de Prim
* El árbol crece de manera sucesiva 
* Al final de todos los vértices se agrega y se calcula el peso de las aristas 
* En cada iteración se calcula el vértice con el menor costo según las entradas disponibles
2. Algoritmo Kruskal
* Aceptan las aristas siempre y cuando no formen un ciclo 
* Al inicar crea un bosque de árboles de vértices y conforme se va ejecutando se va uniendo para crear un solo árbol.