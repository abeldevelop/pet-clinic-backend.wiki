Estos son los cambios que se estan realizando en la versión SNAPSHOT actual


***

## Problema 1
### Descripción
Como hemos visto en la release anterior, estamos duplicando información tanto en los **pom.xml** como en los ficheros **bootstrap.properties**
### Solución
por ello se ha decidido crear starters (TODO ruta starters)

## Problema 2
### Descripción
No estamos teniendo en cuenta que podemos tener más de un entorno
### Solución
Se crean properties para los entornos **local** y **dev** (TODO ruta config-repository)

## Problema 3
### Descripción
Hay código duplicado en los servicios
### Solución
Se crea la libreria common-library (TODO ruta starters)
