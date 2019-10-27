# Lista doblemente enlazada
* Esta lista se puede recorrer ya sea de adelante hacia atrás o de atrás hacia adelante
* Debido a que cada nodo posee dos apuntadores esta lista consume más espacio 

## Insertar al inicio
heah.setAnterior(nuevoNodo)
nuevoNodo.setNext(head)
head=nuevoNodo
# Insertar en medio
se establece un temp que es el nodo anterior a la posicion donde se desea agregar el nodo
temp.getNext.setAnterior(nuevoNodo)
nuevoNodo.setnext(temp.getNext)
temp.setNext(nuevoNodo)
nuevoNodo.setAnterior(temp)
# Eliminar un nodo
se establece un temp que es el nodo anterior a la posicion donde se desea eliminar el nodo
temp.setNext(temp.getNext.getNext)
temp.getNext.setNext(temp)
# Lista Circular
Es una lista sin un final definido, pero se puede saber quien es buscando quien el nodo head
segun la forma en que se va a implementar es mejor apuntar al primero o al ultimo 
* Apuntador al Primero 
Se utiliza en caso de que se borren muchos elementos al final
* Apuntador al Último 
Se utiliza cuando se deben agregar elementos al final, ya que si estuviera en el head habría que recorrer toda la lista 
## Eliminar el Primero
tile.setNext(tile.getNext.setNext)
## Insertar al inicio
nuexoNodo.setNext(tile.getNext)
tile.setNext(nuevoNodo)

# Actividad 1
Se realiza la actividad uno basada en "It's all in how u slice it"