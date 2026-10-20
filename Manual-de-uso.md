# 12. Manual de uso

## 12.1. Introducción

Este manual describe el procedimiento para iniciar y utilizar las aplicaciones desarrolladas en el proyecto ETHAZI Reto 01. El sistema permite consultar y gestionar información procedente de diferentes bases de datos mediante una API centralizada, además de ofrecer una aplicación de escritorio, una aplicación móvil y una representación interactiva mediante Unity.

El objetivo es facilitar el uso de las aplicaciones sin necesidad de disponer de conocimientos de programación ni utilizar herramientas de desarrollo.

---

## 12.2. Inicio del sistema

Antes de utilizar cualquiera de las aplicaciones, es necesario iniciar los servicios del backend y las bases de datos mediante Docker Compose.

1. Abrir una terminal en la carpeta raíz del proyecto, donde se encuentra el archivo `compose.yaml` o `docker-compose.yml`.
2. Ejecutar el siguiente comando:
`docker compose up -d --build`
3. Esperar a que los contenedores se inicien y los servicios de base de datos estén disponibles.
4. Comprobar que la API responde correctamente accediendo desde un navegador a:
`http://localhost:8000/docs`
5. Esta dirección permite consultar la documentación interactiva de la API y comprobar las operaciones disponibles.

*Si la API no responde inmediatamente, esperar unos segundos y volver a intentarlo mientras terminan de iniciarse los servicios.*

---

## 12.3. Uso de la aplicación de escritorio (JavaFX)

La aplicación de escritorio permite consultar y gestionar los datos de las bases de datos disponibles mediante una interfaz gráfica.

### Inicio de la aplicación

1. Ejecutar el archivo `.jar` distribuido para la aplicación.
2. Esperar a que se abra la interfaz principal.
3. Comprobar que el backend está iniciado antes de realizar operaciones que requieran conexión con la API.

### Consulta de datos

1. Seleccionar la base de datos que se desea consultar.
2. Acceder al opción de consulta correspondiente.
3. Introducir los criterios solicitados, si procede.
4. Ejecutar la consulta.
5. Revisar los resultados mostrados en la interfaz.

*El sistema contempla conectores para Apache Derby, HSQLDB, H2 y Oracle, además de sistemas centrales de persistencia como MariaDB y SQLite. Las operaciones disponibles dependerán de las opciones implementadas en la interfaz.*

### Gestión de registros

La aplicación contempla operaciones CRUD sobre las bases de datos. Estas operaciones permiten:

* **Crear:** insertar nuevos registros cuando la interfaz lo permita.
* **Leer:** consultar los registros existentes.
* **Actualizar:** modificar la información de un registro.
* **Eliminar:** borrar registros seleccionados cuando esté disponible la opción correspondiente.

*Antes de confirmar una modificación o eliminación, se recomienda comprobar que se ha seleccionado el registro correcto.*

---

## 12.4. Uso de la aplicación móvil (Android)

La aplicación móvil permite consultar información de estudiantes o registros mediante un identificador, como el DNI, según las opciones disponibles en la aplicación.

### Inicio de la aplicación

1. Instalar el archivo APK proporcionado.
2. Abrir la aplicación desde el dispositivo Android.
3. Comprobar que el dispositivo dispone de conexión con el backend cuando se necesite realizar una consulta en línea.

*Para que el dispositivo pueda acceder a la API, debe utilizar una dirección accesible desde su red. Si el backend se ejecuta en otro equipo, `localhost` no representa ese equipo desde el móvil; será necesario utilizar la dirección de red correspondiente y tener configurado el acceso.*

### Consulta de información

1. Introducir el identificador solicitado en el campo de búsqueda.
2. Ejecutar la consulta.
3. Revisar la información que aparece en pantalla.
4. Si es necesario, realizar otra consulta introduciendo un identificador diferente.

*Si el identificador no existe o se produce un error de conexión, la aplicación debe mostrar un mensaje comprensible para el usuario.*

### Caché y funcionamiento sin conexión

La aplicación incorpora almacenamiento local mediante SQLite para conservar datos consultados previamente.

Cuando se consulta información que ya está almacenada en la caché, la aplicación puede recuperarla localmente. Esto permite agilizar las consultas anteriores y acceder a determinados datos sin conexión, siempre que se hayan guardado previamente.

La aplicación también recuerda el último identificador consultado, facilitando la continuidad del uso.

---

## 12.5. Uso de la aplicación interactiva (Unity)

La aplicación desarrollada en Unity permite introducir el nombre de un estudiante y visualizar de forma interactiva el Patronus asociado.

### Inicio de la aplicación

1. Ejecutar el archivo ejecutable distribuido para el sistema operativo correspondiente.
2. Esperar a que se cargue la escena principal.
3. Comprobar que aparece la interfaz de consulta.

### Consulta de un estudiante

1. Introducir el nombre del estudiante en el campo de texto.
2. Pulsar el botón de búsqueda o consulta disponible.
3. Esperar a que se procese la solicitud.
4. Revisar la representación visual del Patronus asociado al estudiante, si la consulta es válida.

### Gestión de errores

* Si el campo está vacío o la entrada no es válida, corregirla e intentarlo de nuevo.
* Si el estudiante no se encuentra, comprobar que el nombre se ha escrito correctamente.
* Si aparece un error de conexión o configuración, verificar que el backend está iniciado y que la aplicación tiene configurada una dirección de API accesible.

*La aplicación está preparada para ejecutarse como una aplicación distribuida, sin necesidad de modificar el código fuente durante su utilización habitual.*

---

## 12.6. Cierre del sistema

Para cerrar el sistema de forma ordenada:

1. Cerrar las aplicaciones de escritorio, móvil y Unity que se estén utilizando.
2. Abrir una terminal en la carpeta del proyecto.
3. Ejecutar el siguiente comando para detener los contenedores:
`docker compose stop`

Este comando detiene los servicios sin eliminar los contenedores ni los volúmenes de datos.

Si se desea detener y eliminar los contenedores y la red creada por Docker Compose, se puede ejecutar:
`docker compose down`

*Los volúmenes persistentes de MariaDB y Oracle no se eliminan con este último comando. No obstante, se recomienda no utilizar opciones que eliminen volúmenes si se desea conservar la información almacenada.*

---

## 12.7. Resolución de problemas habituales

| Problema | Posible causa | Solución recomendada |
| --- | --- | --- |
| **La API no responde** | El backend no se ha iniciado o todavía está arrancando. | Comprobar el estado de los contenedores con `docker compose ps` y revisar los registros con `docker compose logs backend-api`. |
| **No se puede conectar con una base de datos** | El servicio de base de datos no está disponible o existe un problema de configuración. | Comprobar que los contenedores están activos y revisar los registros del servicio afectado. |
| **La aplicación móvil no conecta con la API** | Se está utilizando una dirección no accesible desde el dispositivo. | Configurar la dirección de red del equipo donde se ejecuta el backend y comprobar la conectividad. |
| **No aparecen resultados** | El identificador o nombre introducido no existe, o la consulta no devuelve registros. | Revisar los datos introducidos y volver a realizar la consulta. |
| **La aplicación muestra un error inesperado** | Puede existir un problema de conexión, configuración o disponibilidad del servicio. | Comprobar el estado del backend y consultar los mensajes de error disponibles. |
| **La aplicación JavaFX no se abre** | Puede faltar un entorno Java compatible con el archivo distribuido. | Comprobar los requisitos de ejecución de la versión entregada. |

---

## 12.8. Recomendaciones de uso

* Iniciar los servicios de Docker antes de utilizar las funciones que requieren acceso al backend.
* Comprobar los identificadores y nombres antes de realizar consultas.
* Verificar los registros seleccionados antes de modificarlos o eliminarlos.
* No compartir credenciales ni modificar los archivos de configuración sin autorización.
* Evitar eliminar los volúmenes de Docker, ya que contienen datos persistentes.
* Ante problemas de conexión, comprobar primero el estado de la API y de los servicios de bases de datos.

*Para comprobar que los datos siguen disponibles después de reiniciar los servicios, puede realizarse una verificación cruzada de persistencia mediante una nueva consulta tras volver a iniciar el sistema.*

---

## 12.9. Resumen del procedimiento habitual

El procedimiento normal de utilización es el siguiente:

1. Iniciar Docker Compose.
2. Comprobar que la API está operativa.
3. Abrir la aplicación que se desea utilizar.
4. Realizar las consultas o las operaciones disponibles.
5. Cerrar la aplicación cuando se termine.
6. Detener los servicios de Docker si ya no se van a utilizar.

De esta manera, el usuario puede utilizar las distintas aplicaciones del proyecto sin tener que iniciar manualmente el backend o las bases de datos por separado.