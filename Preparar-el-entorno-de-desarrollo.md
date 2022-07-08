# Introducción
La idea de esto es poder trabajar en el código usando entornos virtuales, que son algo como instalaciones de python aisladas, normalmente una para cada proyecto, con sus paquetes y módulos instalados para ese proyecto en particular.

## Resumen:
* `pip install virtualenv` para instalar virtualenv
* `virtualenv venv` para crear el entorno con ese nombre
* `venv\Scripts\activate` para activar el entorno virtual
* `deactivate` # para desactivar el entorno

## Pasos para crear un entorno virtual
* Instalar virtualenv.
En el cmd escribir`pip install virtualenv` y dar enter.
* Crear el entorno.
Con el cmd ubicarse en la carpeta donde uno tenga pensado trabajar.
Luego, en el cmd escribir `virtualenv venv` y dar enter, `venv `puede ser cualquier nombre, es el nombre del entorno virtual. Se nos va a crear una carpeta con ese nombre.
* Activar el entorno virtual.
Luego escribir en el cmd `venv\Scripts\activate` y dar enter.
Se debería mostrar en el cmd, al inicio de la línea, el nombre del entorno virtual entre paréntesis `(venv)`. Eso significa que el entorno virtual está activado. Lo que se instale con `pip` mientras el entorno esté activado se va a instalar en el entorno virtual, no en la instalación global que tengamos de python.

Para desactivar: `deactivate`, debería desaparecer el nombre del entorno virtual entre paréntesis al inicio de la línea.

