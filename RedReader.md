# Contenido
- [Estrategia de pruebas](https://github.com/gabrielpintop/automated-tests/wiki/RedReader/#estrategia-de-pruebas)
- [Suite de pruebas](https://github.com/gabrielpintop/automated-tests/wiki/RedReader/#suite-de-pruebas-construida)
- [Resultados de pruebas](https://github.com/gabrielpintop/automated-tests/wiki/RedReader/#resultados-de-pruebas)

# Estrategia de pruebas
## Sobre la aplicación

Cliente de código abierto de Reddit desarrollado en Java para dispositivos Android

### Funcionalidades core

- Configurar diferentes aspectos de la aplicación
- Iniciar sesión o entrar de forma anónima
- Añadir cuenta
- Seleccionar tema
- Consultar subreddits
- Consultar los posts de un subreddit
- Crear post en un subreddit
- Buscar posts
- Responder dentro de un post

## Estrategia

### Objetivos

* Identificar los bugs existentes en una versión modificada de la aplicación
* Implementar una suite de pruebas capaz de detectar los bugs a partir de una versión funcional existente
* Implementar una suite de pruebas que cuente con pruebas automatizadas

### Recursos

- Se cuenta con 8 horas de mano de obra de un ingeniero que estará enfocado en la definición de la estrategia de pruebas y la implementación de las mismas
- Para el desarrollo de las pruebas se tienen el siguiente computador:

| Marca  | Modelo  | Procesador  | CPU  | Memoria | Sistema operativo |
|---|---|---|---|---|---|
|Apple|MacBook Pro 2019|Intel Core i5   |1.4GHz   |8 GB   |10.15.6   |


- Se tiene el siguiente emulador de Android:

| Modelo  | Sistema operativo  |
|---|---|
|Pixel 2|Android 9.0|

### Funcionalidades a probar

Inicialmente se empezarán probando las funcionalidades Core planteadas en este documento con el fin de evaluar el desempeño de las mismas en ambas versiones de la aplicación. Y en caso de encontrar problemas o comportamientos diferentes, se procederá a automatizar las pruebas de dichas funcionalidades que se encuentren y sean diferentes

### Distribución presupuesto y objetivos

Se busca que el computador sea utilizado durante todo el proceso de pruebas y se busca distribuir las 8 horas de desarrollo siendo 1 hora para la definición de la estrategia de pruebas, 5 horas para la implementación de las pruebas y obtención de resultados y 2 horas para la creación del reporte y análisis de lo encontrado

### Nivel de pruebas

Se realizan pruebas a nivel de Sistema puesto que se probará el todo de la aplicación pero revisando funcionalidades en específico al igual que flujos con los apks entregados.

### Tipos de pruebas

- Pruebas exploratorias con el fin de encontrar si en principio es posible identificar anomalías en el comportamiento natural de cada versión de la aplicación con especial atención en la versión modificada
- Pruebas E2E con Appium
- Pruebas de VRT con Ressemble JS

### Técnicas de pruebas

- Manuales en el caso de las pruebas exploratorias
- Automáticas en el caso de de las pruebas E2E y Ressemble JS

# Suite de pruebas construida

La suite de pruebas construida permite validar diferentes errores dentro de la aplicación RedReader puesto que esta primero permite identificar de primera mano errores latentes con pruebas de exploración manuales, luego pruebas más especificas sobre el comportamiento y el flujo que se debería tener por medio de Appium y las pruebas implementadas y finalmente hace uso de Ressemble JS para hacer VRT y evaluar cambios que a simple vista no son tan notorios por el ojo humano.

Esta implementación permite detectar diferentes bugs y a medida que vaya siendo trabajada puede pasar a cubrir muchas más funcionalidades dentro de la aplicación.

### Requisitos para la ejecución

1) Instalar Node JS https://nodejs.org/es/
2) Instalar Android Studio, realizar todas las configuraciones de ambiente, incluyendo el JAVA_HOME y configurar un emulador https://developer.android.com/studio
3) Instalar Appium http://appium.io/docs/en/about-appium/getting-started/?lang=es#installing-appium
4) Tener un emulador corriendo y conocer el nombre del mismo

## Pruebas exploratorias

Para las pruebas exploratorias se realiza un proceso manual de validación por lo que en este caso es necesario que se instalen las diferentes versiones de la aplicación.

En primera instancia se deben tener los siguientes apks, que se encuentran a su vez en el repositorio dentro de la carpeta `mobile/apks`:

1) [Limpia](https://github.com/gabrielpintop/automated-tests/blob/main/mobile/apks/RedReader-limpia.apk)
2) [Modificada](https://github.com/gabrielpintop/automated-tests/blob/main/mobile/apks/RedReader-modificada.apk)

Luego de eso se debe instalar alguna de las dos versiones y realizar las pruebas necesarias:

1) Para probar la versión limpia se debe ejecutar el comando ´adb install RedReader-limpia.apk´ en la carpeta en la cual se descargaron los apks o en caso de que se haya clonado el repositorio, dentro de la carpeta `mobile/apks`
2) Para probar la versión limpia se debe ejecutar el comando ´adb install RedReader-modificada.apk´ en la carpeta en la cual se descargaron los apks o en caso de que se haya clonado el repositorio, dentro de la carpeta `mobile/apks`

Finalmente, se debe explorar la aplicación utilizando las diferentes funcionalidades que nos presenta y en lo posible realizando capturas de pantalla con el fin de poder realizar comparaciones si se encuentran componentes diferentes

## Pruebas E2E con Appium

(Esta suite de pruebas fue construida enfocada principalmente en los hallazgos presentados durante las pruebas exploratorias)

Con el fin de poder validar de forma efectiva el comportamiento de la aplicación a partir del conocimiento de como se debería en verdad comportar, se optó por implementar pruebas por medio de Appium, una herramienta que permite hacer pruebas sobre aplicaciones móviles.

Las pruebas implementadas pueden ser encontradas dentro del repositorio en el siguiente archivo https://github.com/gabrielpintop/automated-tests/blob/main/mobile/appium-testing/index.js

En primera instancia se debe definir que emulador se usará para las pruebas y una vez seleccionado el mismo se empiezan a ejecutar las pruebas desarrolladas sobre la aplicación en su versión limpia y luego de esto sobre su versión modificada. Al final de ambas ejecuciones se imprime en consola el resultado de las pruebas realizadas y se obtiene una captura de diferentes vistas de la aplicación para cada una de sus versiones dentro de la carpeta `mobile/screenshots`. 

La suite realiza las siguientes pruebas y toma una captura al realizar cada una de ellas las cuales son guardadas con un identificador:

1) Ocultar el modal de inicio de sesión seleccionando el modo anónimo
2) Probar cada una de las opciones de la primer vista de la aplicación (subreddits) con el fin de evaluar que al seleccionar cada uno de estos elementos se dirija de forma correcta a la vista asociada al mismo. Esto se hace evaluando los títulos mostrados con el nombre de la opción seleccionada
3) A su vez que una vez se selecciona una opción, sea posible volver a la pantalla principal de la aplicación
4) Prueba que sea posible abrir el modal de opciones desde la vista principal
5) Prueba que sea posible abrir la selección de cuentas, que el título coincida con la opción seleccionada y que se pueda ocultar la selección de cuentas
6) Prueba que sea posible abrir la selección de temas, que el título coincida con la opción seleccionada y que se pueda ocultar esta selección de temas
7) Prueba que sea posible ingresar a los ajustes de la aplicación
8) Valida cada una de las opciones de los ajustes puedan ser abiertas y que el título presentado coincida con el nombre de la opción seleccionada
9) Prueba abrir en específico la vista de "About"
10) Prueba abrir la licencia y regresar
11) Prueba abrir los cambios nuevos (What's new) y regresar
12) Prueba regresar a la vista de ajustes

* La prueba 1 puede ser vista en la función `main`, las pruebas 2 y 3 en la función `testSubreddits`, las pruebas 4-5-6 en la función `testMainOptions`, las pruebas 7 y 8 en la función `testSettings` y las pruebas 9-10-11 y 12 en la función `testAbout` 

### Ejecución

1) Ejecutar appium con el comando `appium` en un terminal
2) Entrar a la carpeta `appium-testing` y abrir un terminal en la raíz
3) Instalar las dependencias con el comando `npm i`
4) Ejecutar las pruebas con el comando `node index.js nombreEmulador`. Donde se debe reemplazar `nombreEmulador` por el nombre del emulador que se está ejecutando

La ejecución de la suite de pruebas puede ser evidenciada en el siguiente video: https://www.youtube.com/watch?v=HrNspm2NZG0

## Pruebas VRT con Ressemble JS

En principio esta suite de pruebas se debe ejecutar una vez se haya ejecutado la suite de E2E ya que es allí donde se generan las capturas que serán utilizadas para poder realizar las validaciones necesarias.

Se asume entonces que dentro de la carpeta `mobile/appium-testing/screenshots` existen dos carpetas con capturas para la versión limpia y la versión modificada de la aplicación y que dentro de cada carpeta existen imágenes en formato .png con un identificador número del 0 a n, donde la correspondencia entre las versiones está denotada por dicho identificador. 

Una vez cumplidas estás asunciones simplemente se pasa a listar los elementos dentro de la carpeta `mobile/appium-testing/screenshots/limpia` que contiene las capturas que hacen referencia a la versión limpia de la aplicación y se empieza a comparar cada una de las imágenes en esta carpeta con su semejante en la carpeta `mobile/appium-testing/screenshots/modificada`.

Siendo por ejemplo que la imagen `mobile/appium-testing/screenshots/limpia/0.png` se compara con la imagen `mobile/appium-testing/screenshots/modificada/0.png`. Y una vez termina la comparación, se imprime en consola el resultado del porcentaje de diferencia de ambas capturas, se guarda dentro de la carpeta ´results´ el resultado de la diferencia de las imágenes y se almacena en un objeto de resultados el contenido de la diferencia.

Al final de la ejecución se tiene entonces una carpeta llamada ´results´ con diferentes imágenes que hacen referencia a la comparación realizada y un archivo llamado ´report.json´ que contiene la información de todos los resultados de comparación realizados. 

En el caso de las imágenes generadas al comparar, estas muestran la diferencia de las mismas en color azul y se esta ignorando a su vez el status bar ya que allí cambia la hora dependiendo de la imagen. 

### Ejecución

1) Entrar a la carpeta `vrt-testing` y abrir un terminal en la raíz
2) Instalar las dependencias con el comando `npm i`
3) Ejecutar las pruebas con el comando `node index.js`

La ejecución de la suite de pruebas puede ser evidenciada en el siguiente video: https://www.youtube.com/watch?v=ssBf6GxFs2w y la implementación en el archivo https://github.com/gabrielpintop/automated-tests/blob/main/mobile/vrt-testing/index.js

# Resultados de pruebas

## Pruebas exploratorias

Son realizadas las pruebas haciendo uso del emulador y guardando los reportes de las pruebas realizadas en cada uno de los dispositivos. Luego de esto se comparan los resultados al ejecutar cada de una de las funcionalidades. A continuación se presentan los principales resultados encontrados al realizar estas pruebas que pueden ser indicios de bugs que deben ser corregidos.

(Se reutilizan algunas de las capturas generadas ya que reflejan lo mismo que las tomadas manualmente)

| Inicial  | Modificada | Errores |
|---|---|---|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/limpia/0.png"/>|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/modificada/0.png"/>|1) Se presenta el texto "MISO4208" que no debería estar presente|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/limpia/1.png"/>|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/modificada/1.png"/>|2) Se muestra un color rosado que no corresponde con el rojo del tema <br/> 3) No se muestra el subtitulo "Subscribed Subreddits"|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/limpia/2.png"/>|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/modificada/2.png"/>|4) Al hacer clic en "Front Page" se carga  la vista de "All Subreddits" <br/>5) El color de la barra de carga es rosado en vez de rojo|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/limpia/5.png"/>|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/modificada/5.png"/>|6) Al hacer clic en "All Subreddits" se carga  la vista de "Front Page"|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/limpia/13.png"/><br/><img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/limpia/14.png"/>|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/modificada/13.png"/><br/><img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/modificada/14.png"/>|7) No se abre el modal de "Reddit Accounts" al hacer clic en la opción de Accounts en el menú de selección|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/limpia/13.png"/><br/><img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/limpia/15.png"/>|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/modificada/13.png"/><br/><img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/modificada/15.png"/>|8) Al hacer clic en la opción de "Themes" se abre el modal de "Reddit Accounts"|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/limpia/17.png"/>|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/modificada/17.png"/>|9) En los ajustes de "Appearance" no se muestra el color del Navbar|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/manual/WhatsNewCorrect.png"/>|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/manual/WhatsNewCrash.png"/>|10) Al hacer clic en "Whats New" dentro de Settings/About la aplicación se cierra|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/screenshots/limpia/1.png"/>|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/manual/BackCrash.png"/>|11) Al hacer clic en el botón de regresar dentro de alguna de las opciones de "Settings", la aplicación se cierra|

### Pruebas E2E

Al finalizar la ejecución de las pruebas se obtuvieron los siguientes resultados: 

<img src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/appium-testing/AppiumResults.png" />

Donde al analizarlos a profundidad permiten identificar los siguientes errores:

1) Al hacer clic en "Front Page" se carga la vista de "All Subreddits"
2) Al hacer clic en "All Subreddits" se carga la vista de "Front Page"
3) No se abre el modal de "Reddit Accounts" al hacer clic en la opción de Accounts en el menú de selección
4) El texto del modal que se abre en la selección de temas al hacer clic en la opción de "Themes" no corresponde con lo esperado
5) Se presenta un error intentando volver dentro de "License"
6) Se presenta un error intentando volver dentro de "What's New"
7) Se presenta un error intentando volver dentro de "About"

Por lo que con estas pruebas es posible identificar a priori la mayoría de los errores encontrados en las pruebas exploratorias y adicionalmente da indicios de que hay problemas dentro de la vista de About y los botones de regresar

## Pruebas VRT

Una vez se realizó la comparación de las capturas se presentaron los siguientes resultados

<img src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/vrt-testing/VRTResults.png">

Los cuales al pasar analizados en profundidad nos permiten dar a entender que existen vistas que presentan diferencias significativas que si entramos a analizar permiten inferir lo siguiente (se muestran los errores no repetidos en la comparación):

| Comparación  | Porcentaje | Errores |
|---|---|---|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/vrt-testing/results/0.png"/>|5.13%|1) Hay una diferencia significativa en el color del navbar<br>2) El texto en el modal de seleccionar el modo de inicio de sesión es diferente|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/vrt-testing/results/1.png"/>|5.30%|3) El subtitulo "Subscribed Subreddits" parece no estar presente y las opciones se ven corridas|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/vrt-testing/results/5.png"/>|11.50%|4) El color del loading bar parece ser diferente|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/vrt-testing/results/14.png"/>|47.52%|5) Donde debería salir el modal de "Reddit Accounts", este no se encuentra presente|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/vrt-testing/results/15.png"/>|29.52%|6) Donde debería salir el modal de "Themes", sale el modal de "RedditAccounts"|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/vrt-testing/results/17.png"/>|1.62%|7) Parecen faltar subtitulos dentro de "Appearance"|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/vrt-testing/results/18.png"/>|0.68%|8) Parecen faltar subtitulos dentro de "Behaviour"|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/vrt-testing/results/20.png"/>|0.04%|9) Parecen faltar subtitulos dentro de "Cache"|
|<img width="300" src="https://github.com/gabrielpintop/automated-tests/raw/main/mobile/vrt-testing/results/23.png"/>|0.18%|10) El orden de los elementos dentro de About es diferente|


A partir de los resultados evidenciados con la suite de pruebas es posible plantear que se encontraron más de 10 bugs diferentes que pueden pasar a ser corregidos. Y a su vez, que la parte automatizada de las pruebas fue capaz de encontrar incluso más bugs de los reportados en la parte exploratoria o al menos dar la guianza de por donde habían errores

