# ETHAZI Reto 01 — Sistema de Interconexión de Datos

Bienvenido/a a la Wiki oficial del proyecto ETHAZI Reto 01.

Este espacio recoge la documentación técnica y funcional del proyecto, incluyendo su arquitectura, las tecnologías utilizadas, las instrucciones de instalación y ejecución, los manuales de uso y los procedimientos de validación.

El objetivo del proyecto es desarrollar un sistema capaz de integrar diferentes fuentes de datos en una solución unificada, facilitando su consulta y gestión a través de distintas aplicaciones cliente.

---

## 📌 1. Sobre el proyecto

ETHAZI Reto 01 consiste en el desarrollo de un sistema de interconexión de bases de datos que permite trabajar con diferentes tecnologías de almacenamiento mediante una arquitectura modular y centralizada.

La solución incorpora un backend desarrollado en Python, una API REST para la comunicación entre componentes y diferentes aplicaciones cliente que permiten interactuar con la información del sistema.

El proyecto busca garantizar la interoperabilidad entre bases de datos heterogéneas, la reutilización de la lógica de acceso a datos y la persistencia de la información, manteniendo una separación clara entre las distintas capas de la aplicación.

### Objetivos principales

* Integrar múltiples bases de datos de origen en un sistema común.
* Centralizar la lógica de acceso y tratamiento de datos en el backend.
* Exponer las operaciones mediante una API REST.
* Almacenar y consultar información desde sistemas de persistencia centralizados.
* Proporcionar aplicaciones cliente para diferentes entornos.
* Garantizar la validación, coherencia y trazabilidad de los datos.
* Facilitar la instalación, ejecución, mantenimiento y comprensión del sistema.

---

## 🏗️ 2. Arquitectura del sistema

La solución se organiza en varias capas que colaboran para ofrecer un flujo de datos completo y coherente:

1. **Bases de datos de origen:** proporcionan la información que el sistema debe consultar.
2. **Capa de acceso a datos:** gestiona las conexiones y las operaciones necesarias para trabajar con las distintas bases de datos.
3. **Backend y API REST:** centralizan la lógica del sistema, procesan las solicitudes y coordinan las operaciones.
4. **Persistencia central:** almacena la información integrada para permitir su consulta posterior.
5. **Aplicaciones cliente:** permiten al usuario interactuar con el sistema mediante diferentes interfaces.

### Flujo general de datos

Bases de datos de origen → Acceso a datos → API y servicios → Persistencia central → Aplicaciones cliente

Las aplicaciones cliente se comunican con el backend para realizar las operaciones correspondientes. La aplicación móvil incorpora, además, almacenamiento local mediante SQLite para consultar datos previamente obtenidos.

---

## 💻 3. Aplicaciones del proyecto

El sistema dispone de diferentes aplicaciones para acceder a la información y demostrar las funcionalidades desarrolladas.

### Aplicación de escritorio — JavaFX

Cliente de escritorio que permite consultar y gestionar información de las bases de datos mediante una interfaz gráfica.

* Consulta de datos de las bases de datos disponibles.
* Operaciones CRUD según las funcionalidades implementadas.
* Ejecución en Windows y Linux mediante el empaquetado correspondiente.
* Distribución mediante un archivo JAR ejecutable con sus dependencias.

### Aplicación móvil — Android

Aplicación orientada a la consulta de información de estudiantes mediante sus identificadores.

* Consulta de datos a través de la API.
* Almacenamiento local de datos mediante SQLite.
* Recuperación desde caché de consultas previamente realizadas.
* Recuerdo del último identificador consultado.
* Gestión de errores de conexión e identificadores inexistentes.

### Cliente interactivo — Unity

Aplicación interactiva que permite consultar información de estudiantes y representar visualmente su Patronus.

* Búsqueda mediante el nombre del estudiante.
* Representación visual mediante prefabs.
* Mensajes informativos ante consultas correctas o errores.
* Separación entre interfaz, gestión de datos y representación visual.

---

## 🛠️ 4. Tecnologías utilizadas

| Tecnología | Función |
| --- | --- |
| **Python** | Backend y lógica de acceso a datos |
| **FastAPI** | Desarrollo de la API REST |
| **Apache Derby** | Base de datos de origen |
| **HSQLDB** | Base de datos de origen |
| **H2** | Base de datos de origen |
| **Oracle** | Base de datos de origen |
| **MySQL / MariaDB** | Persistencia central |
| **SQLite** | Persistencia central y almacenamiento local móvil |
| **JavaFX** | Aplicación de escritorio |
| **Android** | Aplicación móvil |
| **Unity** | Cliente interactivo |
| **Git y GitHub** | Control de versiones y colaboración |
| **Docker** | Gestión y ejecución de servicios contenerizados |

---

## 📚 5. Documentación del proyecto

Esta Wiki está organizada para facilitar el acceso a la información técnica y funcional del sistema.

| Sección | Contenido |
| --- | --- |
| **Arquitectura y diseño** | Estructura del sistema, componentes y diagramas UML |
| **Instalación y configuración** | Requisitos previos, configuración del entorno y puesta en marcha |
| **Manual de uso** | Instrucciones para utilizar las aplicaciones disponibles |
| **Documentación de la API** | Endpoints, parámetros, respuestas y ejemplos de consulta |
| **Backend y acceso a datos** | Organización del código, servicios, conectores y persistencia |
| **Aplicación de escritorio** | Funcionamiento y ejecución del cliente JavaFX |
| **Aplicación móvil** | Uso, caché local y funcionamiento de la aplicación Android |
| **Cliente Unity** | Funcionamiento del cliente interactivo y representación del Patronus |
| **Pruebas y validación** | Comprobaciones funcionales, gestión de errores y verificación cruzada de persistencia |
| **Control de versiones** | Organización del repositorio, ramas, commits y decisiones técnicas |

*Consulta las páginas disponibles en el menú lateral de la Wiki para acceder al contenido detallado de cada apartado.*

---

## 🧪 6. Pruebas y validación

La validación del sistema se centra en comprobar que los componentes funcionan correctamente tanto de forma individual como conjunta.

Entre los aspectos que deben verificarse se encuentran:

* Conectividad con las bases de datos de origen.
* Funcionamiento de los endpoints de la API.
* Lectura, transformación e inserción de información.
* Persistencia de los datos tras reiniciar los servicios.
* Coherencia entre los datos consultados y los almacenados.
* Funcionamiento de las aplicaciones cliente.
* Comportamiento de la caché local de la aplicación móvil.
* Gestión de entradas incorrectas, errores de conexión y datos inexistentes.
* Trazabilidad de las operaciones y los errores relevantes.

Los resultados y procedimientos concretos de las pruebas se recogen en la sección de validación del proyecto.

---

## 🔄 7. Desarrollo y trabajo colaborativo

El proyecto utiliza Git y GitHub como herramientas de control de versiones y colaboración.

El desarrollo se organiza mediante cambios progresivos que permiten identificar la evolución del código y las decisiones técnicas adoptadas durante el proceso.

Se presta especial atención a:

* La organización modular del proyecto.
* La separación de responsabilidades entre componentes.
* La reutilización de servicios y lógica de acceso a datos.
* El uso de commits descriptivos y ramas de trabajo.
* La gestión adecuada de dependencias y archivos de configuración.
* La protección de credenciales y otros datos sensibles.
* La documentación de los cambios y de las decisiones técnicas relevantes.

---

## 🎯 8. Alcance y finalidad

ETHAZI Reto 01 tiene como finalidad demostrar la capacidad de diseñar, desarrollar, integrar y documentar un sistema de software que conecta diferentes fuentes de datos y permite su utilización desde distintos clientes.

La solución combina backend, persistencia, aplicaciones de escritorio, móvil e interacción visual en una arquitectura orientada a la modularidad, la reutilización y la mantenibilidad.

Esta documentación sirve como referencia para comprender el funcionamiento del sistema, ponerlo en marcha, utilizar sus aplicaciones y localizar los elementos técnicos necesarios para su mantenimiento y evaluación.

---

*ETHAZI Reto 01 — Documentación técnica del proyecto*
*Consulta la documentación antes de ejecutar los componentes del sistema y sigue las instrucciones específicas de instalación y uso de cada aplicación.*