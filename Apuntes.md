# Apuntes de CE-2103 Algoritmos y Estructuras de Datos II
## Sistema operativo
Se define como software que esta por encima del hardware.

Provee:
* API(interfaz de programación de aplicaciones) para los des arrolladores para abstraer recursos
* Maneja los recursos de la pc

Funciones principales (gestión):
* Procesos
* Memoria
* Entrada y Salidas (I/O)
* Discos
## Gestión de la memoria
El RAM es un recurso valiosos conforme mejora la tecnología aumenta la capacidad y abarata costo, pero los programas cada vez se hace  grandes.
Existen diferentes esquemas de gestión para la multi-programción y estos se crearon desde los inicios de las computadoras digitales:
* ### Sin abstracción
  * RAM se utiliza como un bloque 
  * Para llegar a la multi-programación se realizan los intercambios de  los programas
  * Para evitar que la instrucciones de los programas realizaran cambios en otros programas se realza un conteo de todas las instrucciones y se le suma a los saltos **reubicación estática**.
* ### Espacio de direcciones 
  * Cada programa es asignado a un bloque.
  * Aparte de las instrucciones se agregan dos registros adicionales **Base** y **limite**.
  * **Base** es donde empieza el programa. 
  * **Limite** la longitud de el programa.
  * Se utiliza el intercambio para la multi-programación donde cagara **TODO** programa en el RAM.
* ### Memoria virtual
  * Cada programa es separado por paginas que son un conjunto de instrucciones. 
  * Todas la paginas son de un tamaño fijo.
  * La memoria virtual es una abstracción  del RAM **No existe en Físico**.
  
## Gestión de la memoria (codificación)
Un proceso es un programa en ejecución. ademas tiene una estructura bien definida
### Memory layout
![Memory layout](https://cdncontribute.geeksforgeeks.org/wp-content/uploads/memoryLayoutC.jpg)
#### Stack
* Utiliza el esquema **LIFO**
* Compuesto por stack frames
  * Estos frames son formados por los métodos en el tiempo de ejecución
  * Cuando el método termina  el frame se libera y sigue el que esta debajo
  * Estos frames guardan:
      * Variables automáticas
      * Linea de retorno para  cuando  termina la ejecución
      * Argumentos llamados
  * Es auto gestionado y trasparente
#### Heap
* Gestionado por el programador
* Tiene una interacción directa con la memoria
* Interacción:
  * Reservar
  * liberar
  * Re-dimensionar
* En términos de **C**:
  * Malloc
  * Calloc
  * Realloc
  * Free
 
**¿Se puede evitar el usar el heap?**

**Sí**,depende del lenguaje de programación pero se pierde:

 Estructuras  de datos interesantes
 
**__Con una gran poder conlleva una gran responsabilidad__**

**Memory Leak** cuando no se libera lo que se utiliza

Cuando se tiene espacios libres, pero no continuos se le dice que esta fragmentado, el proceso de des-fragmentado tiene su costo.

**Cuando se usa** 
* Depende de la lógica del programa
* Bloques muy largos
* Variables que necesitan estar mucho tiempo
* Estructuras que crecen de forma dinámica


|  | Heap | Stack |
| --------- | --------- | --------- |
|+ | Tiempo de vida |Conveniente |
|  |Gestión de memoria |Eficiente|
|  ||Copia locales|
|-| Más trabajo, | Poco tiempo de vida|
|  |Más errores|Comunicación restringida|

## Punteros
* Manipulan la memoria
* Almacena direcciones donde se guarda informaciónç
* Tamaño de un int
* Especificar el tipo
  * Revisar errores
  * Cuantos bytes se van a usar
* Maneja el heap
* **&**: asigna el valor de puntero
* *: El valor que a punta el puntero 
* Valor default **bad value** _dirrecion random_ 
* Desreferenciar un puntero nulo causa **Runtime error**
 ###  Tipo de datos especial
 * int*
 * double*
 * struct*
 * void *
### Compartir (share)
* **Definición :** más de un puntero apuntando a una misma direccion
* tipos:
   * Shallow copy
   * Deep copy

![shallow y deep](https://jshowers.com/wp-content/uploads/2017/02/deep_vs_shallow_copy.png)
### Arreglos 
* Bloque **continuo** de memoria
* Cuando se des-referencia empieza en el primer espacio del arreglo
### Referencias 
* Casi son punteros
* C y C++ son punteros y en otros lenguajes  son referencias
* Depende del contexto es diferente el paso de parámetros
* C++ aguanta referencia, implícitamente, hace & o * 
### Paso de parámetro
* **Valor** copia de la variable __Deep copy__
* **Referencia** modifica el original (pasa en puntero ) __Shallow copy__
> En Java los punteros son implícito:
> * Hay menos errores, pero es más lento  
> * El recolector de basura  pasa cierto tiempo y tiene dos fases
>   * El marcado de  zona que no son llamadas
>   * Reclamo de dichas zonas en  memoria
## Analisis  de algoritmos
Conjunto de instrucciones finitas y precisas efectiva.
Carateristicas
* Finita
* Precisa
* I/O
* Efectiva
* Deterministico


**Efectivo VS Eficiente**
![](http://ayshaakter.com/wp-content/uploads/2017/05/effectiveness-vs-efficiency-quote-peter-drucker.jpg)

* Efectivo: que lo haga
* Eficiente: que lo haga de la mejor manera

¿Como se puede repersentar?
* Pseudocodigo
* Lenguaje natural (ambiguo)
* Formal (muy tecnico)
* Diagrama de flujo

Razón para analizar algoritmos
* Consumo de recursos
* Evaluar si se puede aplicar en otro contexto
* Comparar otros similares
* Clasificar problemas
* Predecir rendimiento
* Mejorarlo y enteder como funciona

Factores que afecta
* OS
* Compilador
* lenguaje de programacion
* Dearrollador
* Tamaño de la entrada
* Aplicaciones que esta corriendo en el mismo tiempo

Comparacion
* Tiempo 
* Espacio
* cualquier otra parte de la pc

Modelos de comparacion
* Empirico: benchmark
* Simulacional: caso de prueba
* Analitico: modelos matematicos 

Complejidad
* Tiempo
* Espacio

Complejidad temporal
* Tiempo que necesita
* Tamaño de input 
* Es tipo de complejidad se enfoca en operciones primitivas
* Analiza como crece la funcion mediante la estimacion de instucciones elementales

Velocidad de CPU
* Medida en hertz
* Instrucciones por
  * Ciclo
  * Segundo
  * Contar instrucciones elemetales

Instrucciones elementales
* __T__ variables que depende en tiempo para ser ejecutadas
* __T__  depende del hardware y la arquitectura


Tipos
* Aritmetica basica
* Bitwise operadores (corrimientos)
* Operadores logicos
* Saltos (return)
* Acceso a estructuras indexadas
* Asignacion
* Declaracion

For
* n(t+1) en la comparacion (salvo sea el caso que haya un break)
* n(t+x) donde x sea todas la instruccciones dentro del ciclo

**Importante**
Se analiza que hace lo que más importa en otras palabra lo que hace que crezca
El conteo es lento

Escenarios
* Peor
* Mejor
* Promedio

En un algoritmo existen: 

Problemas comunes (normales en codigo usual):
* Constante
* Logarítmico
* Lineal
* Lineal logarítmico
* Cuadrático
* Cubica

Problemas raros (batir barro):
* Exponencial
* Factorial

Notación Asintotica
* Se analiza en el limite
* Comportamiento del algoritmo con grandes inputs
* Big(O)

## Algoritmos de Búsqueda
* Secuencial O(N)
* Binario O(log(N))
* Interpolación O(N)
* Hash 

### Interpolación
   ![formula](https://www.codewhoop.com/assets/img/interpolation-search-1.51fe6298.png)

### Hash (Llave -> funcion -> Indice )

Conjunto grande -> Hash -> Conjunto pequeño

**Slot** conjunto de llaves

 Funcion + basica __funcion identidad__ (No Usada)

Tipos 
* Restas Sucesivas
* Aritmetica modular # primo = # Baldes
* Mid square  2ⁿ -1 
* Truncacion
* Folding 

**Problema #1 con el hash**

**_Colisiones (2 o + llaves en un mismo indice)_**

* No se pueden evitar
* Buscar otra funcion que aminore las colisiones 

Como manejar las colisiones 

### Pathfinding

![pathfinding](https://happycoding.io/tutorials/libgdx/images/pathfinding-12.png)

Normalmente, se usa para resolver laberintos; esta basado en el algoritmo de dijkstra donde busca lla ruta mas corta entre 2 puntos donde se corre en una matriz y cada celda es un nodo.

[link pathfinding js]: https://qiao.github.io/PathFinding.js/visual/

Tipos
* + Simple: sin obstaculos

![sin obstaculos](https://i.stack.imgur.com/9pe82.png) 

* Random Bouncing (bateo entre obstaculos)
* Objects tracing (bordea la pared)
  * Breadth-First:desde una celda visita las celdas I iteracion 1 celda, II iteracion 2 celdas ...
  * Distance-First diferente entre vertical y Horizontal con diagonales, la diagonales + costo
* Heuristico: no necesariamente con la misma entrada obtine la misma salida Ejm: A*

#### A* a estrella

![a estrella](https://cdncontribute.geeksforgeeks.org/wp-content/uploads/a_-search-algorithm-5.png)

Este  es un algoritmo preciso, rapido, es comunmente usado en juego para los mapas.

**¿Como funciona?**

* **Punto inicial** entra al open list
* Revisa las celdas adyacentes y lo agrega
* Cuando agrego los adyacentes el padre lo meto al open list
* Costo F = G + H
* **G**: punto inicial a cualquier otro punto de la matiz (horizontal, vertical = 10) (diagonales 14)
* **H**: costo total de una posicion al final

**como calcular H**

_euclides_
* dx = posicion final x - actual x
* dy = posicion final y - actual y
* H = √(dx²+dy²)

_manhattan_
* dx =  final x - actual x
* dy =  final y - actual y
* H = dx²+dy²

## UML

Debe de existir un blance entre la planificacion y la ejecucion de un proyecto.

**Metodologias**

* Desarrrollo
* Gestion de proyecto
* Estandares y Frameworks

### Conceptos

1. **Objeto**: Empaqueta datos _(atributos)_ y procedimientos_(metodos)_. La interaccion de objetos via mensajes.
1. **Encapsulacion**: ocultar el acceso de variables
1. **Firma de un metodo**: Nombre , parametros de entrada y la salida 
1. Conjunto de firmas = objeto
1. **Clase**: especificacion de atributos e interfaz para el objeto
1. **Instanciacion**: creacion de un objeto
1. **Herencia**: Transmicion y estencion de una clase padre a una clase hija donde casi todo se pasa excepto private o protected
1. **Abstracta (prototipo)**:interfaz comun para un sub lase que le da a una clase concreta
1. **Override**: Metodo heredado del padre y modificado en la hija
1. **Overload**:  Metodos con nombres iguales pero con parametros diferentes
1. **Polimorfismo**: es tratar objetos diferentes como iguales utilizando el override  con herencia
1. **Acoplamiento**: interaccion entre clases dentro de un modulo
1. **Cohesion**:  intreaccion entre modulos 

### UML

![uml logo](https://diagramasuml.com/wp-content/uploads/2018/12/umlogo-300x171.png)

* Unified Modeling languge
* **S**oftware **D**evelopment **L**ive **C**lycle
* Es la notacion formal para ingienieros en computacion
* Durante 1989 a 1994 existian 50 formas de modelado
* Los 3 mas sobre salientes : Rumbaugh, Jacobson y Booch
* 1996 uml v.1

#### Porque es necesario modelar
* Comunicar
* Visualar y Comparar
* Entender
* Manejar el riesgo

 #### Porque es necesario
Tecnica de ingenieria bein aceptado y es utilizado en otras disiplinas el modelado es una simplificacion.

#### 3  modelos
1. Funcional: _diagrama de casos de usos_
1. Objetos: _diagrma de clases, componentes y despliegue_
1. Dinamico: _diagrama de secuencia_

**Diagrama de casos de usos**

intercambio de mensajaes ente usuarios puede tener un include, un caso de uso que se activa otro caso de uso, extend podria activarse y tiene herencia.

**Diagrama de clases**

vista  estatica donde no presenta en el tiempo de ejecucion, captura la estructura de objetos e incluye todo con lo que se esta trabajando tiene * muchos 0..1

**Diagrama de componentes**

modulos que integra el sistema

**Diagrama de secuencia**

secuencia para satisfacer esa necesidad.

## Patrones de diseño

Regularidad discernible para resolver un problema, donde se considera una solucion general reutilizable para un problema comun en un contexto comun. todo los patrones  de dise;o tienen un costo a beneficio los primeros patrones oficiales 1994 por Gamma, Helm, Johnson, Vlissides

### contenido
* Nombre
* Solucion
* Problema que resuelve 
* Cuando aplica
* Consecuencia

### Clasificacion
* proposito: lo que hace (creacional, estructural, comportamiento)
* Alcance: para clases u objetos

### Patrones Creacionales 
* abstrae el proceso de instanciacion, encapsulandio el conocimeinto de como crea u oculta la instancia
* Ej: Builder

### Patrones Estructurales
* Composion entre objetos y clases
* Ej: Facade (interfaz para unir substitemas), Adapter


### Patrones comportamiento
* **Observer** este patron notifica cuando hay un cambio en el objeto que observa donde puede ocpar mas informacion acerca del objeto, ademas muchos depende de 1 , este como consecuencia deacopla el sujeto de observador tambiane es dificil para los observadores sobre el cambio. UN ejemplo para este parron es la comunicacion masiva.

* **Cadena de resposabilidad** encarga de responder un requerimiento del cliente a un grupo de especialistas. este  patron reduce el acoplamiento porque varios objetos úeden procesar la solicitud , es flexible porque asignar la responsabilidad, pero ouede existri la posibilidad que el paquete no sea entregado.

### Como seleccionarlo?
* Preguntarse ¿si el patron resuleve el porblema? y ¿ que tanto cambio resuleve?

## Calidad en software 

Se enfocará en la calidad en el proceso y en el producto

**QA** aseguramiento de calidad

 El desarrollo y mantenimiento al proceso que sea adecuado para alcanzar la meta ejemplo es la auditoría


**QC** control de calidad 

Evalúa el producto realiza pruebas en el sistema para encontrar fallas en el producto por ejemplo son las pruebas unitarias

**QA+QC= calidad del software**

**ISO**: grado en las compártelo el requerimiento

Existen dos tipos de requerimientos el funcional que es parte de las funciones del sistema y él no funcionan Qué son los atributos para la calidad

ISO/IEC9126-1
* Modelos de calidad
*  Métricas internas y externas 
* Calidad en el uso de métricas


_Métricas internas_
* Estructura del Software 
* Arquitectura código 
* Atributos estáticos

_Métricas externas_

Como es el tema de comportarse en ciertas circunstancias
* Funcionalidad 
* Confiabilidad 
* Usabilidad 
* Eficiencia 
* Mantenibilidad 
* Portabilidad

En un sistema nuevo este es fácil de controlar y mantener todo está limpio fácil de entender pero con el tiempo todo empieza ensuciarse de forma tal que ya cada vez cuesta más mantener este sistema. Es importante la mantenibilidad para que el sistema no se ensucie haciendo pruebas aunque cueste más tiempo para mantener saludable el sistema identificando errores y potenciales errores a futuro.
Un ejemplo es el test driven design donde esté primero se codifican las pruebas y estas pruebas son de dos tipos

**Pruebas de caja negra**

Al realizar las pruebas de forma general donde los casos de prueba es acorde a la especificación y se calculan todos los posibles input para encontrar la mayor cantidad de errores


**Pruebas caja blanca** 

Está revisa la estructura interna del programa prueba casi todo el código al menos una vez

Existen diferentes categorías de prueba

Unit testing tenemos el White box prueba de módulos código que revisa otras partes que funcionan
Un buen unit testing es automatizado irrepetible fácil de implementar y que puede usarse para el futuro y cualquiera puede utilizarlo

**Olores en el software**

* La rigidez en el software hace que sea difícil de cambiar partes
* La fragilidad hace que por un cambio aparezcan muchos errores
* La inmovilidad hace que cambiar los módulos o modificarlos sea difícil
* Viscosidad depende de los parches que se le pongan al sistema y no se arreglen bien
* Complejidad innecesaria
* Repetición innecesaria 
* Opacidad código difícil de leer

Cómo evitar que el código apeste Con principios y prácticas de la programación

## Técnica de diseño de algoritmos

El Diseño es un plano bosquejo para antes de construir algo:

Técnicas 
* Divide y vencerás
* Backtracking
* Programación dinámica
* Algoritmos voraces
* Algoritmos genéticos
* Algoritmos probabilísticos


### Algoritmos genéticos(50s y 60s)

![genticos](http://wordpress.danieltubau.com/wp-admin/images/2011/09/evolucion.jpg)

John Henry Holland
Inspirada la teoría de evolución de Charles Darwin

Algoritmo de búsqueda heurísticos mismos valores resultados diferentes

Una búsqueda Random inteligente

Utiliza la aleatoriedad y con un poco de el historial de individuos anteriores

Simula el proceso de selección natural utilizando las técnicas de herencia mutación selección recombinación genética cada individuo representa una posible solución Y a partir de las características del individuo Crea una función de fitness

Definiciones para Esta técnica

* Célula es del Stream de ADN conjunto de características
* Cromosoma set genetico
* Genotipo colección de genes
* Reproducción mezclar dos individuos
* Fitness pues qué tanto puede reproducirse antes de morir
* Sobrevivencia del más apto

_Cómo funciona_

Empieza con una población Random a esta población se le calcula el fitness los mejores son los que se reproducen los que tienen más bajos son descartados y los individuos del resultado de la reproducción son ingresados a la población para una nueva iteración

_Cómo termina_

Cuando llega un número máximo de generaciones
⁶No hay cambia la población
Hasta llegar hasta un cierto límite en las características del individuo

Existe la posibilidad de que no se encuentre la solución


* Individuo posible solución
* Población conjunto de individuos
* Espacio de búsqueda posibles soluciones
* Cromosoma huella del individuo
* Genoma colección de cromosomas
* Rasgo aspecto de un individuo

_Cómo se representa_

Para poder presentar un algoritmo genético Normalmente se utiliza un array de bits de tamaño fijo para maximizar alta compresión y encriptación

El fitness representa la calidad para una solución donde hay mayor fitness mayor probabilidad de sobrevivencia

![Untitled Diagram](https://user-images.githubusercontent.com/22160415/67980927-12065c00-fbe5-11e9-8133-4ae79b72bff6.png)


La reproducción tomar un par de individuos y cruza para tener uno o varios individuos nuevos la mutación es de probabilidad baja donde hay agregamos un bit nuevo en una posición aleatoria y descartamos el overflow y la inversión es mucho más bajo donde agarra una cadena y la vuelta su valor



### Divide y vencerás
Esta técnica a agarrar el problema y lo dio su problemas a partir de estos problemas los resuelve para combinar todas las soluciones y tener la solución general

El  subproblema debe ser lo suficientemente pequeño para resolverse de forma recursiva
Ser eficiente puede aplicarse un paralelo y los ejemplos son la búsqueda binaria y el merge sort


### Backtracking

El backtrack es una metodología donde prueban todas las posibles soluciones Y puede que encuentre todas las soluciones el recursivo y éste se representa como un árbol de Estados donde los nodos son la solución y si no la encuentras te devuelven anterior poner los ejemplos son como resolver el problema de las 8 reinas y el lenguaje de programacion prolog

### Programación dinámica


Establecido por **Richard E Bellman**
Esta técnica descompone el problema en su problemas casi igual a divide vencerás tiene una subestructura óptima y la diferencia entre Esta técnica es que los existe una memoria la cual puede traslapar los problemas que se repitan mi ejemplo es fibonacci y memorización de resultados

### Algoritmos voraces

Toma la mejor decisión sobre la marcha las elecciones locales podrían encontrar la solución óptima gasta precisión por rendimiento encuentra una respuesta muy cercana a la óptima un ejemplo es el problema del cajero y el algoritmo de dijkstra

Partes del algoritmos voraces
* Conjunto camdidato
* Función seleccion
* Evaluación de los candidatos son parte de la solucion
* Función global
* Función optima

### Probabilisticos

Estos algoritmos toma la decisión con un factor de aleatoriedad para encontrar la óptima solución cuesta mucho con un mismo input tiene resultado diferente, estos pueden fallar o nunca terminar de ejecutarse, podemos obtener posibles diferentes soluciones. Un fallo de Hardware hace que la solución no sea la correcta.

_Tipos_
* Las Vegas si hay solución avisa que encontró una
* Montecarlo entre mayor tiempo mayor en mayor posibilidad encuentra la respuesta
* Numéricos 90% de precisión mayor tiempo mejores mejor solución


## Web tecnologies

Web page una página web puede ser estática o dinámica

Web application Software que se corre en el browser

Capas

* Gui
* Negocios
* Información

Para correr una aplicación web se necesita el browser una un Server de base de datos y un server en aplicación

AJAX asynchronuos javascript and XML

Angular  JS cliente
Node  JS Server

## Almacenamiento

![alamcenamiento](https://www.administracionderedes.com/wp-content/uploads/2017/12/dispositivos-de-almacenamiento-de-datos-725.jpg)

El almacenamiento es volátil y el secundario es persistente

Hdd a ssd

Es no volátil tiene platos rígidos con superficies magnéticas estos platos están Unidos sin pila y tienen por ambas caras una cabeza de lectoescritura electromagnética estos discos tienen acceso directo al mismo tiempo para cruzar información y cualquier parte del disco

Además estos discos están hechos de aluminio y vidrio recubiertos con un óxido férrico o cobalto

Pistas
Se definen Cómo anillos concéntricos que almacenan los bytes la pista cero es la pista más exterior al círculo cada disco por cada cara tienen la pista cero

_Sectores_
* Es la unidad básica del plato son 512 bits de almacenamiento
* Disco>platos>pistas>sectores>cluster
* Sector Gap sector  gap
* Sirve para la detección de errores y corregirlos
* También ayudan para saber donde comienzan los sectores

_Cabezas de lectura y escritura_
* Es una interfaz entre los pulsos electromagnéticos y las superficies del disco

* Los cilindros son todas las pistas x de un disco donde x es cualquier número


_IDE_ ** Integrated Drive Electronics**
ATA después parallel ATA

Actualmente se usa Serial ATA

_SCSI_ **Small Computer System Interface**
Estandar para conectarse a un dispositivo


## Arreglo de discos

**Data Striping**

División lógica de los bloques de un archivo

**Mirroring**

Réplica de discos en espacios diferentes

**Bit de paridad**

Un bit en que se agrega al final para chequeo de errores ver si es par o impar

**paridad par**, se cuentan **el número de unos. Si el total es impar**, el bit de paridad se _establece en uno__ y por tanto la suma del total anterior con este bit de paridad, daría par. Si el conteo de bits uno es par, entonces el bit de paridad(par) se deja en 0, pues ya es par. 

**paridad impar**, la situación es la contraria. Se suman los bits cuyo valor es uno, si da un número impar de bits, entonces el bit de paridad(impar) es cero. Y si la suma de los bits cuyo valor es uno es par, entonces el bit de paridad(impar) se establece en uno, haciendo impar la cuenta total de bits uno. 

## RAID **redundant array of independent disks**

0

![raid 0](https://www.profesionalreview.com/wp-content/uploads/2019/01/RAID-0-300x243.png)

* Stripping de bloques 
* No tiene paridad
* No tiene Mirroring 
* No tiene redundancia 
* Mejorar rendimiento 
* Tiene espacio extra a un mínimo de 2 discos

1

![raid 1](https://www.profesionalreview.com/wp-content/uploads/2019/01/RAID-1-300x260.png)

* Mirroring
* Es que la grabación de datos es más lenta
* Muy común del RAID 1 es su uso en servidores de archivos.


2
![raid 2](https://www.profesionalreview.com/wp-content/uploads/2019/01/RAID-2-300x163.png)
* Striping en bits 
* Rotación sincrónica
* Disco de paridad para cada disco

3
![raid 3](https://www.profesionalreview.com/wp-content/uploads/2019/01/RAID-3-300x162.png)
* Striping en bytes
* Bit de paridad 
* Transferencia de datos video imágenes

4
![raid 4](https://www.profesionalreview.com/wp-content/uploads/2019/01/RAID-4-300x167.png)

* Striping en bloque
* Disco esclusiva paridad 
* Control errores
* Acceso independiente 
* Mínimo de 3 discos 
* Volumen Dinámico 
* Cuello de botella 
* Operan de forma independiente 
* Tienen una entrada y salida paralela


5 
![raid 5](https://www.profesionalreview.com/wp-content/uploads/2019/01/RAID-5-300x165.png)
* Paridad repartido entre los discos
* Técnica de recuperación de información mediante del XOR
* Striping en bloque
* Tolerancia a fallos 
* Buen rendimiento 
* Buena redundancia 
* Lectura rápida escritura lenta 
* Espacio disponible = ((discos-1)*tamaño del disco mas pequeño)
* XOR se aplica en los stripes

6 
![raid 6](https://www.profesionalreview.com/wp-content/uploads/2019/01/RAID-6-300x131.png)
* Striping en bloque 
* Doble distribucion paridad
* Tolerancia 

1-0
![raid 1-0](https://www.profesionalreview.com/wp-content/uploads/2019/01/RAID-01.png)
* Mirroring y stripping
* Mínimo de 4 discos 
* Excelente en redundancia y rendimiento 
* Tiene un costo sociado pero bueno para aplicaciones críticas


### File System

![file system](https://cdn3.iconfinder.com/data/icons/miscellaneous-1-black/64/reopen_folder_file_open_operating_system-512.png)


El filesystem se encarga de saber dónde están los espacios disponibles para poder almacenar la información.

Los archivos son una abstracción de la información. También son una unidad lógica información creada por un proceso son independientes uno de otro. Tambien la persistencia en un archivo significa que dicho archivo no puede ser modificado por otro proceso

_Ej_
1. FAT32
1. ExFAT
1. NTFS
1. Ext2
1. Ext3
1. CDFS


Los programadores usan un API para interactuar con el filesystem

Características
* Persistencia
* Velocidad 
* Capacidad macenamiento 
* Sharing
* Protection fácil de usar 
* Acceso aleatorio

_Glosario_

* **Disco** almacenamiento permanente
* **Bloques** sector la unidad más pequeña del disco o del file System
* **Partición** un subconjunto de bloques
* **Volumen** colección de bloques
* **Superbloque** lugar donde el filesystem guarda información crítica

_Archivos_
Abstracción para guardar la información en el disco ocultando los detalles de la implementación

Forma de estructurar un archivo
* Byte de secuencia
* Récord de tamaño fijo 
* Árbol de récords

Byte de secuencia

* El sistema operativo no le importa lo que hay
* Sólo de bytes 
* Antiguamente utilizado en unix y Windows 
* Flexible pero el sistema operativo no ayuda

Récord de tamaño fijo
* La estructura son bloques utilizados normalmente m y tiene un tamaño fijo

Árbol de secuencia
* Normalmente se usan arboles b
* Los récords tienen diferente tamaño
* Cada récord tiene tamaño en específico 
* Usan todas las llaves

Tipos de archivo

* Regulares todos los archivos doc pdef exetera
* Directorios zona sistema de archivo donde mantienen la estructura
* Caracteres especiales para entrada y salida de impresoras terminales en redes
* Archivos binarios son los ejecutables

_Formas para acceder los archivos_

**Secuencial** en los primeros sistemas operativos va en orden y un ejemplo son las cintas magnéticas

**Acceso aleatorio** Busca en cualquier parte de los discos se utiliza actualmente

_La metadata es la información de la información_

Ejemplo
* Protección
* Creador
* Dueño
* Que sea sólo para lectura
* Si está oculto

Directorio son los archivos que estructuran de forma más fácil la estructura jerárquica

En el layout sector cero es el master Boot récord que después viene la tabla de particiones
![disk layout](http://www.pixelbeat.org/docs/disk/grub.png)

_Como se guada la informacion_

**Alocación continua** está todo pegado

Problema de la alocación continua de la fragmentación del disco

**Lista enlazada de alocación**
 
Ordena los archivos en una lista enlazada en el disco El problema es que no hay acceso aleatorio

**Inodos**

Son los nodos indexados enlista los atributos y direcciones del archivo y ocupa memoria cuando están abiertos

### Algoritmos de compresión

![compresion](https://www.incubaweb.com/wp-content/uploads/2016/09/compresion-zip-de-archivos.jpg)

**Deficion básica** Codificar con menos bits que el original

Dos tipos

**Sin perdida** reduce los restantes pero tiene toda la información

**Con pérdida** reduce los redundante pero es una aproximación al original

**_Porque es bueno comprimir reduce el espacio_**

**Con perdida**

El archivo comprimido tiene pérdida las aproximaciones no son exactas del archivo original **más utilizado multimedia y en streaming **

**Sin perdida**

El archivo comprimido puede ser reconstruido al original

Ejemplos

**Huffman**

_Creado por David Huffman en 1950 en el MIT_

Asigna códigos binarios a los caracteres a su debida frecuencia

El conteo de caracteres se enlista de forma de nada y los dos más bajos Crean un árbol con la suma de los dos caracteres hasta completar toda la árbol y tener un árbol binario
Donde la 0 va a la izquierda y 1 va a la derecha

**LZ77**
 
_Abraham Lemper  y Jacob Ziv_

El algoritmo de compresión LZ77, también conocido como LZ1, es un algoritmo sin pérdida, el cual se utiliza cuando la información a comprimir es crítica y no se puede perder información, por ejemplo en los archivos ejecutables o tablas de bases de datos. Actualmente, se sigue utilizando como base de los nuevos algoritmos.

Es fácil de usar y muy eficiente.

LZ77 es conocido como la “columna vertebral” de algoritmos de compresión modernos tales como:

DEFLATE: Usado por formatos PNG, ZIP Y GZIP.

LZMA: Usado por 7zip y xz.

LZSS: Usado por WinRAR con el algoritmo de Huffman.

_¿como funciona?_


Compuesta por dos partes para comprimir :
* Buffer de anticipación
* Buffer de búsqueda

Resultado es un diccionario de caracteres
[offset, longitud, carácter siguiente]



**LZ78**

Similar a lz77
Diccionario = {indice,caracter}

**LZW**
 lz78 mejorado

Diccionario ={indice,caracter}

gif

al comprimir se  se tiene tres espacio pasado presente futuro

futuro = pasado + presente

## SQL
![sql logo](http://blog.desafiolatam.com/wp-content/uploads/2018/05/sql-logo.png)

SQL es un lenguaje de computación que se asemeja al inglés, pero que comprenden los programas de base de datos. Todas las consultas que ejecuta usan SQL en segundo plano.

* INSERT: ​  añadir nuevos datos.
* UPDATE:  actualizar o cambiar datos existentes.
* DELETE: ​  eliminar datos existentes.
* SELECT: ​  leer datos. 


para crear una tabla

```
CREATE TABLE Nota(

    idCurso varchar(50) NOT NULL,

    carnet varchar(10) NOT NULL,

    nota int NOT NULL,

    FOREIGN KEY (idCurso) REFERENCES Curso(idCurso),

    FOREIGN KEY (carnet) REFERENCES Estudiante(carnet)

    );
```
Insertar en una tabla
```
INSERT INTO //nombre de la tabla
(campo 1, campo2, campo 3,...)
VALUES
(valor1,valor2,valor3,...);
```

Eliminar valor en tabla
```
DELETE FROM //nombre de la tabla
WHERE //nombre de la columna = //valor de la columna;

```

Actualizar valores en tabla
```
UPDATE  //nombre de la tabla
SET //nombre de la columna = //valor de la columna
WHERE //nombre de la columna a cambiar = //valor de la columna  a cambiar;

```

Seleccionar los valores en la tabla
```
SELECT //valor a traer 
FROM //nombre de la tabla 
WHERE //nombre de la columna = //valor de la columna;

```


Seleccionar los valores en la tabla con alias
```
SELECT* (todo en la tabla)
FROM Estudiante E (alias a la tabla) 
WHERE E.carrera = ‘ce’;

```


Seleccionar los valores en la tabla con alias , valores intermedios
```
SELECT* (todo en la tabla)
FROM Estudiante E (alias a la tabla) 
WHERE E.edad = BETWEEN 18 AND 22;
```

Seleccionar los valores en la tabla con alias , valores que contanga los valores en posiciones diferentes
```
SELECT* (todo en la tabla)
FROM Estudiante E (alias a la tabla) 
WHERE E.nombre LIKE ‘%A%’ (que contenga el valor ); ‘A%’ (que inicie el valor ), ‘%A’ (que termine el valor )

```

Seleccionar los valores en tablas con alias , y se unen con un valor específico
```
SELECT* (todo en la tabla)
FROM Estudiante E  INNER JOIN Nota N(alias  las tablas) 
ON E.carnet=N.carnet (donde el valor de tabla 1 = tabla 2)
WHERE E.carnet =(‘201465’,’201503’);

```


Seleccionar los valores específico en tablas con alias , y se unen con un valor específico
```
SELECT E.carnet, N.idcurso, N.nota (valores específicos de las tablas)
FROM Estudiante E  INNER JOIN Nota N(alias  las tablas) 
ON E.carnet = N.carnet (donde el valor de tabla 1 = tabla 2)
WHERE E.carnet =(‘201465’,’201503’);

```
