# Reto 01 — Sistema de integración de datos

**Documentación técnica · Proyecto ETHAZI · Departamento de IT**

Bienvenido a la documentación oficial del Reto 01. En esta wiki se recoge la arquitectura, la configuración, el funcionamiento y el uso del sistema desarrollado para integrar diferentes bases de datos mediante un backend centralizado y varias aplicaciones cliente.

---

## 1. Descripción del proyecto

El objetivo del proyecto es desarrollar un sistema de integración de datos capaz de trabajar con diferentes sistemas gestores de bases de datos, unificando el acceso a la información mediante una API desarrollada en Python.

La solución está organizada por capas para separar la lógica de negocio, el acceso a datos, la persistencia y las interfaces de usuario. Esta arquitectura permite centralizar las operaciones, reutilizar servicios y facilitar el mantenimiento y la ampliación del sistema.

El proyecto incluye un backend con API REST, conectores de bases de datos, sistemas de persistencia central y diferentes clientes para consultar e interactuar con la información.

## 2. Objetivos principales

- Integrar bases de datos relacionales heterogéneas.
- Centralizar la lógica de acceso a datos mediante Python.
- Exponer operaciones de consulta e integración a través de una API REST.
- Persistir la información en sistemas centrales.
- Reutilizar servicios y evitar duplicaciones innecesarias de código.
- Proporcionar interfaces de usuario mediante aplicaciones de escritorio, móvil y una experiencia interactiva en Unity.
- Garantizar una configuración reproducible y documentar las pruebas y decisiones técnicas del desarrollo.

## 3. Componentes del sistema

### Backend y API

Desarrollado en Python con FastAPI. Gestiona las conexiones, coordina las operaciones de acceso a datos y expone los endpoints necesarios para consultar, integrar y diagnosticar el sistema.

### Bases de datos de origen

El sistema contempla los siguientes conectores:

- Apache Derby
- HSQLDB
- H2
- Oracle

### Persistencia central

El proyecto contempla dos sistemas de almacenamiento central:

- MySQL o MariaDB.
- SQLite.

Su función es almacenar los datos integrados y permitir su consulta posterior, manteniendo la información disponible después de reiniciar los servicios.

### Aplicación de escritorio

Cliente desarrollado con JavaFX para consultar y gestionar información de las bases de datos mediante las operaciones implementadas.

### Aplicación móvil

Cliente Android orientado a la consulta de información de estudiantes, con almacenamiento local mediante SQLite, recuperación de consultas almacenadas y gestión de errores de conexión.

### Cliente Unity

Aplicación interactiva que permite consultar estudiantes por nombre y representar visualmente el Patronus asociado mediante elementos prefabricados (*prefabs*).

## 4. Arquitectura del sistema

La solución se organiza en las siguientes capas:

1. **Clientes:** aplicaciones JavaFX, Android y Unity.
2. **API REST:** recibe las peticiones y proporciona los endpoints de acceso al sistema.
3. **Servicios:** centralizan la lógica de negocio y coordinan las operaciones.
4. **Capa de acceso a datos:** gestiona la comunicación con los distintos conectores.
5. **Persistencia:** almacena los datos integrados en los sistemas centrales.

El flujo general de datos comprende la lectura desde las bases de origen, el tratamiento de la información, su inserción en los sistemas centrales y la consulta posterior desde los clientes.

La implementación concreta de cada componente y sus relaciones se describe en el apartado de arquitectura y diagramas UML.

## 5. Tecnologías utilizadas

- **Python:** desarrollo del backend y lógica de acceso a datos.
- **FastAPI:** creación de la API REST.
- **Apache Derby:** base de datos de origen.
- **HSQLDB:** base de datos de origen.
- **H2:** base de datos de origen.
- **Oracle:** base de datos de origen.
- **MySQL/MariaDB:** persistencia central.
- **SQLite:** persistencia central y almacenamiento local móvil.
- **JavaFX:** desarrollo de la aplicación de escritorio.
- **Android:** desarrollo de la aplicación móvil.
- **Unity:** desarrollo del cliente interactivo.
- **Git:** control de versiones y trabajo colaborativo.
- **Docker:** gestión de servicios contenerizados, cuando corresponda.

## 6. Documentación del proyecto

Utiliza el índice lateral para acceder a las diferentes secciones de esta wiki.

- **Arquitectura del sistema:** componentes, capas y flujo de datos.
- **Instalación y configuración:** requisitos previos, dependencias, variables de entorno y puesta en marcha.
- **Backend Python:** estructura del proyecto, servicios y funcionamiento de la API.
- **Bases de datos y conectores:** configuración, consultas y persistencia.
- **Documentación de la API:** endpoints, parámetros, respuestas y errores.
- **Aplicación JavaFX:** configuración, funcionalidades y ejecución.
- **Aplicación Android:** instalación, consultas, caché y funcionamiento sin conexión.
- **Cliente Unity:** configuración, consultas y representación visual.
- **Diagramas UML:** arquitectura e interacciones entre componentes.
- **Pruebas y validación:** casos de prueba y evidencias.
- **Manual de uso:** instrucciones para utilizar las aplicaciones.
- **Decisiones técnicas:** alternativas consideradas, cambios realizados y justificación.
- **Resolución de problemas:** errores conocidos y procedimientos de diagnóstico.
- **Equipo y créditos:** integrantes y responsabilidades.

## 7. Instalación y ejecución

Para poner en marcha el proyecto, sigue el manual de instalación y configuración antes de iniciar las aplicaciones cliente.

De forma general, el proceso comprende:

1. Obtener el código fuente del repositorio.
2. Instalar las herramientas y dependencias necesarias.
3. Configurar las conexiones y las variables de entorno.
4. Preparar las bases de datos y los servicios requeridos.
5. Iniciar el backend y comprobar su estado.
6. Ejecutar las aplicaciones cliente.
7. Realizar las pruebas funcionales descritas en la documentación.

Los comandos exactos, los requisitos de cada entorno y las instrucciones específicas se encuentran en la página **Instalación y configuración**.

## 8. Pruebas y validación

La validación del sistema debe comprobar, como mínimo:

- El funcionamiento del endpoint de diagnóstico y la identificación del reto R01.
- La conectividad y las operaciones de lectura de los conectores definidos.
- La integración de datos en los sistemas centrales.
- La conservación de los datos después de reiniciar los servicios.
- La reutilización de la lógica de negocio y la separación por capas.
- El tratamiento de datos inválidos, errores de conexión y consultas sin resultados.
- El funcionamiento de las aplicaciones cliente.
- La correcta configuración y ejecución del sistema siguiendo la documentación.

Los resultados y las evidencias de las pruebas se recogerán en el apartado de validación.

## 9. Control de versiones y trazabilidad

El desarrollo se gestiona mediante Git, con un repositorio compartido y un historial de cambios que permite identificar la evolución del proyecto.

La documentación recoge las decisiones técnicas relevantes, las alternativas consideradas y las soluciones adoptadas, junto con las evidencias disponibles en el historial del repositorio.

## 10. Equipo de desarrollo

**Proyecto:** Reto 01 — ETHAZI

**Centro educativo:** [Nombre del centro]

**Grupo:** [Nombre o número del grupo]

**Integrantes:**

- [Nombre y apellidos del integrante 1]
- [Nombre y apellidos del integrante 2]
- [Nombre y apellidos del integrante 3]
- [Añadir o eliminar integrantes según corresponda]

**Repositorio principal:** [Enlace al repositorio Git]

**Wiki del proyecto:** [Enlace a esta documentación]

---

*Esta wiki constituye la guía de referencia para comprender, configurar, ejecutar y evaluar el proyecto Reto 01. La documentación técnica debe mantenerse sincronizada con la implementación real del sistema.*