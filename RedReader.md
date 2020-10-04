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

## Pruebas e

# Resultados de pruebas

## Pruebas exploratorias

Son realizadas las pruebas haciendo uso del emulador y guardando los reportes de las pruebas realizadas en cada uno de los dispositivos. Luego de esto se comparan los resultados al ejecutar cada de una de las funcionalidades