# Documentación Final Tomcat

# Aarón Fuentes Casanova

## 1.Arquitectura básica de Tomcat

### Introducción

**Apache Tomcat** es un servidor web y contenedor de servlets de código abierto que permite ejecutar aplicaciones web desarrolladas en Java. Se encarga de recibir peticiones HTTP, procesarlas y devolver las respuestas correspondientes al navegador.

### 1.1 Catalina

Catalina es el contenedor de servlets de Tomcat y constituye uno de sus componentes principales.

-   Se encarga de gestionar la ejecución de servlets y aplicaciones web Java.
-   Administra los diferentes contenedores internos de Tomcat.
-   Controla el ciclo de vida de las aplicaciones, desde su inicio hasta su finalización.
-   Gestiona las peticiones que llegan a las aplicaciones web.
-   Su implementación se encuentra principalmente en las clases Java del paquete `org.apache.catalina`, dentro del código de Tomcat.

### 1.2 Coyote

Coyote es el componente encargado de gestionar las conexiones y los protocolos de comunicación de Tomcat.

-   Actúa como conector entre los clientes (navegadores) y el servidor.
-   Recibe las peticiones HTTP y HTTPS.
-   Interpreta las peticiones y las transforma en solicitudes que Catalina pueda procesar.
-   Se encarga de enviar las respuestas HTTP de vuelta al cliente.
-   Su implementación se encuentra en el código de Tomcat, principalmente en el paquete `org.apache.coyote`.

### 1.3 Jasper

Jasper es el motor de Tomcat encargado de procesar las páginas JSP (JavaServer Pages).

-   Transforma las páginas JSP en código fuente Java.
-   Compila ese código Java para convertirlo en servlets.
-   Permite ejecutar páginas dinámicas cuyo contenido puede cambiar dependiendo de la petición.
-   Gestiona la compilación de las páginas JSP cuando es necesario.
-   Su implementación se encuentra principalmente en el paquete `org.apache.jasper`, dentro del código de Tomcat.

### 1.4 Manager y Host Manager

Son dos aplicaciones web que incorpora Tomcat para facilitar la administración del servidor.

#### Manager

-   Permite administrar las aplicaciones web que están instaladas en Tomcat.
-   Permite desplegar nuevas aplicaciones mediante archivos `.war`.
-   Permite iniciar, detener, reiniciar y eliminar aplicaciones.
-   También permite consultar información sobre las aplicaciones desplegadas y sus sesiones.
-   Se encuentra normalmente en el directorio `webapps/manager` y se accede mediante `http://localhost:8080/manager`.

#### Host Manager

-   Permite administrar los hosts virtuales de Tomcat.
-   Permite crear, eliminar, iniciar y detener hosts virtuales.
-   Facilita la gestión de diferentes sitios web dentro de una misma instalación de Tomcat.
-   Su configuración se relaciona con el archivo `server.xml`.
-   Se encuentra normalmente en el directorio `webapps/host-manager` y se accede mediante `http://localhost:8080/host-manager`.

### 1.5 Estructura básica de directorios

Tomcat organiza sus archivos en diferentes directorios, cada uno con una función específica. En una instalación estándar, destacan los siguientes:

| Directorio | Función |
|---|---|
| `bin/` | Contiene los ejecutables y scripts necesarios para iniciar, detener y administrar Tomcat. En Linux incluye scripts como `startup.sh` y `shutdown.sh`. |
| `conf/` | Almacena los archivos de configuración del servidor. Destaca `server.xml`, donde se configuran los puertos, conectores y hosts virtuales. |
| `webapps/` | Contiene las aplicaciones web que Tomcat puede desplegar y ejecutar. Aquí se encuentran archivos `.war` y carpetas de aplicaciones. |
| `lib/` | Contiene las bibliotecas Java (`.jar`) necesarias para el funcionamiento de Tomcat y sus componentes. |
| `logs/` | Almacena los registros del servidor, incluyendo información sobre su funcionamiento y posibles errores. |
| `work/` | Almacena archivos temporales generados durante la ejecución de las aplicaciones, como archivos compilados de JSP. |
| `temp/` | Contiene archivos temporales utilizados por Tomcat durante su funcionamiento. |

Estas carpetas forman parte de la estructura lógica de Tomcat, pero no tienen por qué encontrarse todas juntas. En instalaciones realizadas mediante los repositorios de Ubuntu, los archivos se distribuyen en diferentes ubicaciones del sistema.

En mi caso, la carpeta `/etc/tomcat10` contiene los siguientes ficheros:

![Directorio Apache](capturas/Apartado1/captura1DirectorioApache.png)

Si quieres ver donde se encuentran las carpetas, puedes ejecutar el comando `dpkg -L tomcat10`.

Por último, es importante distinguir entre las variables `CATALINA_HOME` y `CATALINA_BASE`: la primera hace referencia al directorio de instalación de Tomcat, mientras que la segunda identifica el directorio de configuración y datos de una instancia concreta.

### 1.6 Flujo interno de funcionamiento

El funcionamiento interno de Tomcat sigue una serie de pasos desde que
un usuario accede a una aplicación web hasta que recibe una respuesta.

1.  **Recepción de peticiones:** el navegador envía una petición HTTP o
    HTTPS al servidor Tomcat, normalmente a través del puerto 8080.
2.  **Procesamiento con Coyote:** el conector recibe la petición,
    interpreta el protocolo y la prepara para que pueda ser procesada.
3.  **Entrada en Catalina:** la petición llega al motor de contenedores,
    que se encarga de gestionar su procesamiento.
4.  **Distribución entre contenedores:** Catalina organiza el
    procesamiento mediante diferentes niveles:
    -   **Engine:** representa el motor que procesa las peticiones.
    -   **Host:** identifica el servidor virtual al que va dirigida la
        petición.
    -   **Context:** representa una aplicación web concreta.
    -   **Wrapper:** representa un servlet individual dentro de esa
        aplicación.
5.  **Ejecución de la aplicación:** el servlet correspondiente procesa
    la petición. Si se solicita una página JSP, Jasper se encarga de
    traducirla a código Java y compilarla como servlet cuando sea
    necesario.
6.  **Envío de la respuesta:** una vez procesada la petición, Tomcat
    devuelve la respuesta al navegador mediante Coyote.

#### Despliegue de aplicaciones

El despliegue es el proceso mediante el cual Tomcat instala y pone en funcionamiento una aplicación web.

-   Se copia un archivo `.war` o una carpeta de aplicación dentro de `webapps` (si se utiliza el despliegue automático).
-   Tomcat detecta la aplicación y la despliega.
-   Si se trata de un archivo `.war`, Tomcat puede descomprimirlo en una carpeta.
-   Catalina crea y configura el contenedor `Context` correspondiente.
-   Una vez desplegada, la aplicación queda disponible para recibir peticiones HTTP.


## 2. Configuración del servidor

### Archivos de configuración de Apache Tomcat

En Apache Tomcat, dentro del directorio `conf/`, se encuentran los principales archivos de configuración del servidor. Cada uno permite modificar diferentes aspectos de su funcionamiento, como los puertos, las conexiones, la seguridad, los usuarios o el comportamiento de las aplicaciones web.

Los ficheros de documentación se encuentran en la siguiente ruta: 

![Captura de los ficheros de configuración](capturas/Apartado2/captura1DirectorioConf.png)

Aunque en la instalación de tomcat que tengo yo, esta carpeta es un enlace simbólico de la carpeta /etc/tomcat10 como se puede ver en la siguiente captura:

![Captura del enlace simbólico](capturas/Apartado2/captura2EnlaceSimbolico.png)


#### 2.1 conf/server.xml

Es el archivo de configuración principal de Tomcat. Define la estructura y el funcionamiento general del servidor, así como los servicios y conectores que utiliza para recibir peticiones.

**Elementos que se pueden configurar:**

- **Server:** configuración global del servidor Tomcat, como el puerto de apagado y el mecanismo de cierre.
- **Service:** agrupa los conectores y el motor que procesan las peticiones.
- **Connector:** configura los puertos de conexión, los protocolos (HTTP o HTTPS), los tiempos de espera y otros parámetros de comunicación.
- **Engine:** define el motor que procesa las solicitudes recibidas.
- **Host:** permite configurar los nombres de dominio y los directorios donde se alojan las aplicaciones web.
- **Context:** permite establecer configuraciones específicas para una aplicación web.

**Ejemplo:** modificar el puerto HTTP en el que escucha Tomcat, que normalmente es el `8080`.

#### 2.2 conf/web.xml

Es el archivo de configuración general de las aplicaciones web desplegadas en Tomcat. Establece valores y comportamientos predeterminados que pueden aplicarse a todas las aplicaciones, salvo que estas tengan su propia configuración.

**Elementos que se pueden configurar:**

- **Servlets:** definición de componentes que procesan las peticiones HTTP.
- **Filtros:** permiten interceptar y modificar las peticiones y respuestas.
- **Welcome files:** establece los archivos que se muestran por defecto al acceder a una aplicación, como `index.html` o `index.jsp`.
- **Session timeout:** establece el tiempo de inactividad permitido antes de que una sesión expire.
- **MIME types:** relaciona las extensiones de archivos con sus tipos de contenido.
- **Error pages:** permite definir páginas personalizadas para determinados errores HTTP.

**Ejemplo:** establecer que las sesiones de las aplicaciones web expiren después de 30 minutos de inactividad.

#### 2.3 conf/tomcat-users.xml

Es el archivo encargado de gestionar los usuarios y sus roles dentro de Tomcat. Se utiliza principalmente para controlar el acceso a herramientas administrativas como Manager y Host Manager.

**Elementos que se pueden configurar:**

- **Users:** permite crear usuarios indicando su nombre y contraseña.
- **Roles:** define los permisos que pueden tener los usuarios.
- **User roles:** asigna uno o varios roles a cada usuario.

Algunos roles habituales son:

- `manager-gui`: permite acceder a la interfaz gráfica de administración de aplicaciones.
- `manager-script`: permite administrar aplicaciones mediante comandos o peticiones de texto.
- `admin-gui`: permite acceder a la interfaz gráfica de Host Manager.
- `admin-script`: permite administrar los hosts mediante comandos o peticiones de texto.

**Ejemplo:** crear un usuario administrador con permisos para desplegar, detener y gestionar aplicaciones web.

**Importante:** es recomendable utilizar contraseñas seguras y no conceder permisos administrativos innecesarios.

#### 2.4 conf/context.xml

Es el archivo que permite establecer configuraciones relacionadas con el contexto de las aplicaciones web. Puede utilizarse para definir comportamientos comunes a todas las aplicaciones desplegadas en Tomcat.

**Elementos que se pueden configurar:**

- **Resources:** define recursos disponibles para las aplicaciones, como conexiones a bases de datos mediante JDBC.
- **WatchedResource:** establece archivos que Tomcat debe vigilar para detectar cambios y recargar el contexto.
- **SessionCookie:** permite configurar aspectos de las cookies utilizadas para identificar las sesiones.
- **Manager:** configura el gestor de sesiones de las aplicaciones.
- **Environment:** permite definir variables de entorno específicas para las aplicaciones.

**Ejemplo:** configurar un recurso de conexión a una base de datos para que las aplicaciones puedan utilizarlo.

#### 2.5 Tabla resumen

| Archivo | Función principal |
|---|---|
| `server.xml` | Configura el funcionamiento general del servidor Tomcat. |
| `web.xml` | Define configuraciones predeterminadas para las aplicaciones web. |
| `tomcat-users.xml` | Gestiona los usuarios, roles y permisos administrativos. |
| `context.xml` | Configura los contextos y recursos de las aplicaciones web. |

**Conclusión:** `server.xml` configura el servidor completo, mientras que `web.xml` y `context.xml` están relacionados con el comportamiento de las aplicaciones web. Por su parte, `tomcat-users.xml` se centra en la gestión de usuarios y permisos.

## 3. Integración con servidor web

### 1. Comprobar que Apache esté instalado

Para integrar Apache Tomcat con un servidor web, en este caso Apache HTTP Server, primero debemos comprobar que Apache esté instalado en el sistema.

Para ello, ejecutamos el siguiente comando:

```bash
apache2 -v
```

Como se puede comprobar en la siguiente captura, Apache ya está instalado debido a las prácticas que hemos realizado anteriormente.

![Comprobación de Apache](capturas/Apartado3/captura1.png)

### 2. Configurar un reverse proxy hacia Tomcat

En este caso, vamos a configurar un reverse proxy desde Apache hasta Tomcat. Primero vamos a activar los módulos de Apache necesarios:

```bash
sudo a2enmod proxy
sudo a2enmod proxy_http
```

![Activación de módulos](capturas/Apartado3/captura2.png)

Una vez que los hemos activado, reiniciamos el servidor y comprobamos que estén activados:

```bash
sudo systemctl restart apache2
sudo apache2ctl -M | grep proxy
```

![Comprobación de módulos](capturas/Apartado3/captura3.png)

Ahora vamos a proceder a configurar el reverse proxy. Para ello, vamos a modificar el archivo de la página inicial de Apache:

```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```

![Edición del archivo de configuración](capturas/Apartado3/captura4.png)

Y vamos a añadir las siguientes líneas dentro del bloque `<VirtualHost *:80>`:

```apache
ProxyPass /HolaMundo http://localhost:8080/HolaMundo
ProxyPassReverse /HolaMundo http://localhost:8080/HolaMundo
```

El `ProxyPass` redirige las peticiones que llegan a `/HolaMundo` hacia Tomcat y el `ProxyPassReverse` modifica las cabeceras para que las redirecciones funcionen correctamente a través del proxy.

Una vez hechos los cambios, vamos a comprobar que la sintaxis sea correcta:

```bash
sudo apache2ctl configtest
```

![Comprobación de sintaxis](capturas/Apartado3/captura5.png)

Y después reiniciamos el servidor con el comando:

```bash
sudo systemctl restart apache2
```

Ahora comprobamos que podemos acceder a la página web desde Apache de la manera correcta.

![Acceso a través de Apache](capturas/Apartado3/captura6.png)

Como se puede ver, se visualiza correctamente. La diferencia está en la ruta, ya que con Tomcat utilizaba el puerto 8080 y con Apache utilizo el puerto 80.

De todas formas, si lo comprobamos desde la consola, podemos comprobar que ambos servicios funcionan de manera correcta:

```bash
curl -I http://localhost/HolaMundo/
curl -I http://localhost:8080/HolaMundo/
```

![Comprobación mediante curl](capturas/Apartado3/captura7.png)

## 4. Seguridad aplicada

### 1. Definir roles y usuarios en tomcat-users.xml

Primero tenemos que dirigirnos a la carpeta en la que se encuentra el archivo `tomcat-users.xml`. Normalmente suele ser `/etc/tomcat10`:

```bash
cd /etc/tomcat10
ls
```

![Comprobación del directorio de configuración](capturas/Apartado4/captura1.png)

Dentro de este fichero vamos a añadir las siguientes líneas entre las etiquetas `tomcat-users`:

```xml
<role rolename="manager-gui"/>

<user username="admin"
      password="MiPassword123"
      roles="manager-gui"/>
```

![Configuración de usuarios y roles](capturas/Apartado4/captura2.png)

Una vez que añadimos estas líneas, tenemos que reiniciar Tomcat con el comando:

```bash
sudo systemctl restart tomcat10
```

### 2. Restringir acceso al Manager

Para esto vamos a necesitar instalar el siguiente paquete de Tomcat:

```bash
sudo apt install tomcat10-admin
```

![Instalación del paquete de administración](capturas/Apartado4/captura3.png)

En este caso ya lo tenía instalado.

Ahora vamos a comprobar las restricciones para acceder al panel administrativo. Para ello entramos al archivo `manager.xml` que está dentro de la carpeta `/etc/tomcat10/Catalina/localhost`:

```bash
sudo nano /etc/tomcat10/Catalina/localhost/manager.xml
```

Vamos a restringir el acceso de tal forma que solo se pueda acceder desde este mismo equipo:

```xml
<Context docBase="/usr/share/tomcat10-admin/manager"
         antiResourceLocking="false"
         privileged="true">

    <Valve className="org.apache.catalina.valves.RemoteAddrValve"
           allow="127.0.0.1|::1"/>

</Context>
```

![Restricción del acceso al Manager](capturas/Apartado4/captura4.png)

Ahora vamos a comprobar que la autenticación funcione de manera correcta:

![Comprobación de autenticación](capturas/Apartado4/captura5.png)

Como se puede ver, a la hora de intentar acceder al Manager, nos pide el usuario y la contraseña.

Si ponemos nuestro usuario, comprobamos que podemos acceder correctamente:

![Acceso al Manager](capturas/Apartado4/captura6.png)

### 3. Configurar HTTPS con un keystore y un conector SSL

Primero comprobamos que esté instalado `keytool` para poder generar el certificado:

```bash
keytool -help
```

![Comprobación de keytool](capturas/Apartado4/captura7.png)

Ahora vamos a generar el certificado:

```bash
sudo keytool -genkeypair \
    -alias tomcat \
    -keyalg RSA \
    -keysize 2048 \
    -storetype PKCS12 \
    -keystore /etc/tomcat10/keystore.p12 \
    -validity 3650
```

![Generación del certificado](capturas/Apartado4/captura8.png)

Insertamos los datos que queramos:

![Introducción de los datos del certificado](capturas/Apartado4/captura9.png)

Y ahora comprobamos que se haya generado correctamente:

```bash
sudo ls -l /etc/tomcat10/keystore.p12
```

![Comprobación del certificado](capturas/Apartado4/captura10.png)

Como Tomcat tiene que acceder al certificado, vamos a asignarle los permisos correspondientes:

```bash
sudo ls -l /etc/tomcat10/keystore.p12
sudo chown tomcat:tomcat /etc/tomcat10/keystore.p12
sudo chmod 640 /etc/tomcat10/keystore.p12
```

![Asignación de permisos al certificado](capturas/Apartado4/captura11.png)

Vamos a ejecutar estos dos comandos para ello.

Ahora vamos a configurar el conector SSL en Tomcat. Para ello tenemos que acceder al archivo `server.xml` que está dentro de la carpeta `/etc/tomcat10`:

```bash
sudo nano /etc/tomcat10/server.xml
```

![Acceso a server.xml](capturas/Apartado4/captura12.png)

En este archivo vamos a bajar hasta encontrar la etiqueta `Connector` y justo después vamos a añadir lo siguiente:

```xml
<Connector port="8443"
           protocol="org.apache.coyote.http11.Http11NioProtocol"
           SSLEnabled="true">

    <SSLHostConfig>
        <Certificate
            certificateKeystoreFile="/etc/tomcat10/keystore.p12"
            certificateKeystorePassword="MiPassword"
            certificateKeystoreType="PKCS12"
            type="RSA"/>
    </SSLHostConfig>

</Connector>
```

![Configuración del conector SSL](capturas/Apartado4/captura13.png)

Donde `certificateKeystorePassword` es la contraseña que hemos utilizado para generar el certificado. Después de añadir estas líneas, tenemos que reiniciar el servidor Tomcat10.

```bash
sudo systemctl restart tomcat10
```

Y ahora si vamos al navegador podemos comprobar que se puede acceder mediante HTTPS:

```text
https://localhost:8443
```

![Comprobación del acceso HTTPS](capturas/Apartado4/captura14.png)

Como se puede comprobar aquí, podemos acceder a Tomcat mediante HTTPS. Al utilizar un certificado autofirmado, el navegador puede mostrar una advertencia de seguridad, ya que el certificado no ha sido emitido por una autoridad certificadora reconocida.

### 4. Activar Security Manager

Ahora vamos a proceder a activar el Security Manager.

El Java Security Manager es un mecanismo de seguridad que permite controlar y restringir las operaciones que pueden realizar las aplicaciones Java durante su ejecución. En Tomcat, se utiliza para limitar los permisos de las aplicaciones web mediante archivos de políticas, controlando aspectos como el acceso a archivos, las conexiones de red, la ejecución de procesos y la modificación de propiedades del sistema.

Su principal objetivo es mejorar el aislamiento entre aplicaciones y reducir los posibles daños que podría provocar una aplicación vulnerable o maliciosa. Sin embargo, requiere una configuración adecuada, ya que una restricción excesiva puede impedir el funcionamiento normal de algunas aplicaciones.

Java lo declaró obsoleto desde la versión 17 y lo deshabilitó definitivamente en Java 24. Sin embargo, como mi instalación utiliza la versión 21 de Java, vamos a poder activarlo.

Primero vamos a hacer una copia de seguridad por si ocurre algún problema:

```bash
sudo cp /etc/default/tomcat10 /etc/default/tomcat10.bak
```

![Copia de seguridad de la configuración](capturas/Apartado4/captura15.png)

Una vez realizado, vamos a proceder a activar el Security Manager. Para ello vamos a entrar al archivo `tomcat10` dentro de la carpeta `/etc/default`:

```bash
sudo nano /etc/default/tomcat10
```

![Edición de la configuración de Tomcat](capturas/Apartado4/captura16.png)

Y vamos a descomentar la siguiente línea:

```bash
SECURITY_MANAGER=true
```

![Activación del Security Manager](capturas/Apartado4/captura17.png)

Una vez que hemos hecho eso, vamos a reiniciar el servidor y vamos a comprobar si Java ha arrancado con el Security Manager. Para ello vamos a ejecutar el siguiente comando:

```bash
sudo systemctl restart tomcat10
ps -ef | grep '[o]rg.apache.catalina.startup.Bootstrap'
```

![Comprobación del Security Manager](capturas/Apartado4/captura18.png)

Como se puede ver, aparece el argumento `-Djava.security.manager`, por lo que ya está activado.

## 5. Pruebas de rendimiento

### 1. Medición inicial

Para estas pruebas, voy a estar utilizando ApacheBench.

ApacheBench es una herramienta de benchmarking HTTP que permite generar numerosas peticiones a un servidor y obtener métricas como solicitudes por segundo, tiempos de respuesta y porcentaje de errores.

Lo primero es ver cómo instalarlo. Para instalarlo hay que ejecutar este comando:

```bash
sudo apt install apache2-utils
```

![Instalación de ApacheBench](capturas/Apartado5/captura1.png)

En este caso ya lo tengo descargado, pero vamos a comprobarlo igualmente:

```bash
ab -V
```

![Comprobación de ApacheBench](capturas/Apartado5/captura2.png)

Como se puede ver, ya está instalado ApacheBench correctamente.

Una vez que lo tenemos instalado, vamos a realizar una prueba ejecutando este comando:

```bash
ab -n 1000 -c 10 http://localhost:8080/
```

Vamos a analizar cada parte del comando:

- `-n 1000` significa que se van a realizar un total de 1000 peticiones HTTP.
- `-c 10` significa que se van a mantener hasta 10 peticiones HTTP concurrentes.
- `http://localhost:8080/` es la URL en la que se van a realizar las pruebas.

Una vez que ejecutemos el comando, nos va a devolver una serie de resultados que podemos analizar.

![Resultados de la primera prueba](capturas/Apartado5/captura3.png)

Los valores más importantes son los siguientes:

| Métrica | Qué indica | Valor |
|---|---|---:|
| Time taken for tests | Tiempo total empleado para completar la prueba | 1.052 segundos |
| Complete requests | Número de peticiones completadas | 1000 |
| Failed requests | Número de peticiones que han fallado | 0 |
| Requests per second | Número de peticiones atendidas por segundo | 950.27 |
| Time per request | Tiempo medio de respuesta, según el tipo de métrica que muestra ApacheBench | 10.523 ms |
| Transfer rate | Velocidad de transferencia de datos | 719.20 kbytes/sec |
| Percentage of the requests served within a certain time | Distribución de tiempos de respuesta y percentiles | ![Distribución de tiempos de respuesta y percentiles](capturas/Apartado5/captura4.png) |

### 2. Modificación de configuración

Ahora vamos a analizar la configuración de Tomcat. Para ello nos vamos a dirigir al archivo `server.xml`. Antes de modificarlo, realizaremos una copia:

```bash
sudo cp /etc/tomcat10/server.xml /etc/tomcat10/server.xml.bak
```

![Copia de seguridad de server.xml](capturas/Apartado5/captura5.png)

Una vez que hemos hecho la copia, vamos a abrirlo y vamos a buscar la opción del conector que gestiona las peticiones HTTP:

```bash
sudo nano /etc/tomcat10/server.xml
```

![Acceso a server.xml](capturas/Apartado5/captura6.png)

Vamos a realizar algunos cambios en este conector para realizar las pruebas:

```xml
<Connector
    port="8080"
    protocol="HTTP/1.1"
    connectionTimeout="10000"
    maxThreads="300"
    maxConnections="10000"
    acceptCount="200"
    redirectPort="8443" />
```

![Modificación del conector HTTP](capturas/Apartado5/captura7.png)

En este caso, lo que hemos añadido o modificado es:

- `maxThreads="300"`: permite disponer de hasta 300 hilos para atender peticiones.
- `maxConnections="10000"`: amplía el número de conexiones que pueden ser gestionadas por el conector.
- `acceptCount="200"`: aumenta la capacidad de la cola de espera de conexiones cuando todos los hilos disponibles están ocupados.
- `connectionTimeout="10000"`: establece un tiempo de espera de 10 segundos asociado a determinadas fases de la conexión.

Una vez que hemos añadido estos cambios, vamos a reiniciar el servidor para que se apliquen:

```bash
sudo systemctl restart tomcat10
```

### 3. Segunda medición

Vamos a ejecutar la misma prueba una vez que hemos realizado los cambios:

```bash
ab -n 1000 -c 10 http://localhost:8080/
```

![Resultados de la segunda prueba](capturas/Apartado5/captura8.png)

Los valores obtenidos son los siguientes:

| Métrica | Qué indica | Valor |
|---|---|---:|
| Time taken for tests | Tiempo total empleado para completar la prueba | 1.250 segundos |
| Complete requests | Número de peticiones completadas | 1000 |
| Failed requests | Número de peticiones que han fallado | 0 |
| Requests per second | Número de peticiones atendidas por segundo | 799.91 |
| Time per request | Tiempo medio de respuesta, según el tipo de métrica que muestra ApacheBench | 12.501 ms |
| Transfer rate | Velocidad de transferencia de datos | 605.40 kbytes/sec |
| Percentage of the requests served within a certain time | Distribución de tiempos de respuesta y percentiles | ![Distribución de tiempos de respuesta y percentiles prueba 2](capturas/Apartado5/captura9.png) |

### 4. Comparación

Voy a volver a poner ambas tablas en este apartado para así no tener que volver a un punto anterior del documento.

#### Primera prueba

| Métrica | Qué indica | Valor |
|---|---|---:|
| Time taken for tests | Tiempo total empleado para completar la prueba | 1.052 segundos |
| Complete requests | Número de peticiones completadas | 1000 |
| Failed requests | Número de peticiones que han fallado | 0 |
| Requests per second | Número de peticiones atendidas por segundo | 950.27 |
| Time per request | Tiempo medio de respuesta, según el tipo de métrica que muestra ApacheBench | 10.523 ms |
| Transfer rate | Velocidad de transferencia de datos | 719.20 kbytes/sec |
| Percentage of the requests served within a certain time | Distribución de tiempos de respuesta y percentiles | ![Distribución de tiempos de respuesta y percentiles](capturas/Apartado5/captura4.png) |

#### Segunda prueba

| Métrica | Qué indica | Valor |
|---|---|---:|
| Time taken for tests | Tiempo total empleado para completar la prueba | 1.250 segundos |
| Complete requests | Número de peticiones completadas | 1000 |
| Failed requests | Número de peticiones que han fallado | 0 |
| Requests per second | Número de peticiones atendidas por segundo | 799.91 |
| Time per request | Tiempo medio de respuesta, según el tipo de métrica que muestra ApacheBench | 12.501 ms |
| Transfer rate | Velocidad de transferencia de datos | 605.40 kbytes/sec |
| Percentage of the requests served within a certain time | Distribución de tiempos de respuesta y percentiles | ![Distribución de tiempos de respuesta y percentiles prueba 2](capturas/Apartado5/captura9.png) |

Como se puede ver, hay varios valores que han cambiado, como puede ser el tiempo total empleado para completar la prueba, ya que en la segunda prueba se ha tardado más en completar la prueba. El número de peticiones atendidas por segundo es más bajo, al igual que sube el tiempo medio de respuesta y baja la velocidad de transferencia de datos.

Viendo esto, cualquiera podría decir que la configuración que hemos aplicado ha hecho que el servidor vaya más lento. Sin embargo, para realmente comprobar que estas pruebas se están realizando de manera correcta, habría que realizarla varias veces, porque los resultados pueden variar dependiendo de diferentes factores.

Por ejemplo, he vuelto a ejecutar la prueba una tercera vez con la misma configuración y he obtenido valores completamente diferentes:

![Resultados de la tercera prueba](capturas/Apartado5/captura10.png)

Como se puede ver en esta prueba, ha tardado menos que las dos anteriores, al tardar solo 0.866 segundos en realizarse.

Para comprobar realmente la veracidad de estas pruebas habría que realizar varias pruebas en diferentes momentos y con valores distintos, para comprobar en qué casos se desenvuelve mejor el servidor cuando cambiamos la configuración.

De todas formas, lo que hemos visto ha sido cómo realizar estas pruebas de manera bastante sencilla, por lo que ver que funciona y comprobar los resultados obtenidos, además de poder cambiar la configuración del servidor, es suficiente.



## 6. Recomendaciones de administración

Para garantizar el correcto funcionamiento, la seguridad y el rendimiento de un servidor Apache Tomcat, es importante seguir una serie de buenas prácticas de administración. Estas recomendaciones permiten prevenir posibles problemas, facilitar el mantenimiento del servidor y asegurar que las aplicaciones desplegadas funcionen correctamente.

### 6.1. Mantener Tomcat y Java actualizados

Es recomendable mantener tanto Apache Tomcat como Java actualizados a versiones que reciban soporte y actualizaciones de seguridad. Las actualizaciones permiten corregir vulnerabilidades, solucionar errores y mejorar el rendimiento del servidor.

Antes de realizar una actualización, es aconsejable comprobar la compatibilidad de las aplicaciones desplegadas con la nueva versión y realizar pruebas en un entorno de desarrollo o pruebas.

### 6.2. Realizar copias de seguridad

Es importante realizar copias de seguridad periódicas de los archivos de configuración y de las aplicaciones desplegadas.

Entre los elementos que conviene respaldar se encuentran:

- Los archivos de configuración, como `server.xml`, `web.xml`, `tomcat-users.xml` y `context.xml`.
- Las aplicaciones desplegadas y sus archivos WAR.
- Los certificados y almacenes de claves utilizados para HTTPS.
- Los datos de las aplicaciones, especialmente si se encuentran almacenados en el propio servidor.

Estas copias permiten restaurar la configuración o las aplicaciones en caso de errores, fallos del sistema o modificaciones incorrectas.

### 6.3. Aplicar medidas de seguridad

La seguridad debe ser una de las prioridades durante la administración de Tomcat. Para reducir los posibles riesgos, se recomienda:

- Ejecutar Tomcat con un usuario del sistema que tenga únicamente los permisos necesarios, evitando utilizar el usuario `root`.
- Utilizar contraseñas seguras para los usuarios de administración.
- Restringir el acceso a las aplicaciones Manager y Host Manager a usuarios autorizados y, cuando sea posible, a direcciones IP de confianza.
- Eliminar o deshabilitar aplicaciones que no sean necesarias, como las aplicaciones de ejemplos o documentación, en servidores de producción.
- Utilizar HTTPS para proteger las comunicaciones entre los clientes y el servidor.
- Configurar un firewall para permitir únicamente las conexiones necesarias.

### 6.4. Supervisar los logs del servidor

Los registros o logs permiten conocer el comportamiento del servidor y detectar posibles problemas.

Tomcat dispone de registros que permiten consultar información sobre el funcionamiento del servidor, errores, accesos y problemas relacionados con las aplicaciones.

En Ubuntu, los registros pueden consultarse habitualmente en `/var/log/tomcat10/`, aunque su ubicación puede variar dependiendo de la instalación y de la configuración utilizada.

Es recomendable revisar periódicamente los logs para:

- Detectar errores durante la ejecución de las aplicaciones.
- Identificar problemas de conexión o configuración.
- Detectar posibles intentos de acceso no autorizado.
- Comprobar el comportamiento del servidor ante determinadas cargas de trabajo.

También es importante evitar que los registros ocupen demasiado espacio en disco, utilizando mecanismos de rotación y eliminación de logs antiguos.

### 6.5. Controlar el consumo de recursos

Es recomendable supervisar el consumo de recursos del servidor, especialmente la memoria RAM, CPU, conexiones y espacio en disco.

Tomcat permite ajustar diferentes parámetros de configuración, como `maxThreads`, `maxConnections` y `acceptCount`, para adaptar su funcionamiento a las necesidades de las aplicaciones y a los recursos disponibles.

Sin embargo, estos valores no deben modificarse de manera arbitraria. Es aconsejable realizar pruebas de rendimiento y analizar los resultados antes de aplicar cambios definitivos.

También se debe controlar el consumo de memoria de Java y establecer límites adecuados cuando sea necesario.

### 6.6. Gestionar correctamente las aplicaciones desplegadas

Durante la administración de Tomcat, es importante mantener un control sobre las aplicaciones desplegadas y su estado.

Se recomienda:

- Comprobar que las aplicaciones funcionan correctamente después de su despliegue.
- Evitar desplegar aplicaciones que no sean necesarias.
- Realizar pruebas antes de actualizar aplicaciones en producción.
- Mantener copias de las versiones anteriores de las aplicaciones para facilitar una posible recuperación.
- Evitar modificar directamente los archivos de una aplicación desplegada sin conocer las consecuencias de dichos cambios.

### 6.7. Planificar el mantenimiento del servidor

El mantenimiento periódico permite prevenir problemas y mantener el servidor en buenas condiciones.

Entre las tareas de mantenimiento recomendadas se encuentran:

- Revisar periódicamente la configuración del servidor.
- Comprobar el estado del servicio Tomcat.
- Revisar los logs y posibles errores.
- Verificar el espacio disponible en disco.
- Comprobar las actualizaciones disponibles.
- Revisar los permisos de archivos y directorios.
- Realizar pruebas después de cualquier modificación importante.

En caso de realizar cambios en la configuración, es recomendable comprobar previamente que los archivos modificados no contienen errores y reiniciar el servicio únicamente cuando sea necesario.

### 6.8. Documentar los cambios realizados

Es recomendable mantener una documentación de los cambios realizados en la configuración del servidor, incluyendo los parámetros modificados, la fecha del cambio y el motivo por el que se realizó.

Esta documentación facilita la administración, permite identificar modificaciones que puedan haber provocado problemas y ayuda a otros administradores a comprender la configuración del servidor.

### Conclusión

La administración de Apache Tomcat requiere mantener el servidor actualizado, aplicar medidas de seguridad, realizar copias de seguridad, supervisar los registros y controlar el consumo de recursos.

Aplicar estas recomendaciones permite reducir los riesgos de seguridad, facilitar la resolución de problemas y mejorar la estabilidad y disponibilidad de las aplicaciones desplegadas.


## 7. Tomcat en contenedores (Docker)

### 7.1. Descargar una imagen oficial de Tomcat

Primero tenemos que comprobar que Docker esté instalado:

```bash
docker --version
```

![Comprobación descarga de docker](capturas/Apartado6/captura1.png)

Una vez que esté instalado, vamos a descargar la imagen más reciente de Tomcat. Para ello vamos a ejecutar este comando:

```bash
docker pull tomcat:latest
```

Y dejamos que se descargue la imagen:

**Captura 1: Descarga de la imagen de Tomcat**

![Descarga de la imagen de Tomcat](capturas/Apartado6/captura2.png)

Una vez que se termine de descargar, podemos ejecutar el comando `docker images` para comprobar que se haya descargado:

```bash
docker images
```

**Captura 2: Comprobación de la imagen descargada**

![Comprobamos que se descarga la imagen](capturas/Apartado6/captura3.png)

### 7.2. Montar aplicación de Tomcat

Ahora vamos a crear tanto la carpeta como el archivo index de nuestra aplicación:

```bash
mkdir -p /usr/local/tomcat/webapps/ROOT
nano /usr/local/tomcat/webapps/ROOT/index.html
```

En el archivo `index.html` voy a añadir el siguiente contenido:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Tomcat Docker</title>
</head>
<body>
    <h1>Tomcat ejecutándose en Docker - Aarón Fuentes Casanova</h1>
    <p>Esta aplicación web está alojada en un contenedor Docker.</p>
</body>
</html>
```

**Captura 3: Creación del directorio y del archivo index.html**

![Creación del directorio y el index](capturas/Apartado6/captura4.png)

**Captura 4: Contenido del archivo index.html**

![Contenido del archivo index](capturas/Apartado6/captura5.png)

Una vez que hemos hecho esto, vamos a crear el contenedor de Docker que aloja nuestra aplicación:

```bash
sudo docker run -d \
    --name tomcat-prueba \
    -p 8081:8080 \
    -v /usr/local/tomcat/webapps:/usr/local/tomcat/webapps \
    tomcat:latest
```

**Captura 5: Creación del contenedor Docker**

![Creación del contenedor de Docker](capturas/Apartado6/captura6.png)

Y ahora vamos a acceder a la aplicación mediante el navegador:

**Captura 6: Acceso a la aplicación mediante el navegador**

![Acceso a la aplicación web mediante el navegador](capturas/Apartado6/captura7.png)

Como se puede ver, he accedido a través del puerto 8081, debido al mapeo de puertos que hemos hecho en el comando de creación del contenedor, y se visualiza la página de manera correcta.

### 7.3. Diferencias entre Tomcat nativo y Tomcat en contenedor (Docker)

| Característica | Tomcat nativo | Tomcat en Docker |
|---|---|---|
| Instalación | Se instala directamente en el sistema operativo. | Se ejecuta a partir de una imagen Docker. |
| Gestión | Se gestiona normalmente mediante servicios del sistema, como `systemctl`. | Se gestiona mediante comandos de Docker. |
| Configuración | Los archivos se encuentran en las rutas del sistema, como `/etc/tomcat10`. | La configuración puede estar dentro del contenedor o montada desde el host. |
| Aislamiento | Comparte directamente el entorno del sistema operativo. | Dispone de aislamiento mediante las tecnologías de contenedores. |
| Dependencias | Depende de las librerías, versiones y configuración del sistema anfitrión. | La imagen incorpora los componentes necesarios para ejecutar Tomcat, aunque sigue dependiendo del kernel y los recursos del anfitrión. |
| Portabilidad | Puede requerir adaptar la instalación a otros sistemas. | Facilita trasladar el entorno entre sistemas compatibles con Docker. |
| Despliegue | Se realiza utilizando las rutas y herramientas de la instalación local. | Se pueden montar aplicaciones mediante volúmenes o incorporarlas a imágenes. |
| Actualización | Puede requerir actualizar el paquete y la instalación local. | Puede utilizarse una imagen nueva para crear un contenedor actualizado. |
| Recursos | Utiliza directamente los recursos disponibles del sistema. | También utiliza los recursos del anfitrión, pero permite aplicar límites de recursos. |
| Gestión de instancias | Se pueden configurar distintas instancias, pero requieren gestionar sus instalaciones y configuraciones. | Permite crear y gestionar múltiples contenedores de forma independiente. |
| Eliminación | Desinstalar Tomcat puede implicar eliminar paquetes y configuraciones. | Se puede eliminar el contenedor sin borrar los archivos externos montados. |

### 7.4. Ficha descriptiva de Tomcat en Docker

#### Descripción

Apache Tomcat en Docker permite ejecutar el servidor web dentro de un contenedor, utilizando una imagen que proporciona el entorno necesario para ejecutar las aplicaciones web Java.

#### Imagen utilizada

- Imagen: `tomcat:latest`
- Origen: Docker Hub.
- Puerto interno: 8080.
- Puerto externo utilizado: 8081.

#### Operaciones realizadas

- Descarga de la imagen oficial mediante `docker pull`.
- Creación de una aplicación HTML de prueba.
- Montaje de la carpeta de aplicaciones mediante un volumen.
- Creación y ejecución de un contenedor.
- Acceso a la aplicación mediante el navegador.

#### Ventajas observadas

- Facilita la creación de entornos aislados.
- Permite ejecutar Tomcat sin instalarlo directamente en el sistema anfitrión.
- Facilita el despliegue y la portabilidad de aplicaciones.
- Permite gestionar el servidor mediante comandos Docker.
- Facilita la reutilización de imágenes.

#### Limitaciones

- Requiere tener Docker instalado y funcionando.
- Es necesario conocer la gestión de contenedores, imágenes, volúmenes y puertos.
- El contenedor sigue dependiendo de los recursos del sistema anfitrión.
- Las imágenes y los contenedores requieren mantenimiento y actualizaciones.

#### Captura de pantalla

![Acceso a la aplicación web mediante el navegador](capturas/Apartado6/captura7.png)




