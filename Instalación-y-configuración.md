# 3. Instalación y configuración

## 3.1 Introducción

Este documento describe el procedimiento de instalación, configuración y puesta en marcha del proyecto Reto 01.

El sistema utiliza Docker Compose para automatizar el despliegue del backend y de los sistemas de bases de datos definidos en el archivo de configuración. De esta forma, una vez obtenido el repositorio y configuradas las variables de entorno, es posible construir las imágenes necesarias, crear los contenedores e iniciar los servicios mediante un único comando.

El proyecto está compuesto por los siguientes elementos:

- **Backend:** API REST desarrollada en Python con FastAPI.
- **Oracle Database Free:** base de datos relacional asociada a la casa Ravenclaw.
- **MariaDB:** base de datos central del sistema.
- **SQLite:** almacenamiento basado en ficheros utilizado por los componentes configurados.
- **Bases de datos históricas:** ficheros de datos de Apache Derby, H2 y HSQLDB, según la configuración del proyecto.
- **Aplicación JavaFX:** cliente de escritorio.
- **Aplicación Android:** cliente móvil.
- **Cliente Unity:** aplicación interactiva.

Docker Compose automatiza la instalación y el arranque de los servicios definidos en su archivo YAML. Las aplicaciones cliente se ejecutan mediante sus propios procedimientos de desarrollo o distribución.

## 3.2 Requisitos previos

Antes de iniciar la instalación, el equipo debe disponer de las siguientes herramientas:

- **Git:** para descargar el repositorio del proyecto. Es importante que sea una versión desde 2.5x y superior.
- **Docker Desktop:** en Windows o macOS, o Docker Engine con Docker Compose en Linux.
- **Java y Maven:** cuando sea necesario ejecutar o construir la aplicación JavaFX desde el código fuente. Tiene que ser la version de Java 21
- **Android Studio:** para ejecutar o construir la aplicación Android.
- **Unity Hub y Unity Editor:** para abrir, ejecutar y construir el cliente Unity.

Las versiones de Java, Android Studio, Unity y sus dependencias deben ser compatibles con las utilizadas en el proyecto.

Para ejecutar únicamente el backend y los servicios de bases de datos, no es necesario instalar Python ni sus dependencias directamente en el equipo anfitrión, ya que el backend se construye y ejecuta dentro de un contenedor Docker.

## 3.3 Obtener el código fuente

Clona el repositorio del proyecto desde GitHub:

    git clone [URL_DEL_REPOSITORIO]

Accede a la carpeta del proyecto:

    cd [CARPETA_DEL_PROYECTO]

La carpeta debe contener, como mínimo, el archivo `docker-compose.yml`, la carpeta `backend` con el Dockerfile correspondiente y los directorios de datos y aplicaciones del proyecto.

Comprueba que estás situado en la raíz del repositorio antes de continuar.

## 3.4 Configuración de las variables de entorno

### 3.4.1. Crear el archivo `.env`

El archivo `.env` contiene las variables utilizadas por Docker Compose para configurar las credenciales y los parámetros de conexión de Oracle y MariaDB.

Crea el archivo `.env` en la misma carpeta que el archivo `docker-compose.yml`.

Su estructura debe seguir el formato siguiente:

    # ORACLE
    ORACLE_ADMIN_PASSWORD=contraseña_administrador
    ORACLE_HOST=localhost
    ORACLE_PORT=1521
    ORACLE_SERVICE_NAME=FREEPDB1
    ORACLE_USER=usuario_oracle
    ORACLE_PASSWORD=contraseña_usuario_oracle

    # MARIADB
    MARIADB_ROOT_PASSWORD=contraseña_root
    MARIADB_HOST=localhost
    MARIADB_PORT=3306
    MARIADB_DATABASE=nombre_base_datos
    MARIADB_USER=usuario_mariadb
    MARIADB_PASSWORD=contraseña_usuario_mariadb

Los valores anteriores son ejemplos de formato. Deben sustituirse por credenciales y nombres adecuados para el entorno.

No se deben publicar contraseñas reales en la wiki ni subir el archivo `.env` con credenciales al repositorio.

### 3.4.2. Función de las variables

**Oracle**

- `ORACLE_ADMIN_PASSWORD`: contraseña de administración utilizada durante la inicialización del contenedor.
- `ORACLE_HOST`: dirección del servicio Oracle para los clientes que se conectan desde el equipo anfitrión.
- `ORACLE_PORT`: puerto de acceso a Oracle.
- `ORACLE_SERVICE_NAME`: nombre del servicio de Oracle; en esta configuración se utiliza `FREEPDB1` como valor predeterminado.
- `ORACLE_USER`: usuario de aplicación creado para acceder a la base de datos.
- `ORACLE_PASSWORD`: contraseña del usuario de aplicación.

**MariaDB**

- `MARIADB_ROOT_PASSWORD`: contraseña del usuario administrador de MariaDB.
- `MARIADB_HOST`: dirección de MariaDB para las conexiones externas al contenedor.
- `MARIADB_PORT`: puerto de acceso a MariaDB.
- `MARIADB_DATABASE`: nombre de la base de datos central.
- `MARIADB_USER`: usuario de aplicación.
- `MARIADB_PASSWORD`: contraseña del usuario de aplicación.

**Importante:** dentro de la red de Docker Compose, el backend utiliza los nombres de servicio `oracle` y `mariadb` como hosts. Por tanto, `localhost` no debe utilizarse como host de Oracle o MariaDB desde el contenedor del backend.

Las variables `ORACLE_HOST` y `MARIADB_HOST` del archivo `.env` pueden utilizarse para conexiones desde aplicaciones externas, siempre que sus respectivas configuraciones lean esas variables.

Los nombres de variables deben coincidir con los utilizados por el código y por el archivo YAML.

## 3.5 Instalación y arranque mediante Docker Compose

### 3.5.1. Ejecutar el despliegue

Una vez clonado el repositorio y creado el archivo `.env`, abre una terminal en la raíz del proyecto y ejecuta:

    docker compose up -d --build

Este comando realiza automáticamente las operaciones definidas en el archivo `docker-compose.yml`:

1. Construye la imagen del backend a partir del Dockerfile situado en `./backend`.
2. Descarga las imágenes de Oracle Database Free y MariaDB si no están disponibles localmente.
3. Crea los contenedores definidos en la configuración.
4. Configura las variables de entorno de los servicios.
5. Crea o utiliza los volúmenes persistentes declarados.
6. Expone los puertos configurados en el equipo anfitrión.
7. Espera a que Oracle y MariaDB cumplan sus comprobaciones de estado antes de iniciar el backend, según las dependencias declaradas.
8. Inicia los servicios en segundo plano.

La instalación de las dependencias Python se realiza durante la construcción de la imagen del backend, siempre que el Dockerfile incluya las instrucciones correspondientes.

### 3.5.2 Servicios y puertos

La configuración de Docker Compose establece los siguientes servicios:

- **Backend API:** disponible en el puerto `8000`.
- **Oracle Database Free:** disponible en el puerto `1521`.
- **MariaDB:** disponible en el puerto `3306`.

Estos puertos se publican en el equipo anfitrión mediante las correspondencias declaradas en el archivo YAML.

El backend utiliza la red interna de Docker Compose para comunicarse con Oracle y MariaDB, utilizando los nombres de servicio correspondientes.

### 3.5.3 Comprobar el estado de los contenedores

Para comprobar que los servicios se han creado, ejecuta:

    docker compose ps

Para consultar los registros de todos los servicios:

    docker compose logs

Para consultar únicamente los registros del backend:

    docker compose logs backend-api

Estas comprobaciones permiten detectar errores durante la construcción, la inicialización de las bases de datos o el arranque de la API.

Oracle puede tardar más tiempo en inicializarse durante el primer arranque. Debe esperarse a que el servicio esté operativo antes de comprobar las conexiones.

### 3.5.4 Verificar el funcionamiento de la API

Con los servicios iniciados, abre el navegador y accede a:

    http://localhost:8000/docs

Esta dirección permite consultar la documentación interactiva de FastAPI, siempre que esté habilitada en la configuración del backend.

Desde esa página se pueden consultar los endpoints disponibles y realizar peticiones de prueba.

También debe comprobarse el endpoint de diagnóstico definido por el proyecto, verificando que devuelve la información esperada e identifica el reto como `R01`.

La instalación del backend se considerará verificada cuando la API responda correctamente y las conexiones necesarias con las bases de datos estén operativas.


## 3.6 Ejecutar las aplicaciones cliente

Las aplicaciones se distribuyen mediante sus respectivos ejecutables o paquetes de instalación. No es necesario abrir sus proyectos de desarrollo.

### 3.6.1 Aplicación de escritorio JavaFX

1. Localiza el JAR ejecutable distribuido con el proyecto.
2. Comprueba que el equipo dispone de una versión compatible de Java.
3. Abre el archivo mediante el mecanismo de ejecución asociado o ejecuta el comando de lanzamiento proporcionado.
4. Utiliza la interfaz para realizar las consultas disponibles.

La aplicación debe apuntar a la dirección de la API accesible desde el ordenador donde se ejecuta.

### 3.6.2 Aplicación móvil Android

1. Localiza el APK distribuido con el proyecto.
2. Transfiérelo al dispositivo Android si es necesario.
3. Instala la aplicación, autorizando la instalación desde esa fuente cuando el sistema lo solicite.
4. Abre la aplicación.
5. Comprueba que la dirección de la API está configurada correctamente.
6. Realiza una consulta de prueba.

Si el móvil utiliza la API del ordenador, ambos dispositivos deben disponer de conectividad de red entre sí. En ese caso, la dirección de la API no debe ser `localhost`, sino una dirección accesible desde el móvil.

La aplicación puede utilizar su almacenamiento local SQLite para recuperar información previamente guardada, según el funcionamiento implementado.

### 3.6.3 Cliente Unity

1. Localiza el ejecutable distribuido del cliente Unity.
2. Abre la aplicación.
3. Comprueba que la API está disponible.
4. Introduce el nombre de un estudiante.
5. Verifica que se muestra la información correspondiente y, cuando proceda, el Patronus asociado.

Si el cliente se ejecuta en otro ordenador, debe configurarse para acceder a la dirección de la API publicada por el equipo que aloja Docker.

## 3.7 Detener y volver a iniciar el sistema

Para detener los servicios sin eliminar los contenedores:

    docker compose stop

Para volver a iniciarlos:

    docker compose start

Para detenerlos y eliminar los contenedores, conservando normalmente los volúmenes persistentes:

    docker compose down

Para volver a desplegar el sistema después de haberlo detenido:

    docker compose up -d --build

No se recomienda eliminar los volúmenes persistentes, ya que contienen los datos almacenados por Oracle y MariaDB.

## 3.8 Solución de problemas

### La API no está disponible

- Comprueba que Docker está iniciado.
- Espera unos minutos si es el primer arranque.
- Comprueba que el archivo `.env` está configurado.
- Verifica que los contenedores se han iniciado correctamente.

### Las aplicaciones no encuentran la API

- Comprueba que el backend está operativo.
- Verifica la dirección y el puerto configurados en la aplicación.
- Si utilizas un móvil u otro ordenador, comprueba la conectividad de red.
- No utilices `localhost` para acceder al ordenador anfitrión desde otro dispositivo.

### Una aplicación no se inicia

- Comprueba que el archivo distribuido corresponde a tu sistema operativo o dispositivo.
- En JavaFX, verifica que existe una versión compatible de Java.
- En Android, comprueba la compatibilidad del dispositivo con el APK.
- En Unity, verifica que se han distribuido el ejecutable y los recursos necesarios.

### Los datos no aparecen o no se conservan

- Comprueba que las bases de datos están operativas.
- Verifica que no se han eliminado la carpeta `data` ni los volúmenes de Docker.
- Comprueba que la consulta se realiza sobre el sistema de datos esperado.

Si el problema persiste, consulta los registros de Docker o contacta con el equipo responsable del proyecto.

## 3.9 Consideraciones de seguridad

- No compartas el archivo `.env` con credenciales reales.
- No elimines los volúmenes de datos sin disponer de una copia de seguridad.
- No expongas los puertos del sistema a redes no confiables.
- Si la API se utiliza desde otros dispositivos, configura la red de forma adecuada y limita el acceso a los equipos autorizados.

## 3.10 Verificación final

Antes de utilizar el proyecto, comprueba que:

- Docker está iniciado.
- El archivo `.env` está configurado.
- El comando `docker compose up -d --build` se ha ejecutado correctamente.
- La API está disponible en el puerto 8000.
- Oracle y MariaDB están operativos.
- La aplicación JavaFX se abre y puede consultar la API.
- La aplicación Android se instala y puede realizar consultas.
- El cliente Unity se abre y puede realizar consultas.
- Los datos necesarios se conservan entre reinicios.

## 3.11 Resultado esperado

Una vez completados estos pasos, el backend y las bases de datos estarán disponibles y las aplicaciones cliente podrán utilizar los servicios del sistema.

El procedimiento está diseñado para que un usuario pueda iniciar el entorno y utilizar las aplicaciones distribuidas sin instalar las herramientas de desarrollo ni modificar el código fuente.

