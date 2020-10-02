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

|Marca|Modelo|Procesador|CPU|Memoria|Sistema operativo|
|---|---|---|---|---|
|Apple|MacBook Pro 2019|Intel Core i5|1.4GHz|8 GB|10.15.6|

- Se tiene el siguiente emulador de Android:

|Modelo|Sistema operativo|
|---|---|---|---|---|
|Pixel 2|Android 9.0|

### Funcionalidades a probar

Inicialmente se empezarán probando las funcionalidades Core planteadas en este documento con el fin de evaluar el desempeño de las mismas en ambas versiones de la aplicación

### Distribución presupuesto y objetivos

Se busca que el computador sea utilizado durante todo el proceso de pruebas y se busca distribuir las 8 horas de desarrollo siendo 1 hora para la definición de la estrategia de pruebas, 5 horas para la implementación de las pruebas y obtención de resultados y 2 horas para la creación del reporte y análisis de lo encontrado

### Nivel de pruebas

Se realizan pruebas a nivel de Sistema puesto que se probará el todo de la aplicación pero revisando funcionalidades en especifico al igual que flujos con los apks entregados.

### Tipos de pruebas

- Pruebas exploratorias con el fin de encontrar si en principio es posible identificar anomalías en el comportamiento natural de cada aplicación
- Pruebas E2E con Appium

### Técnicas de pruebas

- Manuales en el caso de las pruebas exploratorias
- Automáticas en el caso de de las pruebas E2E

# Resultados de pruebas

## Pruebas exploratorias

Son realizadas las pruebas haciendo uso del emulador y guardando los reportes de las pruebas realizadas en cada uno de los dispositivos. Luego de esto se comparan los resultados al ejecutar cada de una de las funcionalidades