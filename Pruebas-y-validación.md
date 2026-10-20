# 11. Pruebas y validación

## 11.1. Objetivo

El objetivo de las pruebas y la validación es comprobar que el sistema desarrollado para el Reto 01 cumple los requisitos funcionales y técnicos establecidos en el pliego del proyecto.

La validación se centra en verificar el funcionamiento del backend, la comunicación con los distintos sistemas gestores de bases de datos, la persistencia de la información y la integración de las aplicaciones cliente.

Además, se comprueba que la arquitectura está correctamente organizada por capas, que los servicios reutilizan la lógica de negocio y que el sistema gestiona adecuadamente los errores y las entradas inválidas.

Las pruebas deben permitir identificar posibles fallos, comprobar la consistencia de los datos y aportar evidencias que demuestren el comportamiento real de la solución.

## 11.2. Alcance de las pruebas

Las pruebas se organizan en los siguientes ámbitos:

- **Backend y API:** comprobación de los endpoints, las respuestas HTTP, las validaciones y el estado del servicio.
- **Conectores de bases de datos:** verificación de la conectividad y las operaciones de lectura en los sistemas de origen.
- **Persistencia central:** comprobación de la inserción, consulta y conservación de los datos.
- **Integración de datos:** validación del flujo desde la lectura en origen hasta la consulta de la información almacenada.
- **Aplicación de escritorio JavaFX:** comprobación de las consultas y las operaciones CRUD implementadas.
- **Aplicación móvil Android:** validación de las consultas de estudiantes, la caché local SQLite y el comportamiento ante la falta de conexión.
- **Cliente Unity:** comprobación de las consultas por nombre, la representación del Patronus y la gestión de errores.
- **Arquitectura y reutilización:** revisión de la separación por capas y de la reutilización de los servicios.
- **Trazabilidad y configuración:** comprobación de los registros relevantes, la configuración del entorno y la reproducibilidad de la instalación.

## 11.3. Metodología de validación

Para validar el sistema se definen casos de prueba con un objetivo concreto, unas condiciones previas, unos pasos de ejecución y un resultado esperado.

Cada prueba debe ejecutarse en un entorno configurado de forma adecuada. El resultado observado se compara con el resultado esperado para determinar si el comportamiento es correcto.

Se distinguen tres estados:

- **Correcta:** el resultado observado coincide con el resultado esperado.
- **Incorrecta:** se produce un comportamiento distinto al esperado.
- **Pendiente:** la prueba todavía no se ha ejecutado o no dispone de evidencias suficientes.

Cuando se detecta un fallo, se registra el problema, se analiza su causa, se aplica la corrección correspondiente y se repite la prueba para verificar que la solución funciona.

## 11.4. Pruebas del backend y de la API

Las pruebas del backend permiten comprobar que la API está operativa, que los endpoints responden correctamente y que las peticiones inválidas se gestionan de forma controlada.

| ID     | Prueba                                                               | Resultado esperado                                                                   |
| ------ | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| API-01 | Consultar el endpoint de diagnóstico                                 | El backend responde indicando que está operativo e incluye el identificador R01.     |
| API-02 | Consultar datos mediante un endpoint válido                          | La API devuelve los datos solicitados con el formato esperado.                       |
| API-03 | Enviar una petición con datos incompletos o inválidos                | La API rechaza o gestiona la petición de acuerdo con las validaciones implementadas. |
| API-04 | Consultar un recurso inexistente                                     | La API devuelve una respuesta controlada y adecuada al caso.                         |
| API-05 | Realizar una petición cuando un servicio de datos no está disponible | El sistema gestiona el fallo sin provocar un error no controlado.                    |

**Evidencias:** capturas de las peticiones y respuestas, códigos HTTP obtenidos y registros del backend cuando sean relevantes.

## 11.5. Pruebas de conectividad con las bases de datos

Se comprueba que el sistema puede acceder a los conectores de origen definidos en el proyecto y realizar operaciones de lectura.

| ID    | Sistema      | Comprobación                             |
| ----- | ------------ | ---------------------------------------- |
| DB-01 | Apache Derby | Verificar la conexión y consultar datos. |
| DB-02 | HSQLDB       | Verificar la conexión y consultar datos. |
| DB-03 | H2           | Verificar la conexión y consultar datos. |
| DB-04 | Oracle       | Verificar la conexión y consultar datos. |

Para cada conector se debe registrar si la conexión se establece correctamente, si la consulta devuelve los datos esperados y qué errores se producen en caso de fallo.

La prueba se considera correcta cuando el sistema puede acceder a la base de datos configurada y obtener la información esperada sin errores.

## 11.6. Pruebas de persistencia central

El objetivo de estas pruebas es comprobar que los datos procedentes de los conectores pueden almacenarse en los sistemas centrales y consultarse posteriormente.

| ID     | Prueba                                              | Resultado esperado                                                   |
| ------ | --------------------------------------------------- | -------------------------------------------------------------------- |
| PER-01 | Insertar datos en MySQL/MariaDB                     | Los registros se almacenan correctamente.                            |
| PER-02 | Insertar datos en SQLite                            | Los registros se almacenan correctamente.                            |
| PER-03 | Consultar registros después de insertarlos          | Los datos recuperados coinciden con los insertados.                  |
| PER-04 | Reiniciar los servicios o procesos correspondientes | Los datos persisten después del reinicio.                            |
| PER-05 | Comparar los datos de origen con los almacenados    | Los registros mantienen la correspondencia y consistencia esperadas. |

Las pruebas deben ejecutarse con datos identificables que permitan comparar los registros originales con los almacenados.

En las pruebas de reinicio se debe distinguir entre reiniciar el backend, reiniciar los servicios de base de datos y recrear los contenedores, cuando corresponda. La comprobación debe adaptarse a la configuración real de persistencia del proyecto.

## 11.7. Pruebas del flujo completo de datos

Estas pruebas verifican que la información atraviesa correctamente las distintas capas del sistema.

El flujo que se debe comprobar es:

1. Lectura de los datos desde una base de datos de origen.
2. Tratamiento o transformación de la información, cuando corresponda.
3. Inserción de los datos en el sistema central.
4. Consulta de los registros almacenados.
5. Comparación de los resultados para verificar su consistencia.

| ID     | Prueba                                  | Resultado esperado                                                       |
| ------ | --------------------------------------- | ------------------------------------------------------------------------ |
| FLU-01 | Leer datos de un conector de origen     | Se recuperan los registros esperados.                                    |
| FLU-02 | Transferir los datos al sistema central | Los datos se insertan correctamente.                                     |
| FLU-03 | Consultar los datos integrados          | Se recupera la información almacenada.                                   |
| FLU-04 | Comparar los datos de origen y destino  | No aparecen diferencias inesperadas en los campos que deben conservarse. |

Estas pruebas permiten verificar que los componentes funcionan de forma integrada y no únicamente de manera aislada.

## 11.8. Pruebas de la aplicación JavaFX

Se comprueba que el cliente de escritorio permite acceder a las operaciones disponibles a través del sistema y presenta correctamente los resultados.

| ID     | Prueba                                                 | Resultado esperado                                                           |
| ------ | ------------------------------------------------------ | ---------------------------------------------------------------------------- |
| JFX-01 | Iniciar la aplicación                                  | La interfaz se abre correctamente.                                           |
| JFX-02 | Consultar información de una base de datos             | Se muestran los datos obtenidos.                                             |
| JFX-03 | Ejecutar una operación de creación                     | El registro se crea correctamente, cuando la operación está implementada.    |
| JFX-04 | Ejecutar una operación de modificación                 | Los cambios se aplican correctamente, cuando la operación está implementada. |
| JFX-05 | Ejecutar una operación de eliminación                  | El registro se elimina correctamente, cuando la operación está implementada. |
| JFX-06 | Gestionar un error de conexión o una consulta inválida | Se informa del problema de forma comprensible.                               |

También se debe comprobar que la aplicación puede empaquetarse y ejecutarse en los sistemas operativos previstos, utilizando la exportación correspondiente.

## 11.9. Pruebas de la aplicación móvil Android

Las pruebas de Android se centran en la consulta de información, el almacenamiento local y el comportamiento ante problemas de conectividad.

| ID     | Prueba                                                     | Resultado esperado                                                                                     |
| ------ | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| AND-01 | Consultar un estudiante existente                          | Se muestran los datos correspondientes.                                                                |
| AND-02 | Consultar un identificador inexistente                     | La aplicación informa de que no se encuentra el registro.                                              |
| AND-03 | Consultar un dato previamente almacenado en caché          | La aplicación recupera la información local disponible.                                                |
| AND-04 | Consultar un dato sin conexión a Internet                  | Se utiliza la caché cuando existe información local válida.                                            |
| AND-05 | Consultar un dato no disponible en la caché y sin conexión | Se informa de que no es posible obtener los datos.                                                     |
| AND-06 | Consultar nuevamente un estudiante                         | Se comprueba que se recuerda el último identificador consultado, según el comportamiento implementado. |

Se debe comprobar que el almacenamiento local utiliza la base de datos SQLite de la aplicación y que los errores de red se muestran mediante mensajes comprensibles.

## 11.10. Pruebas del cliente Unity

Las pruebas de Unity verifican la consulta de estudiantes y la representación visual de la información obtenida.

| ID     | Prueba                                          | Resultado esperado                                                     |
| ------ | ----------------------------------------------- | ---------------------------------------------------------------------- |
| UNI-01 | Iniciar la aplicación                           | La escena y la interfaz se muestran correctamente.                     |
| UNI-02 | Introducir el nombre de un estudiante existente | Se realiza la consulta y se obtiene la información esperada.           |
| UNI-03 | Consultar un estudiante con Patronus asociado   | Se representa el Patronus correspondiente mediante el prefab previsto. |
| UNI-04 | Introducir un nombre vacío o inválido           | Se muestra un mensaje claro indicando el problema.                     |
| UNI-05 | Consultar un estudiante inexistente             | Se informa de que no se han encontrado resultados.                     |
| UNI-06 | Ejecutar la aplicación sin acceso al backend    | Se informa del error de conexión o configuración de forma controlada.  |

Las pruebas deben realizarse en la versión ejecutable destinada a la demostración, no únicamente desde el editor de Unity.

## 11.11. Pruebas de arquitectura y reutilización

Se revisa la organización interna del proyecto para comprobar que las responsabilidades están separadas y que la lógica común se implementa de manera reutilizable.

Se verifican los siguientes aspectos:

- Separación entre cliente, API, servicios, acceso a datos y persistencia.
- Centralización de la lógica de conexión y consulta en los componentes correspondientes.
- Reutilización de las operaciones comunes entre distintos conectores cuando proceda.
- Gestión de las diferencias entre bases de datos mediante configuración, parámetros o adaptadores.
- Ausencia de duplicaciones innecesarias de lógica.
- Organización modular del código y utilización adecuada de las dependencias.

La validación se realiza mediante la revisión del código fuente y de la estructura de carpetas del proyecto.

## 11.12. Pruebas de errores y consistencia de datos

Se comprueba que el sistema mantiene un comportamiento controlado ante situaciones anómalas y que la información conserva la coherencia esperada.

Los casos de validación incluyen:

- Datos de entrada incompletos o con un formato incorrecto.
- Consultas que no devuelven resultados.
- Errores de conexión con las bases de datos.
- Fallos de comunicación entre los clientes y el backend.
- Intentos de insertar información que no cumple las validaciones definidas.
- Diferencias entre los datos leídos y los almacenados.
- Errores durante las operaciones de lectura o escritura.

El resultado esperado es que los errores se gestionen de forma controlada, se comuniquen adecuadamente y no provoquen inconsistencias evitables en la información.

## 11.13. Pruebas de instalación y ejecución

Estas pruebas permiten comprobar que el proyecto puede prepararse y ejecutarse siguiendo las instrucciones de la documentación.

Se verifica que:

- El entorno virtual de Python puede crearse y configurarse.
- Las dependencias pueden instalarse a partir de los ficheros de requisitos.
- Las variables de entorno y las conexiones pueden configurarse sin introducir credenciales en el repositorio.
- El backend puede iniciarse con los comandos documentados.
- Las bases de datos y los servicios necesarios están disponibles.
- Las aplicaciones cliente pueden ejecutarse siguiendo sus respectivos manuales.
- Los artefactos de distribución se generan y funcionan según los requisitos correspondientes.

La prueba se considera correcta cuando otra persona puede reproducir el procedimiento siguiendo las instrucciones, sin depender de configuraciones locales no documentadas.

## 11.14. Registro de resultados y evidencias

Para garantizar la trazabilidad de la validación, los resultados deben registrarse de forma ordenada.

Se recomienda utilizar una tabla de seguimiento como la siguiente:

| ID     | Fecha   | Estado                          | Evidencia          | Observaciones   |
| ------ | ------- | ------------------------------- | ------------------ | --------------- |
| API-01 | [Fecha] | [Pendiente/Correcta/Incorrecta] | [Enlace o captura] | [Observaciones] |
| DB-01  | [Fecha] | [Pendiente/Correcta/Incorrecta] | [Enlace o captura] | [Observaciones] |
| PER-04 | [Fecha] | [Pendiente/Correcta/Incorrecta] | [Enlace o captura] | [Observaciones] |
| FLU-01 | [Fecha] | [Pendiente/Correcta/Incorrecta] | [Enlace o captura] | [Observaciones] |
| JFX-01 | [Fecha] | [Pendiente/Correcta/Incorrecta] | [Enlace o captura] | [Observaciones] |
| AND-01 | [Fecha] | [Pendiente/Correcta/Incorrecta] | [Enlace o captura] | [Observaciones] |
| UNI-01 | [Fecha] | [Pendiente/Correcta/Incorrecta] | [Enlace o captura] | [Observaciones] |

Las evidencias pueden incluir capturas de pantalla, peticiones y respuestas de la API, registros de ejecución, consultas SQL, resultados de las aplicaciones y referencias a los cambios del repositorio.

No deben incluirse contraseñas, tokens ni otros datos sensibles.

## 11.15. Criterios de aceptación

El sistema se considerará validado cuando se hayan ejecutado las pruebas correspondientes y se disponga de evidencias suficientes para comprobar el cumplimiento de los requisitos aplicables.

Los criterios principales son:

- La API funciona y permite comprobar el estado del backend.
- Los conectores previstos permiten realizar las operaciones de lectura requeridas.
- Los datos se integran correctamente en los sistemas centrales.
- La información persiste después de los reinicios contemplados en las pruebas.
- Los clientes funcionan conforme a las funcionalidades implementadas y a los requisitos del pliego.
- La arquitectura presenta una separación clara de responsabilidades.
- Los datos inválidos y los errores de conexión se gestionan de forma controlada.
- La instalación y la ejecución pueden reproducirse mediante la documentación.
- Los resultados y las incidencias quedan registrados.

La aceptación técnica debe basarse en los resultados reales de las pruebas, no únicamente en la existencia del código o en una demostración visual de las aplicaciones.

## 11.16. Conclusión

Las pruebas y la validación permiten evaluar el funcionamiento del sistema completo y comprobar la integración entre el backend, las bases de datos y las aplicaciones cliente.

La ejecución sistemática de los casos definidos ayuda a detectar errores, verificar la persistencia de la información y comprobar la coherencia de los datos durante todo el proceso de integración.

Los resultados finales, junto con las evidencias registradas, permiten determinar el grado de cumplimiento de los requisitos del Reto 01 e identificar los aspectos que requieren corrección o mejora.
