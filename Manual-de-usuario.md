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
