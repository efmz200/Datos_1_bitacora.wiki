# Algoritmos de Búsqueda
## Que es un algoritmo?
Es un conjunto de instrucciones precisas y finitas que resuelven un problema. Estas no deben de ser ambiguas y deben ser efectivas
* Los algoritmos son efectivos y se busca que sean eficientes
* Tienen Input y Output
## Análisis de algoritmos 
Cuando se va a realizar un análisis de algoritmos se debe de tomar una variable sobre la cual se van a comparar.
### Factores que afectan un algoritmo
* Rendimiento del equipo (del tarro) 
* El lenguaje en el que se creó
* El diseñador de dicho algoritmo
* El tamaño del Input
* El compilador que se utiliza
La eficiencia se debe de evaluar en **Tiempo** y en **Espacio**
### Modelos de Análisis de algoritmos 
* Empírico
Se realiza mediante benchmarks, es el más sencillo ya que solo se corren ambos algoritmos a la vez en el mismo entorno. Este método es el menos profesional
* Simulacional
En este caso se definen casos de pruebas para poder recopilar la información de los resultados para con estos analizar el algoritmo. 
Este método es más profesional, pero en muchas ocasiones es imposible tener pruebas para todos los flujos o casos posibles.
* Analítico
Es un modelo matemático de tiempo y espacio considerando todos los posibles escenarios
Este determina el tiempo que tarda el algoritmo en ejecutarse basándose en los ciclos del reloj. Tomando en cuenta cuantas instrucciones por ciclo ejecuta o bien cuantos ciclos tarde en ejecutar una instrucción.
El **T** es una constante de tiempo que dura el CPU en realizar una operación fundamental. La cantidad de T que se realizan en el programa es la manera en que se evalúa la cantidad de instrucciones que se realizan.
#### Instrucciones Elementales
* Lógicas (sumas,restas)
* Aritméticas (==, +!)
* Jumps (returns)
* Asignaciones o accesos ( Arreglo [3], a = 8 )
* Corrida de bits
 
# Algoritmos de Ordenamiento (O n^2)
El objetivo de ordenar es poder facilitar la búsqueda 
El criterio para escoger el algoritmo de ordenamiento apropiado es la cantidad de datos a ordenar 
## Selection Sort
Se busca el valor más pequeño de la lista (o el  mayor según como se requiera) y se inserta una nueva lista, este proceso se repite hasta ordenar todos los datos)
Es ineficiente porque crea una lista nueva, una alternativa es realizar swaps para disminuir el espacio en memoria 
Entre más comparaciones se hacen más eficiente es.