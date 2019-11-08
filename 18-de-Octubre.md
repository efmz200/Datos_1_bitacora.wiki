Se habla sobre el FEES
# B-tree
* Árbol m-ario 
* Todas las hojas deben estar al mismo nivel 
* Todas las paginas internas menos la raíz tienen un máximo de m branches y un minimo de m/2 branches
* La cantidad de branches lleves en cada pagina debe de coincidir con la cantidad de  branches - 1
* Lo que esta a la izquierda de la llave es menor y lo de la derecha es mayor 
* La raíz debe de tener una maximo de m ramificaciones pero puede tener menos de m/2 
* siempre debe de estar perfectamente balanceado
* Su propósito es disminuir la profundidad para tener un menor impacto en memoria 
* El orden debe de coincidir con el tamaño de los bloques del disco
## Insertar
* Se hace hacia arriba de la raíz
* Si la pagina esta llena se realiza un split: Se separa la hoja en mitades y el dato que esta en el medio sube como raiz 
## Borrar
# Variaciones Árboles B
## B+
* Los datos se almacenan en las hojas
* Los nodos internos almacenan llaves a los hijos 
* los hijos tienen punteros a sus hermanos directos
## B*
* Cada nodo tiene al menos (2m-1)/3 hijos (menos la raíz)
* El proceso de insertar es más lento pero maneja mejor el espacio
* La raiz tiene de 2 a 2[(2m-1)/3]+1 hijos 
* Sus hojas estan al mismo nivel
* Tiene m hijos 
* Puede tener K-1 llaves
* No hace split, hace  corrimientos