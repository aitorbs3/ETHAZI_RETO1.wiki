# 13. Decisiones Técnicas

## 13.1. Introducción

Durante el desarrollo de ETHAZI_RETO1 se han tomado diferentes decisiones técnicas para construir un sistema capaz de integrar varias bases de datos, centralizar el acceso a la información y permitir su consulta desde diferentes aplicaciones cliente.

El objetivo principal ha sido desarrollar una arquitectura modular, mantenible y reutilizable, que permita separar las responsabilidades de cada componente y facilitar su evolución futura.

Las decisiones técnicas se han orientado a cumplir los requisitos establecidos en el pliego del reto, especialmente en lo relativo a la interoperabilidad entre bases de datos, la persistencia, la separación por capas, la reutilización de servicios y la integración de los distintos clientes.

---

## 13.2. Arquitectura del sistema

### 13.2.1. Separación del sistema por capas

* **Decisión adoptada:** Organizar la solución mediante componentes con responsabilidades diferenciadas: aplicaciones cliente, API, servicios y acceso a datos, y sistemas de persistencia.
* **Motivo:** Esta separación reduce el acoplamiento entre componentes y facilita el mantenimiento, las pruebas y la localización de errores. También permite modificar una parte del sistema sin tener que rehacer toda la aplicación.
* **Alternativa considerada:** Desarrollar la lógica de acceso a datos directamente dentro de los clientes o concentrar todas las operaciones en un único componente.
* **Justificación:** La arquitectura por capas permite centralizar la lógica de negocio y evitar que cada cliente tenga que implementar sus propias conexiones a las bases de datos.

### 13.2.2. Desarrollo del backend en Python

* **Decisión adoptada:** Utilizar Python para implementar el backend y centralizar la lógica de conexión, consulta y tratamiento de datos.
* **Motivo:** El pliego exige que la lógica de acceso a datos y la API estén desarrolladas en Python. Además, este enfoque permite reutilizar las operaciones desde diferentes aplicaciones cliente.
* **Alternativa considerada:** Implementar el acceso a las bases de datos de forma independiente en cada aplicación.
* **Justificación:** Centralizar las operaciones en el backend evita duplicar lógica y proporciona un punto común para aplicar validaciones, gestionar errores y mantener la coherencia de los datos.

### 13.2.3. Uso de FastAPI para la API REST

* **Decisión adoptada:** Utilizar FastAPI para exponer las operaciones del backend mediante endpoints HTTP.
* **Motivo:** Permite definir endpoints estructurados, validar los datos recibidos y facilitar la comunicación con los clientes de escritorio, móvil y Unity.
* **Alternativa considerada:** Implementar un servidor HTTP manualmente o utilizar otro framework web de Python.
* **Justificación:** FastAPI facilita la organización de la API y la documentación de sus operaciones, lo que simplifica las pruebas y la integración entre componentes.

---

## 13.3. Acceso a múltiples bases de datos

### 13.3.1. Compatibilidad con diferentes motores

* **Decisión adoptada:** Estructurar el acceso a datos para trabajar con diferentes motores relacionales, de acuerdo con los requisitos del reto: Apache Derby, HSQLDB, H2 y Oracle.
* **Motivo:** El sistema debe poder consultar información procedente de bases de datos heterogéneas.
* **Alternativa considerada:** Desarrollar una solución específica para un único motor de base de datos.
* **Justificación:** Una arquitectura que permita seleccionar y configurar los conectores facilita la incorporación de nuevas fuentes de información y reduce la dependencia de un motor concreto. La configuración de cada conexión debe mantenerse separada de la lógica de consulta, de forma que las diferencias entre motores no obliguen a duplicar todas las operaciones.

### 13.3.2. Centralización de la persistencia

* **Decisión adoptada:** Contemplar un sistema central de persistencia que permita almacenar los datos obtenidos de las bases de origen y consultarlos posteriormente. El pliego establece MySQL o MariaDB y SQLite como sistemas de almacenamiento central.
* **Motivo:** Centralizar la información permite unificar los datos procedentes de distintas fuentes y facilitar su consulta desde los diferentes clientes.
* **Alternativa considerada:** Consultar exclusivamente las bases de origen en cada petición, sin almacenar los resultados en un sistema central.
* **Justificación:** La persistencia central facilita la disponibilidad de la información, reduce la dependencia de las fuentes originales y permite comprobar que los datos siguen disponibles después de reiniciar los servicios. Para comprobar este comportamiento se debe realizar una verificación cruzada de persistencia, comparando los datos obtenidos de las fuentes con los almacenados y consultados posteriormente en el sistema central. La configuración final debe documentar qué motores se han implementado realmente, cuáles están pendientes y cómo se distribuyen las responsabilidades de persistencia entre ellos.

---

## 13.4. Reutilización de servicios

### 13.4.1. Centralización de las operaciones comunes

* **Decisión adoptada:** Implementar las operaciones comunes mediante servicios reutilizables, evitando repetir la misma lógica para cada conector o endpoint.
* **Motivo:** El sistema debe permitir que una misma operación funcional trabaje con diferentes fuentes o destinos de datos.
* **Alternativa considerada:** Crear una implementación independiente de cada operación para cada base de datos.
* **Justificación:** La reutilización reduce la duplicación de código, simplifica el mantenimiento y facilita la corrección de errores. Las particularidades de cada motor se deben resolver mediante configuración, parámetros o adaptadores específicos.

### 13.4.2. Separación entre API y acceso a datos

* **Decisión adoptada:** Mantener diferenciadas las funciones de los endpoints y las operaciones de acceso a las bases de datos.
* **Motivo:** Los endpoints deben gestionar la comunicación HTTP, mientras que los servicios y la capa de datos se encargan de ejecutar las operaciones correspondientes.
* **Alternativa considerada:** Incluir consultas SQL y lógica de conexión directamente en cada endpoint.
* **Justificación:** Separar estas responsabilidades permite reutilizar las operaciones desde distintos endpoints, simplifica las pruebas y mejora la legibilidad del código.

---

## 13.5. Decisiones relativas a las aplicaciones cliente

### 13.5.1. Aplicación de escritorio con JavaFX

* **Decisión adoptada:** Desarrollar una aplicación de escritorio con JavaFX para consultar y gestionar los datos mediante una interfaz gráfica.
* **Motivo:** El pliego requiere un cliente de escritorio que permita consultar los datos y realizar operaciones CRUD sobre las bases disponibles.
* **Alternativa considerada:** Utilizar una interfaz de consola o desarrollar toda la interacción exclusivamente mediante la API.
* **Justificación:** JavaFX permite ofrecer una interfaz gráfica para realizar las operaciones de consulta, creación, modificación y eliminación, manteniendo la interacción separada de la lógica del backend. La aplicación debe poder distribuirse para Windows y Linux, adaptando el proceso de exportación al sistema operativo cuando corresponda. El entregable previsto es un JAR ejecutable de tipo fat JAR, con las dependencias necesarias empaquetadas.

### 13.5.2. Aplicación móvil Android

* **Decisión adoptada:** Desarrollar un cliente móvil que permita consultar la información de los estudiantes y conservar datos consultados localmente.
* **Motivo:** La aplicación debe facilitar el acceso a la información desde un dispositivo móvil y mantener una experiencia de uso adecuada incluso cuando no exista conexión.
* **Alternativa considerada:** Depender exclusivamente de las consultas remotas al backend para mostrar la información.
* **Justificación:** Una caché local permite recuperar datos previamente consultados sin tener que realizar una petición de red en cada acceso. También mejora la respuesta de la interfaz cuando la conexión es lenta o no está disponible. La aplicación debe recordar el último identificador consultado y gestionar los errores de conexión, las búsquedas sin resultados y los identificadores inválidos.

### 13.5.3. Cliente interactivo con Unity

* **Decisión adoptada:** Utilizar Unity para desarrollar un cliente que permita buscar un estudiante y representar visualmente su Patronus.
* **Motivo:** El reto exige una representación interactiva de la información asociada a los estudiantes.
* **Alternativa considerada:** Mostrar únicamente los datos en forma de texto dentro de una interfaz convencional.
* **Justificación:** Unity permite incorporar una representación visual mediante prefabs y separar la interfaz de usuario, la gestión de datos y la representación gráfica. El proyecto debe poder ejecutarse durante la demostración sin modificar el código y debe proporcionar mensajes comprensibles cuando se produzcan errores de entrada, consulta o configuración.

---

## 13.6. Configuración y gestión del entorno

### 13.6.1. Separación de la configuración

* **Decisión adoptada:** Mantener los parámetros de conexión y la configuración del sistema fuera de la lógica principal de las operaciones.
* **Motivo:** Las conexiones pueden variar según el entorno de ejecución y la base de datos utilizada.
* **Alternativa considerada:** Escribir directamente las rutas, credenciales y parámetros de conexión dentro del código.
* **Justificación:** Externalizar la configuración facilita la adaptación entre entornos, evita modificar la lógica para cambiar una conexión y mejora la seguridad al gestionar información sensible. Las credenciales y secretos no deben almacenarse en el repositorio. Los ficheros de configuración que contengan información sensible deben excluirse del control de versiones.

### 13.6.2. Uso de un entorno virtual de Python

* **Decisión adoptada:** Utilizar un entorno virtual para gestionar las dependencias del backend de forma aislada.
* **Motivo:** El proyecto necesita librerías específicas para la API y la conexión con las bases de datos.
* **Alternativa considerada:** Instalar todas las dependencias directamente en el Python global del sistema.
* **Justificación:** El entorno virtual reduce los conflictos entre versiones de librerías y permite reproducir el entorno de desarrollo mediante el fichero `requirements.txt`.

### 13.6.3. Estructuración modular del proyecto

* **Decisión adoptada:** Organizar el código en módulos y directorios según las responsabilidades de cada componente.
* **Motivo:** El sistema integra diferentes tecnologías y clientes, por lo que una estructura clara resulta necesaria para facilitar su mantenimiento.
* **Alternativa considerada:** Agrupar todos los ficheros en una única estructura sin separación funcional.
* **Justificación:** La modularidad permite localizar rápidamente la implementación de cada funcionalidad y facilita que diferentes integrantes trabajen en tareas distintas.

---

## 13.7. Validación, errores y diagnóstico

### 13.7.1. Validación de las entradas

* **Decisión adoptada:** Validar los datos recibidos antes de ejecutar las operaciones correspondientes.
* **Motivo:** Las peticiones pueden contener identificadores inexistentes, datos incompletos o valores que no cumplen el formato esperado.
* **Alternativa considerada:** Confiar en que todos los clientes envíen datos correctos.
* **Justificación:** Las validaciones en el backend permiten proteger la integridad de las operaciones independientemente del cliente que realice la petición.

### 13.7.2. Gestión de errores

* **Decisión adoptada:** Proporcionar respuestas y mensajes que permitan identificar los errores de conexión, las consultas sin resultados y las entradas incorrectas.
* **Motivo:** El usuario debe poder distinguir entre una consulta válida sin resultados y un fallo técnico.
* **Alternativa considerada:** Devolver mensajes genéricos o permitir que los errores internos se propaguen sin tratamiento.
* **Justificación:** Una gestión de errores adecuada facilita las pruebas, mejora la experiencia de uso y reduce el tiempo necesario para localizar problemas.

### 13.7.3. Endpoint de diagnóstico y registros

* **Decisión adoptada:** Disponer de un mecanismo de comprobación del estado del backend y registrar las operaciones relevantes.
* **Motivo:** El pliego exige un endpoint básico de diagnóstico cuya respuesta incluya el identificador del reto `R01`, además de mecanismos mínimos de trazabilidad.
* **Alternativa considerada:** Comprobar el funcionamiento del sistema únicamente mediante consultas funcionales.
* **Justificación:** Un endpoint de estado permite verificar rápidamente que el backend responde, mientras que los registros facilitan el seguimiento de las operaciones y el análisis de errores.

---

## 13.8. Control de versiones y trabajo colaborativo

* **Decisión adoptada:** Utilizar Git como herramienta de control de versiones del proyecto.
* **Motivo:** El desarrollo requiere coordinar el trabajo de varios integrantes, mantener un historial de cambios y poder identificar la evolución de cada componente.
* **Alternativa considerada:** Compartir únicamente una copia final del proyecto sin conservar un historial estructurado.
* **Justificación:** Git permite trabajar mediante ramas, integrar funcionalidades y revisar los cambios realizados. Los commits deben ser frecuentes, atómicos y descriptivos, y cada integrante debe utilizar su identidad correcta. Asimismo, el repositorio debe disponer de un `.gitignore` adecuado para excluir dependencias generadas, compilaciones, entornos virtuales y archivos locales que no deban compartirse. El historial debe reflejar la evolución real del desarrollo y permitir justificar las decisiones técnicas adoptadas.

---

## 13.9. Cambios de decisiones técnicas durante el desarrollo

El pliego exige documentar al menos una decisión que haya cambiado durante el desarrollo, indicando la alternativa inicial, la solución adoptada y la evidencia disponible en el historial del repositorio. Este apartado debe completarse con los cambios reales del proyecto, evitando atribuir al equipo decisiones que no estén respaldadas por el código o por el historial de Git.

| Elemento | Información que debe documentarse |
| --- | --- |
| **Decisión inicial** | Cómo se había planteado resolver la funcionalidad al comienzo. |
| **Problema detectado** | Qué limitación, error o necesidad motivó el cambio. |
| **Solución adoptada** | Qué modificación se realizó finalmente y por qué. |
| **Evidencia** | Commits, diferencias de código o archivos que demuestren el cambio. |
| **Resultado** | Qué mejora se consiguió y cómo se comprobó. |

Para completar este apartado, se recomienda revisar los commits relacionados con la configuración del backend, las conexiones a las bases de datos, la comunicación con los clientes y la gestión de dependencias. No se debe considerar demostrado un cambio técnico únicamente porque exista una implementación final diferente de la inicialmente prevista: es necesario identificar la evidencia que permita reconstruir la evolución.

---

## 13.10. Criterios de validación de las decisiones

Las decisiones anteriores deben verificarse mediante pruebas funcionales y técnicas que permitan comprobar su eficacia.

| Aspecto | Comprobación |
| --- | --- |
| **Arquitectura** | Identificar la separación entre clientes, API, servicios, acceso a datos y persistencia. |
| **Conectores** | Ejecutar consultas sobre los motores realmente implementados. |
| **Persistencia** | Comprobar que los datos almacenados siguen disponibles después de reiniciar los servicios. |
| **Reutilización** | Localizar los servicios comunes y comprobar que admiten la configuración correspondiente. |
| **API** | Verificar los endpoints, las respuestas y el diagnóstico R01. |
| **Aplicaciones cliente** | Probar las funcionalidades de JavaFX, Android y Unity. |
| **Validación** | Probar entradas correctas, datos incompletos e identificadores inexistentes. |
| **Configuración** | Comprobar la reproducción del entorno mediante los ficheros correspondientes. |
| **Control de versiones** | Revisar ramas, commits, `.gitignore` e identidades de los integrantes. |
| **Documentación** | Contrastar las explicaciones con el código y los diagramas UML. |

---

## 13.11. Conclusión

Las decisiones técnicas del proyecto responden a la necesidad de construir un sistema interoperable, modular y mantenible que integre distintas bases de datos y permita consultar la información desde varias aplicaciones cliente.

La elección de un backend centralizado en Python, la separación por capas, la reutilización de servicios, la gestión de la configuración y la incorporación de mecanismos de validación y diagnóstico constituyen los principales criterios de diseño de la solución.

La documentación técnica debe mantenerse alineada con la implementación real. Por ello, las tecnologías efectivamente utilizadas, los motores conectados, las operaciones disponibles y los cambios realizados durante el desarrollo deben contrastarse con el código fuente y el historial del repositorio antes de dar por completada esta documentación.