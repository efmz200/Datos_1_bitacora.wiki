# Grafos ( Estructuras de  datos generales)
* Aplicaciones 
1. Química
2. Sociología 
3. Geografía
4. Ing. eléctrica 
5. Ing. Industrial
# Grafo G
Agrupa entidades de manera física o conceptual
* Tiene vértices que representan entidades
* Tiene aristas que representan relaciones
* Puede ser no dirigido (comunicación bidireccional)
* Puede ser dirigido (indica en que dirección se pueden comunicar)
* Si hay comunicación entre dos vértices esta es comunicación directa
* Un grafo con peso posee pesos en todas sus aristas (si alguna no lo tiene este falla)
## Grado de un vértice
* Cualidad de un nodo
* Cantidad de aristas que posee (en un grafo no dirigido)
* Input ( aristas que llegan al vértice) y output (aristas que salen del vértice (en un grafo dirigido)
## Rutas
Es el que marca la ruta de vértices que se deben visitar para ir de un nodo V0 u un Vn pudiendo ser ambos el mismo nodo
* Ciclo
Es una ruta simple en la cual el nodo inicial y final es el mismo 
* DAG
Es un grafo directo no cíclico o sea que no tiene ciclos  
* Grafos conectados
Son grafos que tiene una ruta para unir cualquier par de nodos para todos sus nodos 
* Grafos fuertemente conectados
Son grafos conectados y dirigidos
## Implementaciones
* Matricres de adyacencia ( estas se utilizan cuando los grafos poseen muchas aristas) 
Se pone un 1 si hay una relación directa y un 0 si no la hay 
![](https://github.com/efmz200/Datos_1_bitacora/blob/master/98035738-78A4-423F-B561-64E0479600BE.jpeg)
* Lista de Adyacencia 
Se representa cada nodo y sus conecciones directas
![](https://github.com/efmz200/Datos_1_bitacora/blob/master/Listas_de_adyacencia.jpg)
## Recorridos
* Se deben visitar todos los nodos iniciando desde un nodo en específico
## Algoritmos de recorrido simple 
* V --> es la cantidad de vértices del grafo
* W --> son los nodos visitados --> al inicio solo  contiene el nodo inicial

## Breath-First
Usa un queue que contiene los vértices visitados 
* Trabaja mediante FIFO
![](https://github.com/efmz200/Datos_1_bitacora/blob/master/breadth.png)
## Depth-First
* Trabaja mediante LIFO
![](https://github.com/efmz200/Datos_1_bitacora/blob/master/depth.png)

# La ruta más corta 
## Dijkstra 
* Trabaja desde un nodo específico
* Da la ruta con el menor peso
* Este es un algoritmo voraz que toma la mejor decisión según la información que tenga a disposición
