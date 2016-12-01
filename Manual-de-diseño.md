El servidor se realizó con nodeJS + express y postgreSQL para la base de datos.

Del lado del servidor hay un archivo llamado api.js donde se encuentran todos los recursos que interactúan con la base de datos.

Base de Datos

Para ver la estructura de la base de datos en un formato correcto ingrese [aquí](https://github.com/tbert12/LincedIn-TallerII-SharedServer/wiki/Database-Structure).

##

##

## App Server

### Manual de usuario

Servidor para el cliente, realizado en C++. La base de datos está implementada con LevelDB.

Instalación

Herramientas

- CMake
- Docker
- Sphinx
- Doxygen
- Elastic Search (via docker) [[Readme](https://hub.docker.com/_/elasticsearch/)]

Librerías externas

- [Cesanta/Mongoose](https://github.com/cesanta/mongoose)| [DOC](https://docs.cesanta.com/mongoose/master/#/c-api/http_server.h/mg_serve_http.md/)
- [Google LevelDB](https://github.com/google/leveldb) | [DOC](https://rawgit.com/google/leveldb/master/doc/index.html)
- [JSON CPP](https://github.com/open-source-parsers/jsoncpp) | [DOC](http://open-source-parsers.github.io/jsoncpp-docs/doxygen/index.html)
- [JWT](https://github.com/benmcollins/libjwt)| [DOC](http://benmcollins.github.io/libjwt/)

Instalar Dependencias:

- --sudo apt-get install -y git curl g++ make cmake valgrind doxygen graphviz python3-setuptools pkg-config libsnappy-dev libleveldb-dev lcov libjansson-dev openssl libssl-dev docker.io docker-compose
- --docker run -p 9200:9200 elasticsearch
(si falla y lanza &quot; **bootstrap error&quot;.** Hacer &quot;sudo sysctl -w vm.max\_map\_count=262144&quot; sobre el host)

Clonar del [repositorio el proyecto](https://github.com/juanmanuelbouvier/LincedIn-TallerII-Server), luego verificar la instalación de todas las herramientas externas y ejecutar &quot;make build&quot;.

Uso

El comando make compila el proyecto y además genera automáticamente documentación del proyecto.

Todos los archivos generados por CMake (temporales o no) se guardan en directorios _build_ dentro de cada directorio particular donde se ejecuten instrucciones CMake.

**Sólo Compilación**

Para compilar el proyecto hay que ejecutar el comando make build

El ejecutable se creará en el directorio _config/build/bin_

**Correr**

Para ejecutar el proyecto con parámetros default hay que ejecutar el comando make run

El servidor estará escuchando en: [localhost:8081](http://localhost:8081).

El log se guarda en la carpeta logs y también funciona por stdout.

Para ver ayuda y versión ./config/build/bin/LincedInAppServer -h

Parámetros:

$./LincedInAppServer -s [SETTINGS FILE]

- **SETTINGS:** Path to setting file (json) Default: &quot;settings/setting.json&quot;

**Setting JSON structure**

{
    &quot;logger&quot;: {
        &quot;level&quot;: type number  //Sets log level. ERROR(0),  WARNING(1), INFO(2), DEBUG(3). Default: 3
        &quot;file&quot;: type string         //Set Path to write log. Default: &quot;LincedInAppServer.log&quot;
        &quot;show\_in\_stdout&quot;: type boolean      //If true the logs also be displayed in stdout. Default: true
    },
    port: type int        Sets port for incomming connections. Default: 8081,

        shared\_server\_url: type string        Url to shared server client. Format &quot;(URL|IP):PORT&quot;. Default: &quot;lincedin.herokuapp.com:80&quot;,

        firebase\_url: type string        Url to firebase server client. Format &quot;(URL)&quot;. Default: &quot;fcm.googleapis.com&quot;,

        firebase\_api\_key: type string        Api key to firebase server. Default: &quot;AIzaSyBE9xn7X8eo86rxJ\_ggiQt6IPx-Oxsb1Kg&quot;,

        db\_folder: type string        Folder who store DB files. Default: &quot;db&quot;,

        elastic\_host: type string        Elastic Search Client host. Default: &quot;localhost:9200&quot;

}



**Sólo Documentación**

Para generar documentación del proyecto hay que ejecutar el comando make doc

Se genera documentación con dos herramientas distintas: **Sphinx** y **Doxygen**. Se recomienda consultar la documentación de Doxygen pues la de Sphinx podría estar desactualizada al no ser una herramienta de tipo autodoc.

La documentación HTML de Doxygen se encontrará en el archivo _docs/build/doxymentation/html/index.html_

La documentación HTML de Sphinx se encontrará en el archivo _docs/build/sphinx/html/index.html_

**Limpiar archivos generados por CMake**

Para limpiar los archivos generados por CMake hay que ejecutar el comando make clean

Este comando remueve los directorios _build_

Borra los archivos generados al compilar y también toda la documentación generada por Sphinx y Doxygen.

**Testing**

Para correr los tests unitarios una vez generado el ejecutable del servidor, ejecutar &quot;make test&quot; o ir al directorio config/build/bin/ y correr **RunUnitTests**.

**Coverage (Actualmente 93.3 %)**

El coverage de los test se genera con el comando &quot;make coverage-test&quot;. Para visualizar los resultados abrir con el navegador el archivo /config/build/coverage/index.html.

**Valgrind**

Para correr el chequeo de memoria de valgrind, ejecutar el comando make valgrind una vez compilado el proyecto y generado el ejecutable correspondiente.

**#
[ANNOTATION:

BY &#39;Tomy A. Bert&#39;
ON &#39;2016-12-02T02:02:23&#39;
NOTE: &#39;Solo Docker compose build y docker compose up y ya tenes el server en localhost 8081. Comparte las carpetas db, logs y setting&#39;]**
**#
[ANNOTATION:

BY &#39;Tomy A. Bert&#39;
ON &#39;2016-12-02T02:02:23&#39;
NOTE: &#39;[ACORDARSE] Se va a cambiar por el compose con elastic&#39;] ****Docker**

Al hacer el build del Dockerfile se crea una imagen del entorno con las dependencias instaladas y el proyecto ya compilado. Por ejemplo, utilizar el comando &quot;docker-compose build&quot;. Es importante que el Dockerfile se encuentre en el directorio raíz del proyecto puesto que los archivos se copian al contenedor de Docker a través del comando COPY; es decir, el repositorio no se clona desde el Dockerfile sino que ya debe estar creado previamente.

Al correr la imagen se levanta el servidor dentro del container. Siguiendo con el ejemplo anterior, el comando sería &quot;docker-compose up&quot;.

Notar que en el ejemplo anterior se indica explícitamente que el puerto local 8081 está escuchando al puerto 8081 expuesto por el container. Si se desea utilizar otro puerto local puede seleccionarse en el archivo de configuración.

Por otro lado, los _flags_ -t y -i permiten correr una terminal interactiva dentro del container.

**API**

Para verlo en un correcto formato diríjase [aquí](https://github.com/juanmanuelbouvier/LincedIn-TallerII-Server/wiki/RESTful-API).

###

###

### Manual de diseño

Descripción

El sistema consta de tres partes principales. El modelo, la base de datos y los handlers.

Modelo

Son los objetos que representan el modelo de dominio, ante cualquier cambio en el modelo de negocio que impacte sobre el sistema hay que recurrir a estas clases, agregar o modificar funcionalidad depende completamente de estos objetos.

Están modelados:

- User (Usuario y toda su información)
- UserActivity (Actividad relacionada al usuario que se debe registrar, ej: fecha de ingresos)
- Skill
- Job
- JobPosition
- Education
- Geolocalization
- Chat (mensajería entre usuarios)
- Image (imágenes que suben los usuarios)
- Friends (relación entre usuarios)
- Recommendation (Recomendaciones de usuarios)

Base de Datos

Estructura de la base de datos, para verla en un formato correcto diríjase [aquí](https://github.com/juanmanuelbouvier/LincedIn-TallerII-Server/wiki/Database-Structure).

Handlers

Son los objetos que interactúan con el modelo y arman una respuesta acorde a lo definido en la API.

Existen los siguientes handlers

- ChatHandler
- FriendHandler
- GeolocalizationHandler
- ImagesHandler
- LoginHandler
- RecommendationHandler
- SearchHandler
- SharedServerHandler
- UserHandler

Para agregar un nuevo recurso a la api, se debe crear un handler y setearlo en HTTPRequestHandler.cpp a su uri correspondiente.

**Soluciones**

- --Se utilizó un patrón layers donde se comunican 4 capas. Server -&gt; Handlers -&gt; Modelo -&gt; BD
- --Se aprovechó mucho la Json CPP ya que da la posibilidad de trasladar muchos datos de distintos tipos a través de las capas.
- --Cada librería externa (mongoose, leveldb, jwt) tiene su wrapper para no arrastrar dependencias sobre todo el modelo.
- --Para las amistades/redes de la plataforma. Se utilizó un grafo bidireccional donde cada el arista tiene estados. (pendiente, rechazado, aceptado).
- --Para realizar búsquedas se utiliza ElasticSearch. Un motor de búsqueda muy potente  que está corriendo constantemente y escucha a través de un puerto. Se le envían mensajes http ya sea para indexar, obtener o buscar documentos (para ello se utilizó el cliente). El server no depende de elasticsearch. Solo las búsquedas.  Para indexar a los usuarios (recurso a buscar) se correr un thread aparte que cada 20 minutos lee todos los usuarios existentes en la base de dato e indexa los datos importantes en la DB.
- --Se implementó un sistema parecido al de Express Js para leer variables en los endpoints.
- --Se utiliza un Json con valores de configuración seteables, tales como el host del shared server, parámetros de logueo, etc.
- --Las imágenes se almacenan en la base de datos, cada una tiene un id único (clave) generado automáticamente por orden de llegada, luego el valor es la imagen codificada de alguna manera (nosotros elegimos base64). Al momento de hacer un update de un usuario se envía en la clave &quot;profile\_picture&quot; del body la imagen codificada. Luego para solicitar la imágen tenemos un endpoint /img/{id-imagen} el retorna la imagen codificada de la misma manera en la que se ingresó. Esto le da la cliente la flexibilidad de seleccionar la codificación que desee.
- --Todos los usuarios tiene una misma instancia de chat. Esto es una desventaja ya que si un usuario elimina el chat, se lo elimina a todos. Con un simple refactor donde a cada usuario se le guarda una instancia de chat podría solucionarse.
- --Se implementó un cliente que realiza request a server externos. Tuvimos un gran problema con express (sobre los return sin content). La solución era muy simple, pero dificil de encontrarla, sólo había que enviarle un header con &quot;Connection : close&quot;
- --Sobre geolocalización, level db y buscar personas cercanas.
Consta de 2 base de datos.

- -- **Geolocalization** :
El key es un string formado por la latitud/longitud con una cierta cantidad de decimales definidos desde el modelo. Esto permite que el modelo genere buckets en donde se guardan posiciones de usuarios en &quot;rectángulos&quot; del mapa. Por lo tanto, el tamaño del rectángulo varía por la cantidad de decimales definidas anteriormente.
Como se menciona implícitamente anteriormente, en el valor de esta BD, se van a encontrar las geolocalizaciones (con latitud,longitud correctas/más precisas y fecha de actualización) de cada usuario.

En **User\_Geolocalization** , la otra db. El key es el user\_id (perteneciente a la &quot;tabla&quot; user) y el valor es el key de su última ubicación guardada en la Base de datos &quot;Geolocalization&quot;. Esta BD permite acceder a la ubicación de un usuario sin necesidad de buscarlo en la otra Base de Datos. También, permite, que en un futuro, sea posible alojar datos extras de Geolocalizaciones. Por ejemplo (un historial).

El algoritmo para realizar búsquedas rápidamente es sencillo. Se le da una Posición (lat,lon) y un rango de búsqueda (tiene límite superior). Luego, utilizando la presición seteada en el modelo y por medio de cálculos realizados mediante la ecuación haversine se buscan los buckets (keys de la bd Geolocalization) donde hay que ingresar a buscar usuarios que estén dentro del rango.

Nota, la precisión apunta a con qué magnitud de los &quot;rectángulos&quot; en el mapa. No tiene absolutamente nada que ver a la precisión de la distancia final calculada, pues teniéndola en el valor es &quot;exacta&quot;.
Por medio de test de magnitud. Estimando que el rango máximo es 100 km, la precisión es de 2 decimales. Por lo tanto, los baldes están distanciados cada ~1 km.
Si la precisión tiene a 0. La cantidad de buckets vecinos disminuye pero  probablemente puede aumentar la cantidad de users en el bucket, sí tiende a ser grande pasa lo contrario.
