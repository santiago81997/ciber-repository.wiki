Este ataque consiste en aprovechar el modo en que se ejecutan los comandos según su orden de prioridad en nuestro $PATH.

Por defecto cada usuario tiene su propio PATH, pero puede modificarlo mediante este comando export PATH=/ruta/que/queremos:$PATH. Con este comando lo que conseguimos es modificar nuestro PATH y añadir el orden en que queremos que se ejecuten.

Por ejemplo:
image

$PATH: /home/equipo/.local/bin:/usr/bin

Tenemos 2 rutas separadas por dos punto (:) y al ejecutar el comando, tendríamos

$PATH=/ruta/que/queremos:/home/equipo/.local/bin:/usr/bin
image

Con esto estaríamos modificando el orden por el que se busca cada comando, es decir, primero buscará el comando en /ruta/que/queremos, después en /home/equipo/.local/bin y por ultimo en /usr/bin

ATAQUE:

Esto explicado anteriormente lo vamos a aprovechar para explotar un archivo con permisos SUID. Lo que vamos a hacer va a ser lo siguiente:

Modificaremos el orden en que se van a buscar los comandos modificando nuestro PATH con la ruta total en donde vamos a guardar nuestro código malicioso.

Crearemos nuestro código malicioso en la ruta.

Buscaremos el script con permisos SUID y veremos si ahí se está usando algún comando en especifico

Si tenemos visualizamos algún comando que esté usando el script vamos a aprovecharlo para alterar la función del comando e introducir nuestro código malicioso

Vamos a ejemplificar:

Visualizamos si tenemos un fichero con permisos SUID (En mi caso ya se donde está pero voy a hacer la búsqueda para ver como se haría) (TIENE QUE ESTAR ROOT COMO PROPIETARIO)
image

Una vez lo tenemos vamos a visualizar que comandos se usan dentro, en nuestro caso es un archivo creado en C que usa el comando ps (Hemos cambiado la vista de usuario para hacerlo con uno que no esté en el grupo sudoers)
image

Ya hemos visto el comando, ahora vamos a inyectar nuestro código malicioso creando un .sh en una carpeta que vamos a añadir a nuestro path en una posición anterior a la de /usr/bin (Que es donde se alojan los comandos principalmente).

Este va a ser nuestro código malicioso, en el cual aprovecharemos los permisos SUID para que nos abra una shell como root.
image
image

Alteramos el Path y con esto ya podríamos hacer el ataque.
image

Ahora si ejecutamos el script backup que hemos encontrado anteriormente con permisos SUID, debido a la modificación del PATH, va a ejecutar con permisos de root el comando ps, pero en vez del comando ps, va a ejecutar nuestro codigo malicioso abriendonos una shell.
image

Con esto ya habriamos llevado a cabo nuestro ataque y podemos ejecutar comandos ya como root sin tener que meter credenciales de root.
image

CUALQUIER FALLO DE REDACCION O DE EXPLICACION PODEIS HACERMELO SABER POR AQUI (Que no se si se puede) O POR TWITTER @santiago81997.

Un saludo a todos y a darle duro al Hacking!