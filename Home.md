# CE vs Estudiantes

## Objetivo General

➔ Diseñar e implementar un juego de estilo “Plants vs Zombies” en que se apliquen algoritmos
genéticos, pathfinding y backtracking.

## Objetivos Específicos

➔ Implementar algoritmos genéticos, pathfinding y backtracking en el lenguaje de programación
C++.

➔ Diseñar la solución de un problema mediante OOP aplicada a C++.

➔ Implementar un diseño OOP en el lenguaje de programación C++.

➔ Implementar patrones de diseño en el lenguaje de programación C++.


## Descripción del Problema

En términos generales, el proyecto consiste en implementar una aplicación desktop que corresponde un
juego estilo “Plants vs Zombies” ambientado en la aventura universitaria de los estudiantes de la carrera
Ingeniería en Computadores. El juego genera oleadas de zombies, que representan estudiantes de
distintas clases y categorías. El jugador se encarga de colocar cursos en lugares predeterminados de la
zona de validación, para que los estudiantes enfrenten estos cursos y atravesar la zona de validación para
poder llegar a la zona de aprobación. Después de cada oleada, los estudiantes evolucionan haciendo que
estos tengan mejores condiciones para enfrentar los cursos.

## Zona de Validación

La Zona de Validación es una cuadrícula de tamaño 10 x 10. El jugador puede colocar cursos en cualquiera
de los cuadros de la zona de intimidación, asegurando que no bloqueen todos los posibles caminos hacia
la zona de aprobación. Las oleadas de estudiantes ingresan por la parte de abajo de la Zona de Validación.
La zona de aprobación corresponde a la parte alta de la cuadrícula.

## Los Cursos

Todos los cursos tienen 3 upgrades. Cada upgrade aumenta el nivel del curso. Cada curso somete a los
estudiantes a un nivel de exigencia diferente. Los upgrades tienen un costo en criterios y cada upgrade es
más caro que el anterior.

## Cada curso tiene los siguientes atributos:
cantidad de créditos, cantidad de horas reales que el estudiante debe dedicar al curso, nivel de exigencia, velocidad de la evaluación, alcance de la evaluación, tiempo de regeneración de la evaluación especial, tiempo de recarga de la evaluación. 

Cada upgrade modifica los atributos en un valor definido por cada pareja de trabajo del proyecto. Estos  criterios vienen a representan los argumentos que podrían utilizar el jugador para ajustar la zona de validación para formar mejores estudiantes.

Los cursos evalúan a los estudiantes cuando estos se encuentran a su alcance. Cada vez que un curso
reprueba a un estudiante, se considera la categoría y el tipo del curso para devolver cierta cantidad de
criterios al jugador. La cantidad de créditos retornado debe ser calculado de forma justa y consistente.
Cada pareja de estudiantes debe definir lo anterior.

Cada evaluación que realizan los cursos debe representarse mediante signos de pregunta que van desde
el curso hacia la posición donde se encuentran los estudiantes.


Los cursos deben ser representados, visualmente, mediante torres. Hay 3 tipos de torres:

➔ Arqueros: baja cantidad de créditos, baja cantidad de horas reales que debe dedicar el estudiante,
bajo nivel de exigencia, evaluaciones sencillas, tiempo de recarga de evaluación bajo. Evalúa a una
celda de distancia.

➔ Magos: baja cantidad de créditos, alta cantidad de horas reales que debe dedicar el estudiante,
nivel de exigencia intermedio, evaluaciones de nivel intermedio, tiempo de recarga de evaluación
bajo. Evalúa a dos celdas de distancia.

➔ Artilleros: alta cantidad de créditos, alta cantidad de horas reales que debe dedicar el estudiante,
alto nivel de exigencia, evaluaciones de nivel intermedio, tiempo de recarga de evaluación
intermedio. Evalúa a dos celdas de distancia.

➔ Lanza fuego: alta cantidad de créditos, alta cantidad de horas reales que debe dedicar el
estudiante, alto nivel de exigencia, evaluaciones de nivel alto, tiempo de recarga de evaluación
alto. Evalúa a tres celdas de distancia.

El jugador puede ir colocando los cursos en cada lugar disponible. Al seleccionar un lugar disponible,
puede escoger el tipo de curso que desea crear. Cada curso tiene un costo en criterios. De igual forma
puede destruir cursos (recuperando el 50% de su valor) dejando el lugar disponible para un nuevo curso. 


## Los Zombies Estudiantes

Los estudiantes aparecen por oleadas. Cada oleada es una generación que evoluciona. Los diferentes tipos
de estudiantes se representan, visualmente, como:

➔ Ogros: son los estudiantes más comunes. Son resistentes a los arqueros y débiles contra los
magos, artilleros y lanza fuego. Son lentos.

➔ Elfos Oscuros: son resistentes a los arqueros y magos pero débiles a los artilleros y lanza fuego.
Tienen una velocidad intermedia.

➔ Harpías: solo pueden ser atacados por artilleros y lanza fuego. Tienen una velocidad intermedia

➔ Mercenarios: Son resistentes a los arqueros, magos y artilleros pero débiles a los lanza fuego. Son
muy rápidos.

Cada estudiante tiene atributos como:

➔ Vida

➔ Velocidad

➔ Resistencia a los arqueros

➔ Resistencia a los magos

➔ Resistencia a los artilleros

➔ Resistencia a los lanza fuego


Cada generación selecciona los estudiantes con mejores condiciones y los hace atravesar la zona de
validación. Se debe utilizar un algoritmo genético con el objetivo que cada generación brinde estudiantes
con mejores condiciones para recorrer la zona de validación. Este algoritmo genético debe incorporar las
técnicas de reproducción: cruce, mutación e inversión. Las parejas del proyecto deben definir cada
elemento del algoritmo genético y explicarlo adecuadamente en la documentación.

## Modo de juego
En cada oleada (generación), los estudiantes seleccionados para atravesar la zona de validación deben
utilizar Backtracking para encontrar la ruta más corta hacia la zona de aprobación. En cada oleada se debe
escoger el 10% de los estudiantes escogidos y estos deben utilizar Pathfinding A* para encontrar la ruta
más corta a la zona de aprobación.

## Existen dos maneras de jugar:

● Aprobación individual: El juego se termina cuando el primer estudiante logra llegar a la zona de
aprobación.

● Aprobación colectiva:
 El juego se ejecuta por n oleadas definidas por el jugador y al final se
muestra la cantidad de estudiantes que lograron llegar a la zona de aprobación.
Para que un estudiante pueda ser catalogado que llegó a la zona de intimidación debe haber sido evaluado
por lo menos por un porcentaje de los cursos que hayan en la zona de validación. Este porcentaje debe
ser establecido por el jugador antes de iniciar el juego.

Visualizador de estadísticas

El juego muestra un panel con estadísticas como:

➔ Generaciones transcurridas

➔ Estudiantes reprobados en cada oleada

➔ Fitness de cada estudiante de la oleada

➔ Nivel de cada curso

➔ Probabilidad de mutaciones y cantidad de mutaciones ocurridas

➔ Probabilidad de inversiones y cantidad de inversiones ocurridas

## El evolucionador universal (20pts extra)

El evolucionar es un servidor que está escrito en Java y es un RESTful API que lo único que controla es el
algoritmo genético. Genera la población inicial, calcula fitness, realiza los cruces y las mutaciones. Guarda
la información de la población en un archivo XML. Para implementar el evolucionador, se debe utilizar
Websphere Application Server Liberty o Glassfish utilizando el framework Jersey RS.