El manual de despliegue abordar el tema de la ejecución de la aplicación desde un punto de vista técnico, esto es, explica que hace falta y que pasos se deben seguir para desplegar el sistema de forma adecuada.

Comenzaremos describiendo los requisitos necesarios para poder lanzar la aplicación, luego hablaremos de como configurar los parámetros de forma adecuada y por último veremos algunas herramientas que nos ayudarán a verificar que todo funciona correctamente.

El sistema puede ser desplegado tanto en entornos Windows como Linux. Concretamente, se ha probado con Windows 10 Pro y Ubuntu 18.04.2 LTS. Durante este manual, vamos a utilizar una imagen de Windows 10 en una [máquina virtual](https://mega.nz/#!WQcBXawb!MkZKuJQVRCZ9FLG0v7Pj6S-YIEDLB164FBC0Ultpc6k), la cual está dotada de 4 GB de memoria RAM y 30 GB de disco duro.

# Requisitos iniciales
Nada más arrancar la máquina virtual, lo primero que vamos a hacer es instalar un navegador web. Aunque se podría utilizar Microsoft Edge que trae por defecto Windows, hemos preferido instalar Firefox.

A continuación, necesitamos instalar el servidor MongoDB. 

### Instalación de MongoDB

Nos dirigimos a la web de MongoDB y nos descargamos la versión Community Server 4.0.9 para Windows de 64 bits.

<p align="center">
<img src="https://i.imgur.com/ZoCFHl7.png">
</p>

Una vez descargado, comenzamos con la instalación del fichero MSI.

<p align="center">
<img src="https://i.imgur.com/bxOkIYu.png">
</p>

Nada más abrir el instalador, se nos mostrará la ventana de la imagen anterior. Simplemente debemos darle a **_Next_**.

<p align="center">
<img src="https://i.imgur.com/zABTuGH.png">
</p>

En la siguiente ventana nos pedirá que aceptemos los términos y condiciones. Leemos la licencia, marcamos la casilla “_I accept the terms in the License Agreement_” y pasamos al siguiente paso.

<p align="center">
<img src="https://i.imgur.com/d2PQqxm.png">
</p>

Aquí, el instalador nos pregunta por el tipo de instalación que queremos hacer, completa o personalizada. Marcamos la opción “_Complete_” y continuamos.

<p align="center">
<img src="https://i.imgur.com/0r507wG.png">
</p>

En este paso, debemos marcar la casilla “_Install MongoDB as a Service_” y la opción “_Run service as a Network Service user_”. 

Más abajo podemos elegir el nombre que le queremos dar al servicio, que recomendamos dejar como “_MongoDB_”, ya que posteriormente llamaremos al servicio a través de scripts por este nombre.

Por último, podemos elegir donde queremos almacenar los datos y los ficheros log de MongoDB. Nosotros dejaremos las rutas por defecto, aunque pueden cambiarse sin ningún inconveniente. 
Una vez terminada la configuración de esta ventana, continuamos a la siguiente.

<p align="center">
<img src="https://i.imgur.com/mkEZmru.png">
</p>

En esta nueva fase de la instalación, MongoDB nos pregunta si queremos instalar MongoDB Compass, una interfaz gráfica para MongoDB. Esta herramienta es completamente independiente del servidor MongoDB, por lo que somos libre de instalarla o no. Una vez tomada la decisión, continuamos.

<p align="center">
<img src="https://i.imgur.com/KAGtqLM.png">
</p>

Por último, nos aparecerá una ventada donde podremos comenzar con la instalación haciendo click en **_Install_**.

<p align="center">
<img src="https://i.imgur.com/c83hI4z.png">
</p>

Tras unos minutos de instalación, el proceso debe finalizar con la siguiente ventana.

<p align="center">
<img src="https://i.imgur.com/t9rmrmG.png">
</p>

Tras instalar MongoDB, debemos continuar con la instalación del JDK de java. 

### Instalación JDK
Para instalar el JDK, debemos acceder a la web de Oracle y descargarnos la versión _JDK 8u201_ para Windows x64. Oracle nos pedirá que iniciemos sesión para poder realizar la descarga.

<p align="center">
<img src="https://i.imgur.com/5XDxyB2.png">
</p>

La instalación del JDK es bastante simple. La primera ventana que nos aparecerá tras iniciar el instalador será la siguiente:

<p align="center">
<img src="https://i.imgur.com/QQxdmmN.png">
</p>

Pulsamos **_Next_** para avanzar a la siguiente ventana.

<p align="center">
<img src="https://i.imgur.com/HJykLaU.png">
</p>

El instalador nos pedirá que seleccionemos aquellas características que queremos instalar. Seleccionamos “_Development Tools_” y dejamos la ruta de instalación por defecto. 

<p align="center">
<img src="https://i.imgur.com/cgLo6zx.png">
</p>

Durante la instalación, se nos pedirá que aceptemos los términos y condiciones. La leemos y pulsamos en **_Aceptar_**.

<p align="center">
<img src="https://i.imgur.com/Ypk9Ryc.png">
</p>

Junto al JDK, Java necesita instalar la JRE. se nos preguntará donde queremos realizar dicha instalación. Dejamos la ruta por defecto y avanzamos.

<p align="center">
<img src="https://i.imgur.com/staXREI.png">
</p>

Una vez terminada la instalación, cerramos la última ventana para continuar con la configuración del entorno.

### Configurar variable de entorno
El siguiente paso a realizar es configurar la variable de entorno para Java. Para ello, accedemos a las propiedades del sistema y luego a las variables de entorno.

<p align="center">
<img src="https://i.imgur.com/y3a0gND.png">
</p>

Creamos una nueva variable pulsando sobre el botón **_Nueva…_**.

<p align="center">
<img src="https://i.imgur.com/5IQG1Mf.png">
</p>

Le damos como nombre “_JAVA_HOME_” y en el valor de la variable introducimos la ruta donde se encuentra instalado el JDK. Finalizamos el proceso haciendo click en **_Aceptar_**.

<p align="center">
<img src="https://i.imgur.com/6L01Uda.png">
</p>

Para confirmar que hemos configurado correctamente la variable de entorno Java, podemos abrir una nueva ventana de comandos y ejecutar “_java –version_”. Si todo ha ido bien, nos debería aparecer la versión _1.8.0_201_ que instalamos previamente.

<p align="center">
<img src="https://i.imgur.com/I86T8yZ.png">
</p>


# Configuración de la aplicación
Tras configurar satisfactoriamente el entorno para la ejecución de la aplicación, continuaremos con el siguiente paso lógico, que no es otro que configurar la propia aplicación.
Lo primero que debemos hacer es descargarnos el [fichero de despliegue](https://github.com/gh-jvr/FVT/blob/master/FVT/src/main/resources/static/Deployment.7z). Este archivo 7z está compuesto por los siguientes ficheros y directorios:

<p align="center">
<img src="https://i.imgur.com/XeJ3i8p.png">
</p>

Los ficheros _fvt.bat_ y _fvt.sh_ tienen la misma función, incluir los recursos en el classpath del ejecutable y lanzar el jar. Si estamos en un entorno Windows, debemos lanzar el _.bat_ y si estamos en Linux, el _.sh_. Además, tenemos otros 2 scripts, _start_MongoDB.bat_ y _start_MongoDB.sh_, cuya ejecución es opcional y tienen como objetivo lanzar el servicio MongoDB en caso de no iniciarse automáticamente con el sistema.

Antes de lanzar la aplicación, debemos acceder a la carpeta _Resources_, donde se encuentran los ficheros de configuración. En la página _Propiedades_ de esta wiki se analiza una por una las propiedad contenidas en _application.properties_ y _preferences.properties_. 

Hay que aclarar que el ejecutable _FVT-1.0.0.jar_ contiene un keystore por defecto, por lo que es posible dejar la propiedad “_server.ssl.key-store_” con el valor “_classpath:static/keystore/keystore.p12_” y la propiedad “_server.ssl.key-store-password_” con el valor “_123456_”, aunque no se recomienda a la hora de pasar la aplicación a producción.

Por último, tras configurar las propiedades en ambos ficheros, abrimos _log4j2.xml_ y configuramos la ruta donde queremos almacenar el fichero log del sistema.

Si todo ha ido bien, podemos ejecutar el fichero _fvt.bat_ y comprobar que se abre una nueva ventana de comandos con el letrero de Spring.

<p align="center">
<img src="https://i.imgur.com/z7ql528.png">
</p>

Si accedemos a la ruta [https://localhost:8443](https://localhost:8443) es posible que veamos un aviso de advertencia de posible riesgo de seguridad. Esto se debe a que hemos usado un certificado autofirmado para el establecimiento de conexiones seguras, y por tanto, el navegador no puede validarlo correctamente.

<p align="center">
<img src="https://i.imgur.com/RYIrWKM.png">
</p>

Le damos a **_Avanzado…_** y luego a **_Aceptar el riesgo y continuar_** para poder acceder a la aplicación.

<p align="center">
<img src="https://i.imgur.com/GakCfWR.png">
</p>


# Herramientas
Ya hemos visto cómo configurar el entorno y la aplicación para poder llevar a cabo el despliegue de forma satisfactoria. Veamos ahora algunas herramientas que pueden ser de ayuda para el mantenimiento de la aplicación.

### Consultar base de datos
Para consultar la base de datos MongoDB, podemos hacer uso de la herramienta _Robo 3T_, una aplicación que permite consultar los datos almacenados en MongoDB a través de una interfaz gráfica. Podemos descargarla gratuitamente desde su web.
Una vez instalada, la herramienta tendrá este aspecto:

<p align="center">
<img src="https://i.imgur.com/ewmufsE.png">
</p>

Para conectarnos a nuestra base de datos, debemos crear una nueva conexión. Para ello, pulsamos en el botón **_Create_** de la parte superior de la ventana.

<p align="center">
<img src="https://i.imgur.com/DO4Ldmq.png">
</p>

En la nueva ventana de creación, le damos un nombre a la conexión y le indicamos la IP y el puerto donde se encuentra nuestra base de datos. Pulsamos en **_Save_** para persistir los cambios.

<p align="center">
<img src="https://i.imgur.com/3OBLHF7.png">
</p>

Nos conectamos a la conexión recién creada y nos aparecerá el siguiente árbol en el panel derecho.

<p align="center">
<img src="https://i.imgur.com/M0voGcJ.png">
</p>

En dicho árbol nos aparecerá nuestra base de datos con el nombre que le hayamos puesto en el fichero de propiedades, _FVT_DDBB_ en este caso.

Al desplegarlo, nos aparecerán todas las colecciones con los datos que va generando la aplicación.

<p align="center">
<img src="https://i.imgur.com/EM9ZPjl.png">
</p>

### Consultar ficheros log
Para visualizar ficheros log en tiempo real podemos hacer uso de la herramienta _Glogg_. Esta aplicación permite aplicar filtros y realizar búsqueda sobre las líneas de los logs que genera la aplicación. La herramienta es completamente gratuita y puede ser descargada de su propia web.

Una vez descargada e instalada, su funcionamiento es muy simple. Únicamente debemos indicarle donde se encuentra el fichero log a inspeccionar. 

<p align="center">
<img src="https://i.imgur.com/kI3QObo.png">
</p>

Una vez abierto el fichero, podemos configurar ciertos filtros para poder localizar los eventos importantes más rápidamente. 

<p align="center">
<img src="https://i.imgur.com/Gz22tN8.png">
</p>

