## Quieres ser parte del desarrollo
Primero que nada comentar como funciona la incorporación

El proyecto tiene dos branches que siempre están activas:
* master
* develop

### master
Esta branch es la encargada de manejar los productos finales, es básicamente donde se encuentra las versiones release de la aplicación aquí es donde se genera versión y se incorporan varios cambios.

### develop
Es donde se incorporan los cambios antes de producción es donde se hacen las pruebas en conjunto del paquete de características a agregar.

## Flujo de incorporación de cosas nuevas
1. Necesitas generar una nuevo branch a partir de develop
1. Probar tus cambios, dejar sin bugs el cambio agregar
1. Crear un unit test del cambio, en caso de que no se solo Back-End
1. Generar un pull request con tu cambio y explicando el porque y como funciona
1. Tu cambio se incorpora a develop y luego pasara a master cuando se genere versión

* Se recomienda a partir de un commit estable de develop para que tus cambios puedan ser incorporados. no se aceptaran cambios de branch que parten de master porque complica la incorporación y retrasa versiones finales.

