En esta entrada vamos a explicar que son las capabilities y para que las usamos.

Las capabilities (orientadas a la ciberseguridad) son capacidades que se le otorgan a ciertos comandos para hacer según que cosas especiales. En nuestro caso nosotros las usamos para cuando ya hayamos explotado X vulnerabilidad y hayamos podido convertirnos en usuario ROOT. Una vez hemos vulnerado el sistema si queremos salirnos y posteriormente volver a entrar y volver a ser root, tengamos que pasar nuevamente por el mismo proceso de explotación de vulnerabilidades (que en algunos momento puede ser MUY largo) y perdamos tiempo tontamente ya que ya sabemos hacerlo. Lo que haremos entonces es otorgar una vez vulnerado el sistema, otorgar capabilitie que nos permitirá convertirnos en root rápidamente la próxima vez que nos volvamos a conectar.

Vamos a proceder a explicarlo con capturas.

Hemos vulnerado el sistema con un ataque Path Hijacking y ya somos root (Explicación de Path Hijacking en la issues Nª 1).
image

Vamos a crear una capabilite para el comando php. (Capabilitie extraída de https://gtfobins.github.io/gtfobins/php/#capabilities)
image

Una vez creada, vamos ahora a salirnos de la sesión root, volveremos a meternos como si fuésemos un usuario normal y escanearemos las capabilities que existen.
image

Ahora que vemos nuestra capabilitie creada vamos a usarla para volver a ser root (Cada capabilitie tiene su manera de ejecutarse para poder convertirnos en root).
image

Esta es una forma de aprovechar UNA capabilite. Hay otras capabiliteis posibles, os recomiendo investigar que capabilities podemos crear para convertirnos en ROOT. Yo he usado la pagina https://gtfobins.github.io/ para esta en concreto, pero en la misma hay muchas mas capabilities para crear.

Un saludo a todo y recordad...

Viva el libre conocimiento y el hacking!