# application.properties

* **spring.data.mongodb.database**:
Nombre de la base de datos MongoDB. Si no existe una base de datos creada previamente, se creará una de forma automática con el nombre indicado en esta propiedad.

* **spring.data.mongodb.host**:
IP del host donde se encuentra desplegado el servidor MongoDB.

* **spring.data.mongodb.port**:
Puerto donde se encuentra desplegado el servidor MongoDB.

* **spring.messages.basename**:
Nombre base de los ficheros de mensajes para Spring. Esta propiedad no debe incluir los sufijos de idioma.

* **spring.messages.encoding**:
Formato de codificación para los ficheros de mensajes.

Nota: Se recomienda dejar “UTF-8” como valor para esta propiedad.

* **server.port**:
Número de puerto del servidor Tomcat.

* **server.ssl.key-store-type**:
Formato usado para almacenar el keystore que contiene el certificado para las conexiones HTTPS.

* **server.ssl.key-store**:
Ruta donde se encuentra el keystore que contiene el certificado para las conexiones HTTPS.

* **server.ssl.key-store-password**:
Contraseña del keystore que contiene el certificado para las conexiones HTTPS.

* **server.ssl.key-alias**:
Alias del certificado contenido en el keystore y que se usa para las conexiones HTTPS.

* **server.ssl.ciphers**:
Conjunto de algoritmos cuyo uso está permitido para el establecimiento de conexiones seguras (cipher suite).

* **server.ssl.protocol**:
Nombre del protocolo a utilizar para el establecimiento de conexiones seguras.

* **server.ssl.enabled-protocols**:
Nombre y versión de los protocolos que pueden ser usados para el establecimiento de conexiones seguras.

* **logging.level.org.&ast;**:
Nivel de log para librerías org.*

* **logging.level.com.&ast;**:
Nivel de log para librerías com.*

* **logging.level.us.etsii.&ast;**:
Nivel de log para librerías us.etsii.*

* **fixedDelay.in.milliseconds**:
Intervalo temporal entre el refresco de vulnerabilidades con CVE y el siguiente, expresado en milisegundos. 

Nota: No se recomienda dar un valor demasiado bajo a esta propiedad, ya que la actualización de vulnerabilidades es una tarea altamente costosa y puede llegar a consumir muchos recursos.

* **initial.delay.one.hour**:
Retraso inicial para la tarea de revisión de alarmas de 1 hora, expresado en milisegundos. 
Este retraso únicamente afecta al sistema la primera vez que se inicializa.

* **fixed.delay.one.hour**:
Intervalo temporal, expresado en milisegundos, entre una ejecución de la tarea de revisión de alarmas de 1 hora y la siguiente.

Nota: No se recomienda modificar el valor por defecto de esta propiedad.

* **initial.delay.six.hours**:
Retraso inicial para la tarea de revisión de alarmas de 6 horas, expresado en milisegundos. 
Este retraso únicamente afecta al sistema la primera vez que se inicializa.

* **fixed.delay.six.hours**:
Intervalo temporal, expresado en milisegundos, entre una ejecución de la tarea de revisión de alarmas de 6 horas y la siguiente.

Nota: No se recomienda modificar el valor por defecto de esta propiedad.

* **initial.delay.one.day**:
Retraso inicial para la tarea de revisión de alarmas de 1 día. 
Este retraso únicamente afecta al sistema la primera vez que se inicializa.

* **fixed.delay.one.day**:
Intervalo temporal, expresado en milisegundos, entre una ejecución de la tarea de revisión de alarmas de 1 día y la siguiente.

Nota: No se recomienda modificar el valor por defecto de esta propiedad.

* **initial.delay.one.week**:
Retraso inicial para la tarea de revisión de alarmas de 1 semana, expresado en milisegundos. 
Este retraso únicamente afecta al sistema la primera vez que se inicializa.

* **fixed.delay.one.week**:
Intervalo temporal, expresado en milisegundos, entre una ejecución de la tarea de revisión de alarmas de 1 semana y la siguiente.

Nota: No se recomienda modificar el valor por defecto de esta propiedad.

* **initial.delay.one.month**:
Retraso inicial para la tarea de revisión de alarmas de 1 mes, expresado en milisegundos. 
Este retraso únicamente afecta al sistema la primera vez que se inicializa.

* **fixed.delay.one.month**:
Intervalo temporal, expresado en milisegundos, entre una ejecución de la tarea de revisión de alarmas de 1 mes y la siguiente.

Nota: No se recomienda modificar el valor por defecto de esta propiedad.

* **initial.delay.six.months**:
Retraso inicial para la tarea de revisión de alarmas de 6 meses, expresado en milisegundos. 
Este retraso únicamente afecta al sistema la primera vez que se inicializa.

* **fixed.delay.six.months**:
Intervalo temporal, expresado en milisegundos, entre una ejecución de la tarea de revisión de alarmas de 6 meses y la siguiente.

Nota: No se recomienda modificar el valor por defecto de esta propiedad.


# preferences.properties

* **smtpHost**:
Host del servidor SMTP que se utilizará para enviar correos electrónicos de notificaciones a los usuarios.

* **smtpPort**:
Puerto del servidor SMTP que se utilizará para enviar correos electrónicos de notificaciones a los usuarios.

* **smtpPortSSL**:
Número del puerto SSL del servidor SMTP que se utilizará para enviar correos electrónicos de notificaciones a los usuarios.

* **smtpAuth**:
Bandera que indica si se requiere autenticación con el servidor SMTP (true) o no (false).

* **smtpSSLFallback**:
Bandera que indica si se va a utilizar la factoría de sockets SSL.

* **smtpFrom**:
Dirección de correos origen desde donde se enviarán los correos de notificación a los usuarios.

* **smtpPswd**:
Contraseña de la cuenta de correos origen desde donde se enviarán los correos de notificación a los usuarios.

* **cveUrl**:
URL de la web CVE desde donde se recupera la lista de vulnerabilidades.

Nota: Esta propiedad es crítica para el correcto funcionamiento de la aplicación, ya que si el sistema no puede conectarse a CVE, no podrá mantener la base de datos de vulnerabilidades actualizada.

* **res_year_all**:
Nombre del recurso CVE que contiene todas las vulnerabilidades de las que dispone.

Nota: Esta propiedad es crítica para el correcto funcionamiento de la aplicación, ya que si el sistema no puede conectarse a CVE, no podrá mantener la base de datos de vulnerabilidades actualizada.

* **res_year_YYYY**:
Nombre del recurso CVE de un año determinado, donde YYYY es el año de las vulnerabilidades a obtener.

Nota: Esta propiedad es crítica para el correcto funcionamiento de la aplicación, ya que si el sistema no puede conectarse a CVE, no podrá mantener la base de datos de vulnerabilidades actualizada.
