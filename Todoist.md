# Estrategia de pruebas
## Sobre la AUT
### Descripción
Todoist es uno de los task managers más populares del mundo. Actualmente, como lo indican en su página principal, tienen 25 Millones de usuarios que en general han creado más de Mil Millones de Tasks. Esta es una app que se enfoca mucho en la facilidad de uso pero al mismo tiempo permite que en el caso que los usuarios lo necesiten se pueda volver mucho más compleja. 

A pesar de que esta es una app que está disponible en más de 7 plataformas diferentes, entre las cuales están los wearables (relojes), para este parcial solo se le realizarán pruebas en su versión web. 
### Features
Como muchos de los task managers en el mercado los principales features de Todoist son crear proyectos y manipular tareas. Dicho esto, y teniendo en cuenta el bajo presupuesto de horas que se tienen para probar esta app se seleccionaron los siguientes features como principales. 
* Hacer Login
* Crear un Proyecto
* Crear un Task
* Borrar un Task
* Borrar un Proyecto
* Ver mi inbox 
* Ver mis proximos tasks

## Contexto de ejecución
### Presupuesto
Dado que en el enunciado del parcial se indica que el tiempo estimado es de 8 horas y teniendo en cuenta que se está realizado en parejas, se presupuestaron 6 para la realización de todas las pruebas de esta AUT. Entre estas es necesario contemplar el tiempo que toma la documentación y el análisis de los resultados 
### Infraestructura 
Procesador: Intel Core i5, Memoria: 12GB RAM, Disco Duro: 1.00 TB SSD  
### Frameworks
Dado el presupuesto se decidió utilizar la menor cantidad de frameworks posibles, por lo que se seleccionó cypress para poder realizar las pruebas solicitadas.

## Objetivos
Dado el alcance de este parcial el objetivo principal de esta estrategia de pruebas es realizar una suite de pruebas que nos permita crear un proceso de regresión. Por esto se decidió:
* Realizar primero una fase exploratoria del estado actual de la AUT y entender bien las funcionalidades de los features seleccionados
* Realizar pruebas E2E de estos features que luego se puedan adaptar fácilmente a un proceso de regresión visual. 

# Suite de pruebas construida

La suite de pruebas construida nos permite validar el correcto funcionamiento de los features seleccionados como principales. Esta empieza identificando la app utilizando las pruebas exploratorias y luego valida el correcto funcionamiento de esto utilizando pruebas e2e. Finalmente, se sugiere la modificación de estas pruebas para poder hacer uso de alguna herramienta como Ressemble JS para hacer VRT y evaluar los cambios que a simple vista no se ven. 

### Requisitos para la ejecución

1) Instalar Node JS https://nodejs.org/es/
2) Instalar los paquetes necesarios bajo cada carpeta utilizando el comando _npm install_
3) Ejecutar Cypress utilizando _cypress open_ o _cypres run ._
# Exploración 
Dado que al iniciar este parcial no conocíamos nada sobre la APP se realizó una exploración manual. En esta se realizaron los pasos necesarios para probar correctamente los features seleccionados.

### Inicio
![Home](https://raw.githubusercontent.com/gabrielpintop/automated-tests/main/web/Exploracion/home.png)

### Login
![Home](https://raw.githubusercontent.com/gabrielpintop/automated-tests/main/web/Exploracion/login.png)

### Logged In
![Home](https://raw.githubusercontent.com/gabrielpintop/automated-tests/main/web/Exploracion/loggedin.png)

### Crear Task
![Home](https://raw.githubusercontent.com/gabrielpintop/automated-tests/main/web/Exploracion/creartask.png)

### Borrar Task
![Home](https://raw.githubusercontent.com/gabrielpintop/automated-tests/main/web/Exploracion/borrartask.png)

### Crear Proyecto
![Home](https://raw.githubusercontent.com/gabrielpintop/automated-tests/main/web/Exploracion/crearproyecto.png)

### Borrar Proyecto
![Home](https://raw.githubusercontent.com/gabrielpintop/automated-tests/main/web/Exploracion/borrarproyecto.png)

### Ver Upcoming Tasks
![Home](https://raw.githubusercontent.com/gabrielpintop/automated-tests/main/web/Exploracion/verupcoming.png)

### Ver mi Inbox
![Home](https://raw.githubusercontent.com/gabrielpintop/automated-tests/main/web/Exploracion/verinbox.png)

# E2E
Con los features seleccionados en mente, se realizaron las siguientes pruebas E2E:

* Hacer Login
* Crear un Proyecto
* Crear un Task
* Borrar un Task
* Borrar un Proyecto
* Ver mi inbox 
* Ver mis proximos tasks

Cabe resaltar que dado que el objetivo es realizar estas pruebas para utilizarlas en una suite de pruebas para realizar una regresión visual los oráculos establecidos fueron simplesmente para el correcto funcionamiento de las cosas en los casos ideales ya que dado el presupuesto de tiempo que tenemos es más importante realizarle la regresión a la estructura general de cada feature y no a todos sus mensajes de posibles errores. 

El archivo de pruebas generado se encuentra en la carpeta integracion de E2E o se puede observar [aqui](https://github.com/gabrielpintop/automated-tests/blob/main/web/E2E/cypress/integration/e2e.spec.js).

# VRT 
Finalmente, teniendo las pruebas E2E establecidas se seleccionaron una o varios lugares en estas pruebas para la toma de pantallazos con el objetivo de poder utilizar estas en un VRT. Con esto, ya sería posible realizar VRT con resemble.js cuando la AUT cambie de versión. El archivo modificado se puede encontrar bajo la carpeta VRT o [aqui](https://github.com/gabrielpintop/automated-tests/blob/main/web/VRT/vrt.spec.js). Y los pantallazos tomados por esta se encuentran en [esta](https://github.com/gabrielpintop/automated-tests/tree/main/web/VRT/pantallazos) carpeta.


