La clase empezó con las exposiciones acerca de Singleton, Abstract Factory, Facade, Observer y Adapter.
## Singleton (creacional)
Se  utiliza cuando se quiere que una clase tenga un único punto de acceso. 
Ejemplo: no se puede usar la app móvil de los bancos e iniciar sesión en la web a la vez
## Abstract Factory (creacional)
Es una interfaz para la creación de familias objetos relacionadas o dependientes de la creación de clases concretas. Se utiliza cuando un sistema usa varias familias de productos que se relacionan

Ejemplo: la orden de crear un botón puede crear un boton en Windows o en Linux
#### NOTA: el acoplamiento es una baja dependencia de módulos y la cohesión es una alta relación entre clases.

## Facade (estructural)
Se encarga de establecer una interfaz unificada para un conjunto de interfaces de un sistema complejo. En otras palabras crea una interfaz de alto nivel para no tener que interactuar con todos los sistemas y así simplificar la interacción. Este método se utiliza cuando se quiere crear una interfaz muy fácil y cuando hay mucha dependencia y se busca desacoplar las clases.
Ejemplo: los clientes de un banco no acceden a todos los trámites pero solo acceden a unos cuantos métodos mediante la  interfaz del cajero automático.

## Adapter (estructural)
Se encarga de convertir la interfaz de una clase en una interfaz que si sea compatible con la clase que lo necesite.

Ejemplo: un traductor 

## Observer (comportamiento)
Se debe definir una relación de 1 a muchos de manera en que muchos objetos observan a un observado de manera en que si el observado cambia todos los observadores deben de ser notificados. Pero estos solo son notificados de lo que el observador quiera dar información.

En caso de que el observado avise que este solo notifica de que algo sucedió pero a menos de que los observadores soliciten más información no sabrán el cambio exacto que hubo. Esto se aplica cuando hay objetos que dependan del estado de otros. 

### Ventajas y Desventajas
* El observer desacopla el observado de los observadores 
* Permiten una comunicación masiva 
* Si el observado no envía un aviso los observadores no se enteran de que hubo un cambio.

# Patrones de Arquitectura 
Una arquitectura es una tecnología que se usa para dar solución a un problema.
#### NOTA: primero se define la arquitectura y despues el diseño.

## MVC (Model View Controller)
Un [MVC](https://images.app.goo.gl/NL9y2xbyxXDBK6vY6) consta de tres partes
## Controlador
Es el que recibe solicitudes de los usuario a través de las vistas, para luego gestionarlas y decidir que hacer con cada una de ellas.
## Modelo
Es donde se almacenan los datos (Base de Datos)
## Vistas
Es la interfaz gráfica con la que interacciona el usuario.