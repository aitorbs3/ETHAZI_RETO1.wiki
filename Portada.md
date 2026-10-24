# ETHAZI Reto 01 — Sistema de Interconexión de Datos

Bienvenido/a a la documentación del proyecto ETHAZI Reto 01.

ETHAZI_RETO1 integra cuatro bases de datos históricas (Derby, H2, HSQLDB y Oracle) y ofrece sus datos a través de un backend Python/FastAPI. SQLite conserva los datos locales y la cola de operaciones pendientes; MariaDB actúa como base central para las escrituras sincronizadas.

La entrega incluye tres clientes: JavaFX para consultar y gestionar los registros nuevos de Hogwarths, Android para consultar estudiantes con caché local, y Unity para buscar un estudiante por nombre y representar su Patronus. Los servicios del backend y las bases de datos se inician con Docker Compose.

---

## 📌 1. Sobre el proyecto

El sistema separa la presentación de los clientes, los endpoints HTTP, la lógica de negocio y los conectores de datos. Los conectores históricos se consultan en modo lectura; las altas, modificaciones y eliminaciones están limitadas a los registros de Hogwarths. Los cambios se guardan primero en SQLite y se intenta aplicarlos en MariaDB; las operaciones que no pueden sincronizarse quedan en cola para reintentarse.

### Objetivos principales

- Integrar múltiples bases de datos de origen en un sistema común.
- Centralizar la lógica de acceso y tratamiento de datos en el backend.
- Exponer las operaciones mediante una API REST.
- Almacenar y consultar información desde sistemas de persistencia centralizados.
- Proporcionar aplicaciones cliente para diferentes entornos.
- Garantizar la validación, coherencia y trazabilidad de los datos.
- Facilitar la instalación, ejecución, mantenimiento y comprensión del sistema.

---

## 🏗️ 2. Arquitectura del sistema

La solución se organiza en varias capas que colaboran para ofrecer un flujo de datos completo y coherente:

1. **Fuentes históricas:** Derby, H2, HSQLDB y Oracle; se consultan desde sus endpoints de conectores.
2. **Backend FastAPI:** valida las solicitudes y coordina servicios y repositorios.
3. **Persistencia local y central:** SQLite conserva los datos locales y la cola de sincronización; MariaDB recibe las operaciones pendientes.
4. **Clientes:** JavaFX, Android y Unity consumen la API desde sus interfaces.

### Flujo general de datos

Fuentes históricas → conectores de solo lectura → servicios y API → SQLite / MariaDB → clientes

JavaFX aplica el filtro por casa en la propia interfaz; no existe un filtro `casa` en `GET /students`. La sincronización de cambios tampoco tiene un endpoint manual: se intenta desde el servicio al guardar cambios y al iniciar el backend.

---

## 💻 3. Aplicaciones del proyecto

El sistema dispone de diferentes aplicaciones para acceder a la información y demostrar las funcionalidades desarrolladas.

### Aplicación de escritorio — JavaFX

Cliente de escritorio que consulta los estudiantes a través de la API y ofrece una búsqueda por nombre y un filtro local por casa.

- Permite crear, modificar y eliminar únicamente estudiantes nuevos de Hogwarths; las casas históricas son de solo lectura.
- El JAR distribuido está preparado para Windows de 64 bits y requiere Java 21.
- La dirección de la API está fijada a `http://127.0.0.1:8000`; el cliente debe ejecutarse en el mismo equipo que el backend.

### Aplicación móvil — Android

Aplicación orientada a la consulta de estudiantes mediante su UUID o nombre.

- Consulta de datos a través de la API.
- Almacenamiento local de datos mediante SQLite.
- Recuperación desde caché de consultas previamente realizadas.
- Recuerdo del último identificador consultado.
- Gestión de errores de conexión e identificadores inexistentes.

### Cliente interactivo — Unity

Aplicación interactiva que permite consultar información de estudiantes y representar visualmente su Patronus.

- Búsqueda mediante el nombre del estudiante.
- Representación visual mediante prefabs.
- Mensajes informativos ante consultas correctas o errores.
- El ejecutable incluido es para Windows de 64 bits.
- La dirección de la API está fijada a `http://127.0.0.1:8000`; debe ejecutarse en el mismo equipo que el backend.

---

## 🛠️ 4. Tecnologías utilizadas

| Tecnología          | Función                                           |
| ------------------- | ------------------------------------------------- |
| **Python**          | Backend y lógica de acceso a datos                |
| **FastAPI**         | Desarrollo de la API REST                         |
| **Apache Derby**    | Base de datos de origen                           |
| **HSQLDB**          | Base de datos de origen                           |
| **H2**              | Base de datos de origen                           |
| **Oracle**          | Base de datos de origen                           |
| **MariaDB**         | Persistencia central                              |
| **SQLite**          | Persistencia central y almacenamiento local móvil |
| **JavaFX**          | Aplicación de escritorio                          |
| **Kotlin / Android**| Aplicación móvil                                  |
| **Unity**           | Cliente interactivo                               |
| **Git y GitHub**    | Control de versiones y colaboración               |
| **Docker**          | Gestión y ejecución de servicios contenerizados   |

---

## 📚 5. Documentación del proyecto

Esta Wiki está organizada para facilitar el acceso a la información técnica y funcional del sistema.

| Sección | Contenido |
| --- | --- |
| [Descripción del proyecto](1-DESCRIPCIÓN-DEL-PROYECTO.md) | Objetivos, componentes y funciones incluidas |
| [Arquitectura](2-ARQUITECTURA-DEL-SISTEMA.md) y [diagramas UML](10-DIAGRAMAS-UML.md) | Capas, conectores, persistencia y flujos reales |
| [Instalación](3-INSTALACION-Y-CONFIGURACION.md) | Requisitos y arranque con Docker Compose |
| [Documentación de la API](6-DOCUMENTACION-DE-LA-API.md) | Rutas disponibles, ejemplos y respuestas |
| [Aplicación JavaFX](7-APLICACION-JAVAFX.md) y [README del cliente](../javafx/javafx-client/README.md) | Funciones, paquete distribuido y conexión |
| [Aplicación Android](8-APLICACION-ANDROID.md) | Consulta móvil y caché local |
| [Cliente Unity](9-CLIENTE-UNITY.md) | Consulta y representación del Patronus |
| [Manual de uso](12-MANUAL-DE-USO.md) | Puesta en marcha y uso de los ejecutables |
| [Pruebas y validación](11-PRUEBAS-Y-VALIDACION.md) | Casos de comprobación |
| [Equipo y créditos](15-EQUIPO-Y-CREDITOS.md) | Integrantes, tecnologías y reconocimientos |

---

## 🧪 6. Pruebas y validación

La validación del sistema se centra en comprobar que los componentes funcionan correctamente tanto de forma individual como conjunta.

Entre los aspectos que deben verificarse se encuentran:

- Conectividad con las bases de datos de origen.
- Funcionamiento de los endpoints de la API.
- Lectura, transformación e inserción de información.
- Persistencia de los datos tras reiniciar los servicios.
- Coherencia entre los datos consultados y los almacenados.
- Funcionamiento de las aplicaciones cliente.
- Comportamiento de la caché local de la aplicación móvil.
- Gestión de entradas incorrectas, errores de conexión y datos inexistentes.
- Trazabilidad de las operaciones y los errores relevantes.

Los resultados y procedimientos concretos de las pruebas se recogen en la sección de validación del proyecto.

---

## 🔄 7. Desarrollo y trabajo colaborativo

El proyecto utiliza Git y GitHub como herramientas de control de versiones y colaboración.

El desarrollo se organiza mediante cambios progresivos que permiten identificar la evolución del código y las decisiones técnicas adoptadas durante el proceso.

Se presta especial atención a:

- La organización modular del proyecto.
- La separación de responsabilidades entre componentes.
- La reutilización de servicios y lógica de acceso a datos.
- El uso de commits descriptivos y ramas de trabajo.
- La gestión adecuada de dependencias y archivos de configuración.
- La protección de credenciales y otros datos sensibles.
- La documentación de los cambios y de las decisiones técnicas relevantes.

---

## 🎯 8. Alcance y finalidad

ETHAZI Reto 01 tiene como finalidad demostrar la capacidad de diseñar, desarrollar, integrar y documentar un sistema de software que conecta diferentes fuentes de datos y permite su utilización desde distintos clientes.

La solución combina backend, persistencia, aplicaciones de escritorio, móvil e interacción visual en una arquitectura orientada a la modularidad, la reutilización y la mantenibilidad.

Esta documentación sirve como referencia para comprender el funcionamiento del sistema, ponerlo en marcha, utilizar sus aplicaciones y localizar los elementos técnicos necesarios para su mantenimiento y evaluación.
