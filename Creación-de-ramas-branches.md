Cuando trabajemos sobre una tarea que requiera cambios en el código, vamos a crear una rama a partir de develop:
Me paro sobre la rama a partir de la que quiero crear otra.

`git checkout develop`

Creo la rama:
Ejemplo:
`git checkout -b issue_xx/agregar_footer`

Realizar los cambios:
Pushear/subir los cambios:

`git push origin issue_xx/agregar_footer`

Luego crear el pull request (es una solicitud para que se agreguen nuestros cambios a la versión en desarrollo, rama `develop`)

Luego una vez tengamos una versión funcionando hacemos el merge a `main`, que va a ser nuestra rama de producción.

