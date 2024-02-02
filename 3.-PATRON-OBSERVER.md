# ¿Qué es el patrón Observer?

Básicamente es lo fundamental para desarrollar programación reactiva, es la relaciona que tienen uno o varios observadores a un sujeto y cuando hay un cambio de estado de un sujeto, los otros observadores son notificados y actualizados dependiendo del contexto.


Se relacionan de esta manera:


1. El sujeto es el que puede cambiar de estado.
2. El Observador es el objeto que necesita ser notificado cuando el sujeto cambia de estado.


En Programación reactiva el patron observe se implementa por bibliotecas y frameworks para poder asi tener un mejor funcionamiento e implementación de la misma.


***

### VENTAJAS

Logra un diseño flexible, también podremos reutilizar codigo en este caso el codigo del observable y un manejo de eventos asíncronos que se producen.


### DESVENTAJAS

Si tenemos demasiados observadores, podría afectar a la carga de procesamiento de servicios sobre todo cuando utilizamos un flujo de datos.