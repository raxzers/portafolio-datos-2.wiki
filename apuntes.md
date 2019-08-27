# Apuntes de CE-2103 Algoritmos y Estructuras de Datos II
## Sistema operativo
Se define como software que esta por encima del hardware.

Provee:
* API(interfaz de programación de aplicaciones) para los desarrolladores para abstaer recuersos
* Maneja los recursos de la pc

Funciones principales (gestion):
* procesos
* memoria
* entrada y salidas (I/O)
* discos
## Gestión de la memoria
El RAM es un recurso valiosos conforme mejora la tecnologia aumenta la capacidad y abarata costo, pero los programas cada vez se hace  grandes.
Existen diferentes esquemas de gestion para la multiprogramción y estos se creacaron desde los inicios de las computadoras digitales:
* ### Sin abstraccion
  * el ram se utiliza como un bloque 
  * para llegar a la multiprogramcion se realizan los intercambios de  los programas
  * para evitar que la instrucciones de los programas realizaran cambios en otros programas se realza un conteo de todas las instrucciones y se le suma a los saltos **reubicacion estatica**.
* ### Espacio de direcciones 
  * Cada programa es asignado a un bloque.
  * aparte de las instrucciones se agregan dos registros adicionales **Base** y **limite**.
  * **Base** es donde empieza el programa. 
  * **limite** la longitud de el programa.
  * se utiliza el intercambio para la multiprogramacion donde caraga **TODO** programa en el ram.
* ### Memoria vitual
  * Cada programa es separado por paginas que son un conjunto de instrucciones. 
  * todas la pagias son de un tamaño fijo.
  * la memomria vitual es una abstraccion  del RAM **No existe en Fisico**.
  
## Gestión de la memoria (codificacion)
Un proceso es un programa en ejecución. ademas tiene una estructura bien definida
### Memory layout
![alt text](https://cdncontribute.geeksforgeeks.org/wp-content/uploads/memoryLayoutC.jpg)
#### Stack
* utiliza el esquema **LIFO**
* Compuesto por stack frames
  * estos frames son formados por los metodos en el tiempo de ejecución
  * cuando el metodo termina  el frame se libera y sigue el que esta debajo
  * estos frames guardan:
      * Variables automaticas
      * la linea de retorno para  cuando  termina la ejecución
      * argumentos llamados
  * es auto gestionado y trasparante
#### Heap
* Gestionado por el programador
* tiene una interacion directa con la memoria
* interaccion:
  * Reservar
  * liberar
  * redimensionar
* en terminos de **C**:
  * Malloc
  * Calloc
  * Realloc
  * Free
 
**¿se puede evitar el usar el heap?**

**Sí**,depende del lenguaje de programacion pero se pierde:

 Estructuras  de datos interesantes
 
**__Con una gran poder conlleva una gran resposabilidad__**

**Memory Leak** cuando no se libera lo que se utiliza

Cuando se tiene espacios libres, pero no continuos se le dice que esta fragmentado, el proceso de desfragmentado tiene su costo.

##### cuando se usa
* depende de la logica del programa
* bloques muy largos
* variables que necesitan estar mucho tiempo
* estructuras que crecen de forma dinamica


|  | heap | stack |
| --------- | --------- | --------- |
|+ | tiempo de vida |conveniete |
|  |gestion de memoria |eficiente|
|  ||copia locales|
|-| más trabajo, | poco tiempo de vida|
|  |mas errores|comucacion restringida|

