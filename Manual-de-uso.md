# 12. Manual de uso

## 12.1. Introducción

Este manual describe el procedimiento para iniciar y utilizar las aplicaciones desarrolladas en el proyecto ETHAZI Reto 01. El sistema permite consultar y gestionar información procedente de diferentes bases de datos mediante una API centralizada, además de ofrecer una aplicación de escritorio, una aplicación móvil y una representación interactiva mediante Unity.

El objetivo es facilitar el uso de las aplicaciones sin necesidad de disponer de conocimientos de programación ni utilizar herramientas de desarrollo.

---

## 12.2. Inicio del sistema

Antes de utilizar cualquiera de las aplicaciones, es necesario iniciar los servicios del backend y las bases de datos mediante Docker Compose.

1. Abrir una terminal en la carpeta raíz del proyecto, donde se encuentra `docker-compose.yml`.
2. Ejecutar el siguiente comando:
   `docker compose up -d --build`
3. Esperar a que los contenedores se inicien y los servicios de base de datos estén disponibles.
4. Comprobar que la API responde accediendo a `http://localhost:8000/health`. La respuesta esperada es `{"reto":"R01","status":"ok"}`.
5. Consultar `http://localhost:8000/docs` para ver las rutas disponibles y probarlas.

_Si la API no responde inmediatamente, esperar unos segundos y volver a intentarlo mientras terminan de iniciarse los servicios._

---

## 12.3. Uso de la aplicación de escritorio (JavaFX)

La aplicación de escritorio presenta una lista unificada de estudiantes; no permite seleccionar directamente una base de datos.

### Inicio de la aplicación

El paquete distribuido está en `DEMO_ETHAZI_RETO1.zip`, ruta interna `DEMO_ETHAZI_RETO1/Hogwarts.jar`. Es una compilación JavaFX para Windows de 64 bits y requiere Java 21 de 64 bits.

Desde PowerShell, en la raíz del repositorio:

```powershell
Expand-Archive .\DEMO_ETHAZI_RETO1.zip -DestinationPath .\demo -Force
java -jar .\demo\DEMO_ETHAZI_RETO1\Hogwarts.jar
```

Inicia Docker Compose antes de abrir el cliente. JavaFX utiliza `http://127.0.0.1:8000` de forma fija y debe ejecutarse en el mismo equipo que el backend. El ejecutable actual no permite cambiar esa dirección, por lo que no se conecta directamente a un servidor común situado en otro equipo.

### Consulta de datos

1. Escribir parte del nombre en el campo de búsqueda para limitar los resultados.
2. Usar el selector de casa para filtrar la lista en la interfaz.
3. Seleccionar un estudiante para consultar sus detalles.

El filtro por casa es local: la API no admite `GET /students?casa=...`. Las bases históricas se consultan desde el backend; JavaFX no permite seleccionar un conector individual.

### Gestión de registros

La interfaz permite:

- **Crear:** añadir un estudiante nuevo de Hogwarths.
- **Leer:** consultar estudiantes y sus detalles.
- **Actualizar y eliminar:** operar únicamente sobre estudiantes de Hogwarths.

Los registros de las casas históricas son de solo lectura. Los cambios se guardan primero en SQLite y el backend intenta sincronizarlos con MariaDB.

---

## 12.4. Uso de la aplicación móvil (Android)

La aplicación móvil permite consultar estudiantes mediante su identificador UUID o su nombre. El identificador esperado por la API no es un DNI.

### Inicio de la aplicación

1. Extraer e instalar `DEMO_ETHAZI_RETO1/Hogwarts.apk` desde `DEMO_ETHAZI_RETO1.zip` en un dispositivo Android 7.0 o posterior (API 24+).
2. Abrir **Configurar API** en la aplicación.
3. En un teléfono físico, indicar la URL del equipo que ejecuta Docker, por ejemplo `http://<IP-del-equipo-con-Docker>:8000/`. No se puede usar `127.0.0.1` para llegar a otro equipo.
4. En un emulador conectado por ADB, ejecutar `adb reverse tcp:8000 tcp:8000` en el equipo anfitrión y usar `http://127.0.0.1:8000/`.
5. Probar la conexión desde la aplicación y guardar la URL.
6. Comprobar que el dispositivo tiene conexión de red con el backend para realizar consultas en línea.

### Consulta de información

1. Introducir el UUID o el nombre del estudiante en el campo de búsqueda.
2. Ejecutar la consulta.
3. Revisar la información que aparece en pantalla.
4. Si es necesario, realizar otra consulta introduciendo un identificador diferente.

_Si el identificador no existe o se produce un error de conexión, la aplicación debe mostrar un mensaje comprensible para el usuario._

### Caché y funcionamiento sin conexión

La aplicación incorpora almacenamiento local mediante SQLite para conservar datos consultados previamente.

Cuando se consulta información que ya está almacenada en la caché, la aplicación puede recuperarla localmente. Esto permite agilizar las consultas anteriores y acceder a determinados datos sin conexión, siempre que se hayan guardado previamente.

La aplicación también recuerda el último identificador consultado, facilitando la continuidad del uso.

---

## 12.5. Uso de la aplicación interactiva (Unity)

La aplicación desarrollada en Unity permite introducir el nombre de un estudiante y visualizar de forma interactiva el Patronus asociado.

### Inicio de la aplicación

1. Extraer `DEMO_ETHAZI_RETO1/UNITYEXE/` de `DEMO_ETHAZI_RETO1.zip` y ejecutar `ETHAZI_R01_Unity.exe` en Windows de 64 bits. Mantén junto al ejecutable todos los archivos incluidos en esa carpeta.
2. Iniciar Docker Compose en el mismo equipo: Unity utiliza la URL fija `http://127.0.0.1:8000` y no permite configurar un servidor remoto.
3. Esperar a que se cargue la escena principal y aparezca la interfaz de consulta.

### Consulta de un estudiante

1. Introducir el nombre del estudiante en el campo de texto.
2. Pulsar el botón de búsqueda o consulta disponible.
3. Esperar a que se procese la solicitud.
4. Revisar la representación visual del Patronus asociado al estudiante, si la consulta es válida.

### Gestión de errores

- Si el campo está vacío o la entrada no es válida, corregirla e intentarlo de nuevo.
- Si el estudiante no se encuentra, comprobar que el nombre se ha escrito correctamente.
- Si aparece un error de conexión o configuración, verificar que el backend está iniciado y que la aplicación tiene configurada una dirección de API accesible.

_La aplicación está preparada para ejecutarse como una aplicación distribuida, sin necesidad de modificar el código fuente durante su utilización habitual._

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

_Los volúmenes persistentes de MariaDB y Oracle no se eliminan con este último comando. No obstante, se recomienda no utilizar opciones que eliminen volúmenes si se desea conservar la información almacenada._

---

## 12.7. Resolución de problemas habituales

| Problema                                       | Posible causa                                                                          | Solución recomendada                                                                                                           |
| ---------------------------------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **La API no responde**                         | El backend no se ha iniciado o todavía está arrancando.                                | Comprobar el estado de los contenedores con `docker compose ps` y revisar los registros con `docker compose logs backend-api`. |
| **No se puede conectar con una base de datos** | El servicio de base de datos no está disponible o existe un problema de configuración. | Comprobar que los contenedores están activos y revisar los registros del servicio afectado.                                    |
| **La aplicación móvil no conecta con la API**  | Se está utilizando una dirección no accesible desde el dispositivo.                    | Configurar la dirección de red del equipo donde se ejecuta el backend y comprobar la conectividad.                             |
| **No aparecen resultados**                     | El identificador o nombre introducido no existe, o la consulta no devuelve registros.  | Revisar los datos introducidos y volver a realizar la consulta.                                                                |
| **La aplicación muestra un error inesperado**  | Puede existir un problema de conexión, configuración o disponibilidad del servicio.    | Comprobar el estado del backend y consultar los mensajes de error disponibles.                                                 |
| **JavaFX no se abre**                           | No hay Java 21 de 64 bits o el sistema no es Windows de 64 bits.                        | Instalar Java 21 de 64 bits y ejecutar el JAR distribuido en Windows 10/11 de 64 bits.                                           |

---

## 12.8. Recomendaciones de uso

- Iniciar los servicios de Docker antes de utilizar las funciones que requieren acceso al backend.
- Comprobar los identificadores y nombres antes de realizar consultas.
- Verificar los registros seleccionados antes de modificarlos o eliminarlos.
- No compartir credenciales ni modificar los archivos de configuración sin autorización.
- Evitar eliminar los volúmenes de Docker, ya que contienen datos persistentes.
- Ante problemas de conexión, comprobar primero el estado de la API y de los servicios de bases de datos.

_Para comprobar que los datos siguen disponibles después de reiniciar los servicios, puede realizarse una verificación cruzada de persistencia mediante una nueva consulta tras volver a iniciar el sistema._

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
