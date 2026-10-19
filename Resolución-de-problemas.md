# 14. Resolución de Problemas

## 14.1. Introducción

Durante el desarrollo del proyecto ETHAZI Reto 01 pueden aparecer diferentes incidencias relacionadas con la configuración del entorno, la conexión entre aplicaciones, el acceso a las bases de datos y la ejecución de los clientes.

Esta sección recoge los procedimientos de diagnóstico y resolución de los problemas técnicos más habituales del sistema, con el objetivo de facilitar su mantenimiento y permitir que cualquier integrante del equipo pueda identificar y solucionar una incidencia.

Los problemas se organizan según los componentes de la arquitectura: backend Python, bases de datos, aplicación JavaFX, aplicación Android, cliente Unity y control de versiones con Git.

---

## 14.2. Problemas del backend y la API

### 14.2.1. Error al iniciar el servidor FastAPI

* **Síntoma:** El servidor no arranca o aparece un error al ejecutar Uvicorn.
* **Posibles causas:**
* El entorno virtual no está activado.
* Faltan dependencias del proyecto.
* El módulo indicado en el comando de ejecución no coincide con la estructura de carpetas.
* El puerto utilizado ya está ocupado.


* **Procedimiento de resolución:**
1. Acceder a la carpeta del backend.
2. Activar el entorno virtual.
3. Instalar las dependencias definidas en `requirements.txt`.
4. Comprobar la ruta del módulo principal de la API.
5. Volver a iniciar el servidor y revisar los mensajes de la consola.


* **Ejemplo de ejecución:**
```bash
python -m uvicorn api.main:app --reload

```


*(El comando debe adaptarse a la estructura real del proyecto. Si se utiliza otra ruta para el archivo principal, será necesario modificar la referencia del módulo).*



### 14.2.2. Error al instalar dependencias

* **Síntoma:** Python indica que no encuentra un módulo necesario para ejecutar la aplicación.
* **Posibles causas:**
* La dependencia no está instalada.
* Se está utilizando un intérprete de Python diferente al del entorno virtual.
* El fichero `requirements.txt` no contiene todas las dependencias necesarias.


* **Solución:**
Activar el entorno virtual e instalar las dependencias:
```bash
python -m pip install -r requirements.txt

```


Si se incorpora una nueva dependencia necesaria para el proyecto, debe añadirse al fichero `requirements.txt` para facilitar la reproducción del entorno en otros equipos.

### 14.2.3. Advertencia sobre WebSocket en Uvicorn

* **Síntoma:** Aparece un mensaje similar a `No supported WebSocket library detected`.
* **Causa:** Uvicorn no encuentra una biblioteca compatible para gestionar conexiones WebSocket.
* **Solución:** Si el proyecto necesita utilizar WebSocket, instalar las dependencias correspondientes, por ejemplo:
```bash
python -m pip install "uvicorn[standard]"

```


Si la aplicación únicamente utiliza peticiones HTTP convencionales, esta advertencia no implica necesariamente que la API esté fallando. Debe comprobarse el funcionamiento real de los endpoints antes de modificar la configuración.

---

## 14.3. Problemas de conexión con las bases de datos

### 14.3.1. La API no puede acceder a una base de datos

* **Síntoma:** Una consulta devuelve un error de conexión o no consigue recuperar los registros.
* **Posibles causas:**
* La base de datos no está disponible.
* La URL de conexión o el puerto son incorrectos.
* Las credenciales no son válidas.
* El controlador o conector correspondiente no está instalado o configurado.
* La estructura de la base de datos no coincide con la esperada por la aplicación.


* **Procedimiento de resolución:**
1. Identificar qué conector está fallando.
2. Comprobar la configuración de conexión.
3. Verificar que la base de datos esté iniciada y accesible.
4. Revisar las credenciales y los permisos de lectura.
5. Ejecutar una consulta sencilla para comprobar el acceso.
6. Revisar los registros del backend para identificar el error concreto.
*(Las conexiones a Apache Derby, HSQLDB, H2 y Oracle deben comprobarse individualmente, ya que cada sistema puede requerir una configuración o un controlador diferente).*



### 14.3.2. Los datos no aparecen en la base de datos central

* **Síntoma:** La API consigue leer datos de origen, pero estos no aparecen en MySQL/MariaDB o SQLite.
* **Posibles causas:**
* El proceso de inserción no se está ejecutando.
* Los datos se transforman incorrectamente.
* Se produce un error durante la inserción.
* La operación no se confirma mediante una transacción cuando corresponde.
* Se está consultando una base de datos o un fichero SQLite diferente del utilizado por la aplicación.


* **Solución:**
1. Comprobar que la lectura desde el origen devuelve registros.
2. Revisar los datos obtenidos antes de insertarlos.
3. Comprobar que el servicio de persistencia recibe la información.
4. Revisar los errores SQL y el resultado de la operación.
5. Consultar directamente la base de datos de destino.
6. Reiniciar la aplicación y comprobar que los registros siguen disponibles.
*(Para validar el flujo completo, se debe realizar una verificación cruzada de persistencia, comparando los datos leídos, los insertados y los recuperados posteriormente).*



### 14.3.3. Diferencias entre los datos de origen y destino

* **Síntoma:** Algunos registros no coinciden o presentan valores incompletos tras la transferencia.
* **Posibles causas:**
* Diferencias entre los tipos de datos de los sistemas.
* Campos opcionales o valores nulos.
* Errores en la transformación de registros.
* Correspondencia incorrecta entre columnas.
* Diferencias en la estructura de las tablas.


* **Solución:**
Revisar el modelo de datos y las consultas utilizadas en la lectura e inserción. Comprobar que cada campo se asigna a su columna correspondiente y que los valores se convierten correctamente al tipo esperado por el sistema de destino.

---

## 14.4. Problemas de la aplicación Android

### 14.4.1. La aplicación móvil no se conecta con la API

* **Síntoma:** La búsqueda de estudiantes falla, no devuelve resultados o muestra un error de red.
* **Posibles causas:**
* El backend no está iniciado.
* La dirección de la API no es accesible desde el dispositivo.
* El emulador y el servidor utilizan direcciones de red diferentes.
* El dispositivo no tiene conexión con el servidor.
* La configuración de permisos o de tráfico HTTP impide la comunicación.


* **Procedimiento de resolución:**
1. Iniciar el backend y comprobar que funciona.
2. Probar el endpoint desde el navegador o una herramienta de peticiones HTTP.
3. Revisar la URL configurada en la aplicación Android.
4. Si se utiliza un emulador, comprobar la dirección de acceso adecuada al equipo anfitrión.
5. Si se utiliza un dispositivo físico, verificar que ambos equipos pueden comunicarse por la red.
6. Consultar los mensajes de error en Android Studio.
*(En el emulador estándar de Android, la dirección `10.0.2.2` permite acceder al equipo anfitrión desde el emulador. No debe utilizarse automáticamente en un dispositivo físico).*



### 14.4.2. La búsqueda de un estudiante no devuelve resultados

* **Síntoma:** La aplicación funciona, pero no encuentra al estudiante introducido.
* **Posibles causas:**
* El identificador o nombre no coincide con los datos almacenados.
* El endpoint recibe un parámetro diferente al esperado.
* La respuesta de la API tiene una estructura distinta de la que espera el cliente.
* Se está consultando una base de datos sin los registros necesarios.


* **Solución:**
Comprobar el endpoint directamente, verificar el parámetro enviado y revisar la respuesta JSON. Si la API devuelve correctamente los datos, revisar la lógica de búsqueda y el tratamiento de la respuesta en Android.

### 14.4.3. La caché local no muestra los datos esperados

* **Síntoma:** Un estudiante consultado anteriormente no aparece al realizar una búsqueda sin conexión o se muestran datos desactualizados.
* **Posibles causas:**
* El registro no se guardó en SQLite.
* La consulta local utiliza una clave diferente.
* La aplicación no distingue entre una consulta local y una petición remota.
* La base de datos local se ha reiniciado o eliminado.


* **Solución:**
Comprobar que la información se almacena después de una consulta correcta, revisar las claves utilizadas para recuperar los registros y verificar que la aplicación utiliza la caché local cuando corresponde. También debe comprobarse que se conserva el último identificador consultado.

---

## 14.5. Problemas de la aplicación JavaFX

### 14.5.1. La aplicación de escritorio no se inicia

* **Síntoma:** La aplicación JavaFX no se abre o termina con un error.
* **Posibles causas:**
* La versión de Java no es compatible.
* Faltan dependencias.
* La configuración de JavaFX es incorrecta.
* Se está ejecutando un JAR que no contiene todos los componentes necesarios.


* **Solución:**
1. Comprobar la versión de Java instalada.
2. Revisar la configuración del proyecto Maven.
3. Verificar que las dependencias de JavaFX estén correctamente declaradas.
4. Generar nuevamente el paquete de la aplicación.
5. Ejecutar el JAR desde una terminal para obtener información sobre posibles errores.
*(Para distribuir la aplicación se debe comprobar que el artefacto generado corresponde al JAR ejecutable empaquetado con sus dependencias (fat JAR), según la configuración del proyecto).*



### 14.5.2. La aplicación no consigue conectarse a la API

* **Síntoma:** La interfaz se abre, pero las consultas no devuelven datos.
* **Posibles causas:**
* La URL de la API es incorrecta.
* El backend no está disponible.
* La petición HTTP falla.
* La respuesta recibida no se procesa correctamente.


* **Solución:**
Comprobar primero el endpoint desde una herramienta externa. Si funciona, revisar la URL configurada en JavaFX, el código encargado de realizar la petición y el tratamiento de la respuesta.

### 14.5.3. El JAR funciona en un equipo, pero no en otro

* **Síntoma:** La aplicación se ejecuta en el equipo de desarrollo, pero falla en otro ordenador o sistema operativo.
* **Posibles causas:**
* Diferencias en la versión de Java.
* Dependencias ausentes.
* Rutas absolutas específicas de un equipo.
* Configuración incorrecta del empaquetado.


* **Solución:**
Probar el artefacto generado en un entorno distinto al de desarrollo, comprobar sus dependencias y eliminar las rutas que dependan de una ubicación concreta. La exportación debe ajustarse al entorno de ejecución previsto para Windows o Linux.

---

## 14.6. Problemas del cliente Unity

### 14.6.1. Unity no consigue consultar los datos

* **Síntoma:** Al introducir el nombre de un estudiante, no se obtiene la información esperada.
* **Posibles causas:**
* El backend no está iniciado.
* La URL configurada en Unity es incorrecta.
* La petición no se completa.
* El nombre introducido no coincide con los registros.
* La respuesta JSON no se interpreta correctamente.


* **Solución:**
Comprobar la disponibilidad de la API, revisar la URL y verificar que la petición recibe una respuesta válida. Después, revisar la conversión del JSON al modelo de datos utilizado por los scripts de Unity.

### 14.6.2. El Patronus no se representa visualmente

* **Síntoma:** La consulta devuelve información, pero no aparece el prefab correspondiente.
* **Posibles causas:**
* El prefab no está asignado en el Inspector.
* La referencia al recurso es incorrecta.
* El nombre del Patronus no coincide con el utilizado para seleccionar el prefab.
* Se produce un error durante la instanciación.


* **Solución:**
Revisar las referencias de los scripts en el Inspector, comprobar que los prefabs existen y verificar que la lógica de selección utiliza correctamente el dato recibido. También se debe revisar la consola de Unity para detectar excepciones.

### 14.6.3. La interfaz no se adapta correctamente a la resolución

* **Síntoma:** Los elementos de la interfaz aparecen descolocados o fuera de la pantalla al cambiar la resolución.
* **Posibles causas:**
* Los elementos del Canvas utilizan posiciones fijas.
* Los anclajes no están configurados correctamente.
* El escalado de la interfaz no se adapta a la resolución.


* **Solución:**
Revisar los componentes `Rect Transform`, configurar adecuadamente los anclajes y ajustar el `Canvas Scaler`. Probar la interfaz con varias resoluciones y relaciones de aspecto antes de generar el ejecutable.

---

## 14.7. Problemas con Git y el trabajo colaborativo

### 14.7.1. No se puede subir una rama al repositorio remoto

* **Síntoma:** Git indica que la rama actual no tiene una rama remota de seguimiento (*upstream branch*).
* **Causa:** La rama local todavía no está vinculada a una rama remota.
* **Solución:**
Ejecutar:
```bash
git push --set-upstream origin nombre-de-la-rama

```


*(Sustituir `nombre-de-la-rama` por el nombre de la rama que se desea publicar).*

### 14.7.2. Conflictos al integrar cambios

* **Síntoma:** Git informa de conflictos al realizar una fusión o actualizar una rama.
* **Causa:** Dos ramas han modificado las mismas partes de uno o varios archivos.
* **Solución:**
1. Ejecutar `git status` para localizar los archivos afectados.
2. Abrir cada archivo en conflicto.
3. Revisar los cambios de ambas ramas y decidir cómo integrarlos.
4. Eliminar los marcadores de conflicto.
5. Comprobar que el código sigue siendo correcto.
6. Marcar los archivos como resueltos y finalizar la operación:
```bash
git add .
git commit -m "fix: resolver conflictos de integración"

```




*(Este ejemplo corresponde a una operación que requiere un commit de resolución; si se está completando un merge o un rebase, deben seguirse los pasos específicos indicados por Git).*

### 14.7.3. Faltan archivos o aparecen cambios innecesarios

* **Síntoma:** Algunos archivos no aparecen en el repositorio o se detectan archivos generados que no deberían versionarse.
* **Posibles causas:**
* El `.gitignore` no está correctamente configurado.
* Los archivos no se han añadido al control de versiones.
* Se han generado dependencias o artefactos que no deben almacenarse en Git.


* **Solución:**
Revisar `git status`, comprobar las reglas del `.gitignore` y verificar que los archivos necesarios para reproducir el proyecto sí están versionados. No deben incluirse credenciales, secretos ni dependencias generadas innecesarias.

---

## 14.8. Procedimiento general de diagnóstico

Ante una incidencia que no esté recogida en los apartados anteriores, se recomienda seguir el mismo orden de diagnóstico para evitar cambios innecesarios:

1. **Reproducir el error:** Identificar la acción que provoca el fallo y registrar el mensaje exacto.
2. **Localizar el componente afectado:** Determinar si el problema está en el cliente, la API, el acceso a datos o la persistencia.
3. **Comprobar las dependencias:** Verificar que los servicios necesarios están iniciados y configurados correctamente.
4. **Consultar los registros:** Revisar la consola del backend, Android Studio, JavaFX o Unity, según corresponda.
5. **Aislar la causa:** Probar cada parte de la comunicación de forma independiente.
6. **Aplicar una corrección controlada:** Modificar únicamente la configuración o el código relacionado con el fallo.
7. **Realizar pruebas de regresión:** Comprobar que la corrección no ha afectado a otras funcionalidades.
8. **Documentar la incidencia:** Registrar el problema, su causa, la solución y las pruebas realizadas.

---

## 14.9. Prevención de incidencias

Para reducir la aparición de errores y facilitar el mantenimiento del sistema, se establecen las siguientes recomendaciones:

* Mantener actualizados los archivos de configuración y dependencias del proyecto.
* Utilizar un entorno virtual para aislar las dependencias de Python.
* Mantener separadas las responsabilidades de la API, los servicios, el acceso a datos y la persistencia.
* Validar las entradas antes de ejecutar operaciones sobre la base de datos.
* Registrar los errores relevantes sin exponer credenciales ni información sensible.
* Comprobar el funcionamiento de los endpoints antes de probar los clientes.
* Probar los clientes en sus entornos de ejecución previstos.
* Realizar commits frecuentes, atómicos y descriptivos.
* Verificar la persistencia de los datos y el comportamiento del sistema después de reiniciar los servicios.

---

## 14.10. Conclusión

La resolución sistemática de problemas permite mantener la estabilidad del proyecto ETHAZI Reto 01 y facilita la identificación de errores en cualquiera de sus componentes.

El uso de procedimientos de diagnóstico, registros de ejecución y pruebas de funcionamiento contribuye a que el equipo pueda mantener el sistema, justificar las decisiones técnicas y comprobar que el flujo de datos funciona correctamente desde los conectores de origen hasta las aplicaciones cliente.

Las incidencias y soluciones definitivas deberán actualizarse conforme se detecten y resuelvan problemas durante las pruebas y el mantenimiento del proyecto.