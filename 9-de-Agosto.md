# Utilidad del UML (revisar título)
## Comunicar
Se debe de comunicar la estructura y el comportamiento deseado del programa que se quiere construir.
## Visualizar y controlar 
Se utiliza para tener tener un control del sistema, visualizando y controlando la arquitectura de dicho sistema. 
##Entender 
Se debe entender el porqué de las cosas (motivo de desarrollo) para poder darle una mejor solución `
## Gestionar riesgos
Se identifica un riesgo, se analiza, se establecen planes para confrontarlos y en dado caso de no poder prevenirlos se deben de aceptar y buscar la forma de mitigarlo para que cause el menor daño posible.
## Modelado
Es una representación abstracta de algo real.

# Diagramas de clases 
Es una vista estática debido a que no se puede ver cómo se comporta el programa durante la ejecución. 
Permite capturar la estructura de los objetos con estructuras y métodos.
### NOTA: el diagrama de dominio solo se utiliza para entender el problema y solo se ponen objetos que sean parte del problema y no de la solución.

## Representación de una clase en UML
[Representacion](https://images.app.goo.gl/FqGHPsrMZFWfDJDX7)
## Lineas de diagramas UML
[Relaciones](https://images.app.goo.gl/PZE2P7nmBRgaeoNP9)
# Relaciones de Asociación 
Cuando es consigo misma es una asociación reflexiva y cuando es con otra clase la relación es binaria
En una relación se debe de usar la multiplicidad, se le debe poner un nombre a la relación que debe ser un verbo que describa la relación
## Agregación y Composición 
Ambos tienen un contenedor y un contenido. 

La [Relación de Agregación](https://images.app.goo.gl/BywXGtdTnoZh7AVPA) es una relación débil donde si el contenedor deja de existir los contenidos siguen con su vida. 

La [Relación de Composición](https://images.app.goo.gl/WYJtj58bKaedxHz48)  es una relación fuerte en la cual si el contenedor deja de existir el contenido también lo hace. 
## Relación de Generalización 
La [Relación de Generalización](https://images.app.goo.gl/MmcYwSo3JbEuoy5E7) se utiliza para representar la herencia.

## Relación de Realización
La [Relación de Realización](https://images.app.goo.gl/Z8rm1ccPVMFgSBtz5) es la que se usa para representar una sobre escritura