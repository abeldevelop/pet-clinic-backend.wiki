Estos son los cambios que se estan realizando en la versión SNAPSHOT actual


***

## Problema 1
Como hemos visto en la release anterior, estamos duplicando información tanto en los **pom.xml** como en los ficheros **bootstrap.properties** por ello se ha decidido crear starters (TODO ruta starters)

## Problema 2
No estamos teniendo en cuenta que podemos tener más de un entorno, por ello se crean properties para los entornos **local** y **dev**