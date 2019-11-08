# Radix Sort (O=Nlogv2(N))
* Trabaja con bases numéricas (radix decimal=10, radix binario=2)
* Descompone los Keys en dígitos
# Quick Sort (O=Nlogv2(N))
crea subarreglos y se llama recursivamente dentro de estos 
* Se obtiene un pivote ( (indice mayor - indice menor)/2)
# Algoritmos de busqueda
Se deben de realizar en estructuras ordenadas 
## Binaria (O=log N )  
busca la mitad y busca si es menor o mayor 
## Interpolation Search ( O=N )
* Variación de la búsqueda binaria
* Trata de buscar una mejor "Mitad" 
* Mitad= low + ((number - array[low])*(high-low))/(array[high]-array[low])
* Lo demás es igual al binario 
## Hash Search
Estructura que tiene una función para mapear un conjunto de datos en uno mas pequeño 
* Varias llaves se pueden asociar a un mismo índice 
* Cada  slot es un bucket
* Transforma llaves en índices
* No se usa la función identidad
* Restas sucesivas ---> con identidad 
### Aritmética Modular
Usa un número primo que define la cantidad de buckets 
### Mid-square Method 
Se eleva el número al cuadrado y todo el número a la mitad 
### Truncation Method 
Ignora una parte del key y usa el resto
### Folding method 
Divide las Keys en partes y las une con operaciones aritméticas 

El problema del hash es que las colisiones ya que dos keys pueden tener el mismo índice. 
Estas son son imposibles de evitar por lo que hay que escoger bien el método para poder tener la menor cantidad de colisiones.
