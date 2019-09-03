Se leen las instrucciones del proyecto y se aclara dudas 
### se continúa el tema de arreglos 
La primera posición de un arreglo se marca con un 0 y la última es el largo -1. Los arreglos poseen acceso indexado lo que permite acceder a una posición en específico del arreglo.
* a[5]=3 <— se utiliza para establecer un valor de esa celda 
* x=a[5] <— se utiliza para trabajar con el dato
* En memoria los datos del arreglo deben de estar guardados de manera secuencial
* Hacer un arreglo más largo es muy caro, ya que se crea un arreglo nuevo con los datos que se agregaron y el arreglo anterior sigue existiendo.
* Si se quiere agregar un dato entre otros ya esxistentes debo correr los datos a la derecha para despejar ese espacio

# Matriz 
Es un arreglo de arreglos o un arreglo bidimesional 
*int [][] matriz= new int[filas][columnas]

# Linked List (Listas Enlazadas)
Es una estructura de datos donde cada elemento es un nodo, el cual es un objeto separa y no necesariamente esta secuencialmente en memoria. Esto es posible ya que cada nodo posee la información del dato que le sigue con su respectiva dirección, cuando un nodo apunta a null s significa que es el último.
La lista enlazada es una estructura de dato dinámica, ya que la cantidad de nodos no es fija, o sea que esta puede crecer o decrecer.
* Si algún nodo no está referenciado será eliminado por el recolector de basura de Java 
* Hay mas de una manera de implementar listas enlazadas 
* El índice de la lista pues empezar en 0 o en 1 

![](https://i.imgur.com/9WjD6L0.jpg)

## Clase linked list
## Nodos

## Inserción de elemento 
Se crea un nodo temporal que se apunta al nodo de la posición siguiente que se desea agregar y el nodo que referenciaba a este se apunta al temporal 
![](https://i.imgur.com/2HMfJlv.jpg)

# Inserción al inicio
Se crea un nodo auxiliar que apunta a la cabeza de la lista y luego se apunta la cabeza al auxiliar 
![](https://i.imgur.com/5TuPbYG.jpg)

## Eliminar un elemento 
Para eliminar un elemento se debe apuntar el nodo anterior del nodo a eliminar al siguiente del mismo.
![](https://i.imgur.com/5xs82cS.jpg)