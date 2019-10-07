***
# Breve descripción del problema
***
EL objetivo del proyecto es realizar un juego del tipo _tower defense_  donde el jugador coloca torres en lugares disponibles, el objetivo es defender los territorios o las posesiones de un jugador mediante la obstrucción de los atacantes enemigos. Las torres son las representaciones de los cursos y hay cuatro tipo de torres. Los estudiantes son representados por ogros, elfos oscuros, harpías, mercenarios. Cada estudiante tiene distintas características y aparecen por oleadas cada oleada evoluciona.  


***
# Planificación y administración del proyecto
***

## Lista de features e historias de usuario identificados de la especificación

* Como jugador quiero tener una aplicación desktop para pode utilizar el juego.
* Como jugador quiero poder colocar defensas en la matriz. 
* Como jugador quiero colocar las distintas defensas seleccionadas en la matriz. 
* Como jugador quiero que al llegar un estudiante a la zona de aprobación gane el que lleve un 30% de los golpes.
* Como jugador quiero que se generen oleadas de estudiantes para que así se pueda tener enemigo-defensa.
* Como jugador quiero que haya evolución de estudiantes,para enfrentar mejor a las torres. 
* Como jugador quiero que aumente el nivel del juego para que se vuelva más interesante.
* Como jugador quiero que al curso evaluar a los estudiantes me de créditos (soles)
* Como jugador quiero ver los ataques por medio de signos de preguntas. 
* Como jugador quiero que los estudiantes lleguen a la zona de aprobación por la ruta más corta 
* Como jugador quiero elegir entre las dos maneras de jugar. 
* Como jugador quiero ver las estadísticas para estar informado del avance del juego. 
* Como usuario quiero dale clic al botón juego colectivo y que abra el modo de aprobación colectiva. 
* Como usuario quiero dale clic al botón juego individual y que abra el modo de aprobación individual. 
* Como usuario quiero arrastrar y colocar las torres
* Como usuario quiero ver las caracteríticas de los perosnajes
* Como usuario quiero 


## Distribución de historias de usuario por criticalidad.
***


## **Abigail**
### Criticalidad alta
***

*Ruta mas corta : Como jugador quiero que los estudiantes lleguen a la zona de aprobación por la ruta más corta.  
  
*Evolucion : Como jugador quiero que haya evolución de estudiantes,para enfrentar mejor a las torres.    

*30% Ataques: Como jugador quiero que al llegar un estudiante a la zona de aprobación gane el que lleve un 30% de los golpes.    
 
### Criticalidad media
***
*Como jugador quiero que se generen oleadas de estudiantes para que así se pueda tener enemigo-defensa.   

*Estadísticas : Como jugador quiero ver las estadísticas para estar informado del avance del juego.   


### Criticalidad baja
***
*Como jugador quiero elegir entre las dos maneras de jugar.    
*Juego individual: Como usuario quiero dale clic al botón juego individual y que abra el modo de aprobación individual.    
*Juego colectivo: Como usuario quiero dale clic al botón juego colectivo y que abra el modo de aprobación colectiva.    

## **Hazel**
### Criticalidad alta
***
*Lista de Lista (matriz).
  
*Como jugador quiero colocar las distintas defensas seleccionadas en la matriz.
 
*Como jugador quiero poder colocar defensas en la matriz

*Colocar defensas : Como usuario quiero arrastrar y colocar las torres

*Como jugador quiero ver los ataques por medio de signos de preguntas.
 
*Recoger soles: Como usuario quiero poder recoger los soles para poder realizar mejoras.

### Criticalidad media
***
*Upgrades: Como usuario quiero poder dar clic a las torres para realizar el upgrade.
  
*Extraer torres: Como usuario quiero extraer las torres colocadas y que se me devuelvan un 50% de su valor

*Como jugador quiero que al curso evaluar a los estudiantes me de créditos (soles)

*Como jugador quiero que aumente el nivel del juego para que se vuelva más interesante.

### Criticalidad baja
***
*Ver características de los personajes: Como usuario quiero ver las características de los personajes 

*Ver soles: Como usuario quiero poder ver cuantos soles tengo disponibles para mantenerme informado.

## Plan de iteraciones que agrupen cada bloque de historias de usuario de forma que se vea un desarrollo incremental
### Iteracion 1

Matriz.

Realizacion de la ruta más corta.

Colocar defensas.

Realizacion de ataques.

Recoger soles.

Evolucion.

30% Ataques.


### Iteracion 2
Generación de oleadas.

Estadísticas.

Upgrades.

Extraer torres.

evaluar a los estudiantes(soles).

Aumente el nivel del juego.



### Iteracion 3
Elegir entre las dos maneras de jugar.    

Juego individual. 

Juego colectivo.    

Características de los personajes.

Ver soles.

## Minimal system span


## Descomposición de cada user story en tareas.

* Realizar la aplicación desktop.
* Realizar una matriz que permita colocar defensas.
* Verificar que el estudiante llegue a la zona de aprobación con el porcentaje aprobado.
* Oleadas de estudiantes
* Evolución de los estudiantes.
* Aumento de nivel.
* Validar que no se bloqueen todos los posibles caminos. 
* Recibir créditos 
* Realizar el algoritmo genético
* Los estudiantes calculen con Pathfinding la ruta más corta. 
* Elegir entre las dos formas de jugar
* Visualización de estadisticas. 
* Evolucionador universal. 
* Realización del GUI

## Asignación de tareas a cada miembro del equipo

### Abigail

*Juego individual: Como usuario quiero dale clic al botón juego individual y que abra el modo de aprobación individual.    
*Juego colectivo: Como usuario quiero dale clic al botón juego colectivo y que abra el modo de aprobación colectiva.    
*Estadísticas : Como jugador quiero ver las estadísticas para estar informado del avance del juego.   
*Como jugador quiero elegir entre las dos maneras de jugar.   
*Ruta mas corta : Como jugador quiero que los estudiantes lleguen a la zona de aprobación por la ruta más corta.   
*Evolucion : Como jugador quiero que haya evolución de estudiantes,para enfrentar mejor a las torres.    
*Como jugador quiero que se generen oleadas de estudiantes para que así se pueda tener enemigo-defensa.   
*30% Ataques: Como jugador quiero que al llegar un estudiante a la zona de aprobación gane el que lleve un 30% de los golpes.    

### Hazel

*Lista de Lista (matriz).   
*Upgrades: Como usuario quiero poder dar clic a las torres para realizar el upgrade.   
*Ver soles: Como usuario quiero poder ver cuantos soles tengo disponibles para mantenerme informado.    
*Recoger soles: Como usuario quiero poder recoger los soles para poder realizar mejoras.   
*Extraer torres: Como usuario quiero extraer las torres colocadas y que se me devuelvan un 50% de su valor.   
*Ver características de los personajes: Como usuario quiero ver las características de los personajes.   
*Colocar defensas : Como usuario quiero arrastrar y colocar las torre.   
*Como jugador quiero ver los ataques por medio de signos de preguntas.    
*Como jugador quiero que al curso evaluar a los estudiantes me de créditos (soles).   
*Como jugador quiero que aumente el nivel del juego para que se vuelva más interesante.   
*Como jugador quiero colocar las distintas defensas seleccionadas en la matriz.    
*Como jugador quiero poder colocar defensas en la matriz.    


***
# Diseño
***

## Modelo de dominio
![Modelo de dominio](https://github.com/HazelMartinez/CE-vs-Estudiantes/blob/master/ModeloDeDominio.png)

## Diagrama de clases

![Diagrama de clases](https://github.com/HazelMartinez/CE-vs-Estudiantes/blob/master/DiagramaClases.png)

***
# Implementación
***

## Descripción de las estructuras datos desarrolladas. 


## Descripción detallada de los algoritmos desarrollados. 

## Problemas encontrados en forma de bugs de GitHub. 


## Lecciones aprendidas
 

