En este manual vamos a ver el funcionamiento de la aplicación desde el punto de vista del usuario final. Veremos los servicios que ofrece la web y como acceder a ellos para sacarle el mayor potencial posible a la herramienta.
Abordaremos esta sección por apartados, los cuales permitirán describir de forma ordenada cada uno de los servicios ofrecidos.

# Página de inicio
Nada más acceder a la web, nos encontramos con la página de inicio.

<p align="center">
<img src="https://i.imgur.com/72r3W2x.png">
</p>

Tal y como vemos en la imagen, esta ventana tiene una breve descripción de la web, un botón para obtener más información sobre la aplicación y otro botón para acceder a la plataforma. 

En la parte superior podemos ver una barra con varias opciones: Dashboard, Seguimientos, Vulnerabilidades y Entrar. Las 3 primeras opciones solo están disponibles para usuarios registrados, por lo que, si se intenta acceder a ellas sin estar registrado, la aplicación nos redirigirá a la página de logeado.

<p align="center">
<img src="https://i.imgur.com/N3h8H8S.png">
</p>

Si pulsamos sobre el botón Entrar, la aplicación nos mostrará la ventana donde poder identificarnos.
Además, en la parte inferior derecha tenemos 3 botones que serán fijos en todas las vistas de la aplicación. Estos son:

Atribuciones y licencia: ![](https://i.imgur.com/VIRY1eX.png) 

Cambiar idioma al inglés: ![](https://i.imgur.com/zZRV0u6.png)

Cambiar idioma al español: ![](https://i.imgur.com/D1ugFy8.png)

Si pulsamos sobre el botón **_Más información_**, la web nos mostrará una ventana informativa sobre qué es y cómo funciona FVT.

<p align="center">
<img src="https://i.imgur.com/4Ci91HI.png">
</p>

Si pulsamos sobre el botón **_Acceder a la plataforma_**, se mostrará el formulario de acceso. Lo que nos lleva al siguiente apartado.


# Registro y acceso
La ventana de registro nos permite identificarnos o registrarnos en el sistema en caso de no haberlo hecho con anterioridad.

<p align="center">
<img src="https://i.imgur.com/0fxaQSo.png">
</p>

Si ya estamos registrados, podemos introducir nuestro correo electrónico, contraseña y pulsar sobre el botón **_Iniciar sesión_** para autenticarnos.
En caso de no estar registrados, podemos hacerlo pulsando sobre el botón _**Registrarse**_.

<p align="center">
<img src="https://i.imgur.com/yViKfse.png">
</p>

En esta ventana podemos introducir nuestro correo electrónico, contraseña y el nombre completo para registrarnos en el sistema. Bajo el campo de contraseña se puede apreciar una breve aclaración sobre las restricciones de la misma, estas son: 
* Longitud mínima de 9 caracteres.
* Al menos 1 número.
* Al menos 1 letra minúscula.
* Al menos 1 letra mayúscula.
* Al menos 1 de los siguientes caracteres: ¡#$&=_*+-.

Una vez introducidos los datos requeridos, tenemos la opción de finalizar el registro haciendo click en _**Registrarse**_ o cancelar el proceso y volver al login pulsando en **_Iniciar sesión_**.

Una vez identificado, es posible cerrar sesión a través del botón **_Cerrar sesión_**, disponible en el desplegable del botón del usuario en la esquina derecha de la barra principal de la aplicación.


# Configuración
La ventana de configuración es accesible a través del botón de configuración que aparece en el desplegable del usuario una vez autenticado.

<p align="center">
<img src="https://i.imgur.com/lu0dwla.png">
</p>

Tras pulsar sobre el botón, nos aparecerá la vista principal de configuración.

<p align="center">
<img src="https://i.imgur.com/Q4YcqWn.png">
</p>

En esta ventana podemos introducir el correo electrónico donde queremos recibir las notificaciones. Si no introducimos ninguna cuenta de correos electrónico, la aplicación no enviará ninguna notificación vía email, y, por tanto, únicamente podremos ver las notificaciones en la aplicación.

Por otro lado, también es posible configurar una alarma por defecto. La alarma por defecto facilita la creación de alarmas ya que permite ser usada tantas veces como deseemos. Los parámetros a introducir son:

* Si queremos habilitar o deshabilitar la alarma por defecto.
* Si queremos recibir las notificaciones también por correo electrónico.
* El nombre que le queremos dar a la alarma.
* El periodo temporal entre el lanzamiento de una notificación y la siguiente.

Una vez hemos rellenado el formulario, podemos guardar los cambios haciendo click en el botón _**Guardar configuración**_. 
Tras guardar la nueva configuración, nos aparecerá una pequeña notificación en la esquina superior derecha informándonos de que los cambios han sido almacenados correctamente.

<p align="center">
<img src="https://i.imgur.com/z3b9ii0.png">
</p>

Además, podemos ver como en la parte inferior ha aparecido un nuevo botón, que permite eliminar la alarma por defecto.

<p align="center">
<img src="https://i.imgur.com/xX9p2n9.png">
</p>


# Seguimientos y alarmas
En la vista de seguimientos tenemos la posibilidad de gestionar los artefactos software que queremos vigilar y configurar las alarmas que nos notificarán las vulnerabilidades encontradas. Podemos acceder a la vista pulsando sobre el botón **_Seguimientos_** de la barra superior.

<p align="center">
<img src="https://i.imgur.com/GUdkqTp.png">
</p>

Si no tenemos ningún seguimiento creado, la aplicación solo nos mostrará un botón donde poder crear uno nuevo.
En esta ventana tendremos siempre en la parte inferior derecha un link que nos da información sobre cómo crear correctamente un seguimiento.

<p align="center">
<img src="https://i.imgur.com/TPkNIA9.png">
</p>

Si pulsamos sobre el botón **_Crear un nuevo seguimiento_**, el sistema mostrará el formulario de creación de un nuevo seguimiento.

<p align="center">
<img src="https://i.imgur.com/WNEl4Pj.png">
</p>

Tal y como podemos ver, debemos introducir el nombre que le queremos dar al seguimiento y el nombre del software a seguir. El nombre del seguimiento debe ser algo que nos ayude a identificarlo de forma rápida, mientras que el nombre del software debe ser lo más preciso posible, ya que, a más información sobre el nombre y la versión del artefacto, menos falsas alarmas se producirán. 
Un posible ejemplo podría ser:

* Nombre del seguimiento: Spring Boot Web
* Nombre del Software: spring-boot-starter-web 2.0.2.RELEASE

Una vez hemos introducido los valores oportunos, pulsamos en **_Crear_** para finalizar el proceso de creación. Tras esto, el sistema nos redirigirá a la vista principal de seguimientos.

<p align="center">
<img src="https://i.imgur.com/EzxE5Bt.png">
</p>

Como vemos, aparece una tabla con la información de los seguimientos existentes. La tabla muestra el nombre del seguimiento, el número de alarmas que tiene configurado y un conjunto de botones que permiten realizar una serie de acciones sobre el seguimiento.

Además, en la parte superior izquierda aparece el botón de creación de nuevos seguimientos ![](https://i.imgur.com/yv7YMD0.png). 

A continuación, vamos a ver qué acciones podemos realizar sobre un seguimiento.

### Ver seguimiento ![](https://i.imgur.com/yW93wj0.png)
Haciendo click en este botón podemos ver la información que el sistema tiene almacenada con respecto al seguimiento.

<p align="center">
<img src="https://i.imgur.com/9A21XAB.png">
</p>

### Editar seguimiento ![](https://i.imgur.com/CEcHfY8.png)
Tenemos la opción de editar el nombre del seguimiento y el nombre del software a través de esta operación. Si pulsamos en el botón de edición, el sistema mostrará una ventana donde poder modificar los campos que creamos oportunos.


<p align="center">
<img src="https://i.imgur.com/bpatC2Z.png">
</p>

Para persistir los cambios, simplemente debemos pulsar sobre el botón **_Guardar_**.

### Eliminar seguimiento ![](https://i.imgur.com/cc3lfFL.png) 
Esta operación elimina del sistema tanto el seguimiento como las alarmas asociadas a dicho seguimiento.

Por último, tenemos la operación de gestionar las alarmas del seguimiento ![](https://i.imgur.com/4910JcT.png) . Esta acción nos permite, a su vez, realizar un conjunto de acciones. Si pulsamos sobre el botón de gestionar las alarmas, el sistema nos redirigirá a la ventana de gestión de alarmas.

<p align="center">
<img src="https://i.imgur.com/FTVA8Y2.png">
</p>

Como podemos ver, la vista es bastante parecida a la de seguimientos, con la diferencia de que la información a mostrar es el nombre de la alarma, el periodo temporal que le hemos asignado y las operaciones disponibles. Puesto que no tenemos ninguna alarma configurada para el seguimiento, el sistema no muestra ningún dato en la tabla. 
Para crear una nueva alarma, pulsamos sobre el botón de crear alarma ![](https://i.imgur.com/yv7YMD0.png).

<p align="center">
<img src="https://i.imgur.com/N9Dgamf.png">
</p>

En este formulario, el sistema nos pedirá el nombre de la alarma, si queremos habilitarla tras su creación, si queremos activar la notificación por correo electrónico y el periodo temporal que queremos darle para que se repita una vez se encuentre una vulnerabilidad para el seguimiento asociado.

Además, en la parte superior derecha podemos ver el botón **_Usar alarma por defecto_**, el cual permite usar la configuración de la alarma por defecto, siempre y cuando hayamos creado previamente una alarma por defecto en la configuración del sistema.

Para persistir los cambios, simplemente debemos pulsar en **_Crear_**. Una vez creada la alarma, el sistema nos volverá a redirigir a la vista principal de gestión de alarmas del seguimiento seleccionado.

<p align="center">
<img src="https://i.imgur.com/hOvJz9z.png">
</p>

Como vemos, las operaciones que se pueden realizar sobre una alarma son similares a las de un seguimiento. La única diferencia es la última operación, la cual nos permite habilitar o deshabilitar la alarma. Una alarma deshabilitada no lanzará ninguna notificación.

Con el seguimiento y la alarma creada en este apartado, el sistema comenzará a lanzar notificaciones cada 24 horas si encuentra alguna vulnerabilidad CVE cuya descripción contenga el nombre del software _spring-boot-starter-web 2.0.2.RELEASE_. para detener el lanzamiento de notificaciones, el usuario podrá deshabilitar la alarma, editar el seguimiento y actualizar el nombre del software a la nueva versión en caso de solucionar la vulnerabilidad, eliminar la alarma o eliminar el seguimiento.

Para hacer un uso adecuado de la herramienta, es recomendable tener tantos seguimientos como aplicaciones se tenga instalada en el equipo. Además, tal y como hemos visto, también se puede usar un seguimiento por cada artefacto software del que se quiera recibir notificaciones en caso de descubrirse nuevas vulnerabilidades.

<p align="center">
<img src="https://i.imgur.com/St90jnW.png">
</p>


# Notificaciones
Cuando una alarma se activa, lanza una notificación cada cierto tiempo para indicarnos que existe un problema de seguridad con un determinado artefacto software. El sistema tiene 2 medios para enviarnos notificaciones: a través de la propia aplicación y a través de correo electrónico, siendo esta último opcional.

Cuando se lanzan nuevas notificaciones, aparecerá una pequeña exclamación junto al icono de notificaciones, en la barra superior de la aplicación ![](https://i.imgur.com/kBGmjZs.png).

Si pulsamos sobre el botón de notificaciones, el sistema nos mostrará la lista completa de notificaciones producidas en el sistema.

<p align="center">
<img src="https://i.imgur.com/awGN0zO.png">
</p>

En la parte superior derecha tenemos el botón **_Eliminar todas_**, el cual nos permite eliminar todas las notificaciones a la vez.

Cada notificación tiene asociado como título, el nombre CVE de la vulnerabilidad encontrada. Dentro de cada notificación, tenemos el nombre del software vulnerable, la descripción de la vulnerabilidad y el momento exacto en el que se ha producido la notificación.

<p align="center">
<img src="https://i.imgur.com/zpLZ98Q.png">
</p>

Además, tenemos 2 botones. Uno que nos permite ver todos los detalles de la vulnerabilidad **_Ver vulnerabilidad_** y otro que nos permite eliminar la notificación **_Eliminar_**.

Si pulsamos sobre el botón de mostrar la vulnerabilidad, podremos ver gran parte de la información almacenada sobre esta. 

<p align="center">
<img src="https://i.imgur.com/SBGq7HR.png">
</p>

El icono de exclamación junto al botón de notificaciones desaparecerá cuando hayamos visto todas las notificaciones o las hayamos eliminados todas. 

Si tenemos habilitada la opción de recibir notificaciones al correo electrónico, recibiremos correos como este:


<p align="center">
<img src="https://i.imgur.com/aAuPnYy.png">
</p>


# Vulnerabilidades
En la pestaña de vulnerabilidades, accesible a través del botón **_Vulerabilidades_** de la barra superior de la aplicación, tenemos acceso a la lista completa de vulnerabilidades almacenadas en la base de datos.

<p align="center">
<img src="https://i.imgur.com/kE5LwLd.png">
</p>

Como vemos, tenemos una barra de búsqueda en la parte superior derecha que nos permite buscar por el nombre CVE y por el año de la vulnerabilidad. Para realizar una búsqueda, simplemente tenemos que aplicar alguno de los filtros y pulsar sobre el botón ![](https://i.imgur.com/vod0fbx.png).

<p align="center">
<img src="https://i.imgur.com/J4bQcUf.png">
</p>

Para eliminar los filtros y volver a la lista completa, simplemente debemos pulsar sobre ![](https://i.imgur.com/w1jwqGr.png).

En la lista de vulnerabilidades podemos ver que cada una de ellas tiene un nombre, una descripción y una serie de operaciones. Estas operaciones, son:

### Detalles de vulnerabilidad ![](https://i.imgur.com/yW93wj0.png)
Esta operación permite mostrar la información disponible sobre la vulnerabilidad.

<p align="center">
<img src="https://i.imgur.com/GfDwafb.png">
</p>

### Referencias de vulnerabilidad ![](https://i.imgur.com/bf7LaQ2.png)
Esta operación muestra la lista de referencias de la vulnerabilidad junto con su descripción. Si la vulnerabilidad no tiene referencias, este botón no aparecerá.

<p align="center">
<img src="https://i.imgur.com/nAFKyDx.png">
</p>


# Dashboard
El dashboard o cuadro de mando es una ventana que nos permite conocer, de un simple vistazo, el estado en el que se encuentra nuestro sistema. Esta vista es accesible a través del botón **_Dashboard_** disponible en la barra superior de la aplicación.

<p align="center">
<img src="https://i.imgur.com/mUtfs90.png">
</p>

Este cuadro de mando se divide en 3 secciones, aunque en la imagen superior solo veamos 2 de ellas. 
La primera sección es la de las estadísticas generales y su función es recopilar y mostrar datos sobre el estado general de nuestros seguimientos: el número de notificaciones total que tenemos, el número de notificaciones sin leer, los seguimientos que tenemos, las alarmas totales configuradas para todos los seguimientos y el número de artefactos software vulnerables.

Si queremos ver cuáles son las vulnerabilidades que afectan a nuestros seguimientos, debemos dirigirnos a la sección 2, la cual se despliega y se contrae pulsando sobre el botón **_Vulnerabilidades_**.

<p align="center">
<img src="https://i.imgur.com/Vm1d94U.png">
</p>

Cada una de las vulnerabilidades tiene la posibilidad de mostrar su información si se hace click en ellas.

<p align="center">
<img src="https://i.imgur.com/ttPHaOR.png">
</p>

La tercera sección es la de las gráficas. Esta parte del dashboard es configurable y necesita ser habilitada. Para ello, necesitamos acceder a la configuración del dashboard a través del botón inferior derecho ![](https://i.imgur.com/bPwBnyJ.png).


<p align="center">
<img src="https://i.imgur.com/lSQ64y5.png">
</p>

Tenemos 2 KPIs (Indicadores de rendimiento) que pueden ser habilitados y que podemos elegir una de las gráficas para su representación. Seleccionamos aquellos que queramos mostrar junto con el tipo de gráfica y persistimos los cambios pulsando **_Guardar_**.

<p align="center">
<img src="https://i.imgur.com/e2Tagsk.png">
</p>

Para terminar, hay que tener en cuenta que las vulnerabilidades encontradas para un determinado seguimiento se asocian a través de las notificaciones, por lo que, al eliminar las notificaciones, el dashboard entenderá que no existe dicha vulnerabilidad para dicho seguimiento (al menos hasta que se lancen nuevas notificaciones). Por tanto, se recomienda no eliminar las notificaciones hasta que la vulnerabilidad haya sido solventada, pues de lo contrario, es posible que el dashboard muestre información confusa. 