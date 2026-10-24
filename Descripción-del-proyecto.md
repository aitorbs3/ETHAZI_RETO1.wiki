# 1. Descripción del Proyecto

## 1.1. Introducción

El proyecto ETHAZI correspondiente al Reto 01 consiste en el desarrollo de un sistema de interconexión de datos capaz de integrar diferentes bases de datos relacionales en una arquitectura común. Su finalidad es facilitar el acceso, la consulta, la gestión y la persistencia de información procedente de distintos sistemas, independientemente de la tecnología de base de datos utilizada.

La solución se basa en un backend desarrollado en Python que centraliza la lógica de acceso a datos y expone sus funcionalidades mediante una API. A través de esta arquitectura, las aplicaciones cliente pueden consultar y gestionar información sin necesidad de implementar directamente la lógica de conexión con cada base de datos.

El proyecto se complementa con tres clientes: una aplicación de escritorio desarrollada con JavaFX, una aplicación móvil para Android y una aplicación interactiva desarrollada en Unity. Cada cliente proporciona una forma diferente de acceder a la información del sistema.

---

## 1.2. Contexto y Problemática

En los sistemas informáticos es habitual que la información se encuentre distribuida entre diferentes bases de datos, cada una con sus propias características, configuraciones y mecanismos de acceso. Esta diversidad puede dificultar la comunicación entre aplicaciones, la reutilización de código y la centralización de la información.

El reto consiste en desarrollar una solución que permita trabajar con sistemas de bases de datos heterogéneos mediante una estructura unificada, evitando duplicaciones innecesarias de lógica y facilitando el mantenimiento del software.

Para responder a esta necesidad, el proyecto plantea una arquitectura modular en la que las conexiones, las operaciones de acceso a datos, los servicios y la exposición de funcionalidades se organizan en capas diferenciadas.

---

## 1.3. Objetivos del Proyecto

El objetivo principal es desarrollar un sistema funcional de integración de datos que cumpla los requisitos técnicos establecidos en el pliego del Reto 01.

Los objetivos específicos son:

- **Integración de bases de datos:** Permitir la conexión y lectura de información desde Apache Derby, HSQLDB, H2 y Oracle.
- **Persistencia de la información:** Utilizar MariaDB como destino central de las escrituras y SQLite para los registros locales, la caché del backend y la cola de operaciones pendientes.
- **Desarrollo del backend:** Implementar en Python la lógica de conexión, acceso a datos y tratamiento de la información.
- **Exposición de una API:** Proporcionar endpoints de consulta y gestión de estudiantes, lectura de fuentes históricas y diagnóstico mediante `GET /health`.
- **Reutilización de código:** Desarrollar servicios comunes que puedan trabajar con diferentes conectores mediante configuración o adaptación.
- **Desarrollo de aplicaciones cliente:** Proporcionar interfaces de acceso mediante JavaFX, Android y Unity.
- **Persistencia local móvil:** Permitir que Android recupere información previamente almacenada en SQLite cuando no exista conexión, siempre que los datos estén disponibles en la caché.
- **Validación y consistencia:** Comprobar que la información conserva la correspondencia esperada durante su lectura, transformación, almacenamiento y consulta.
- **Calidad y mantenibilidad:** Organizar el proyecto de forma modular, documentar las decisiones técnicas y utilizar Git para el control de versiones y el trabajo colaborativo.

---

## 1.4. Alcance Funcional

El sistema contempla las siguientes funcionalidades principales:

### Integración y acceso a datos

El backend permite centralizar el acceso a las bases de datos de origen. La lógica de conexión y consulta se gestiona desde Python, con el objetivo de mantener una estructura común para trabajar con diferentes tecnologías.

### Tratamiento y persistencia

La información obtenida desde los conectores se procesa y se almacena en los sistemas centrales definidos en el proyecto. Posteriormente, los datos almacenados pueden consultarse para verificar su disponibilidad y consistencia.

### API de comunicación

La API actúa como punto de acceso a las funcionalidades del backend. Permite que los clientes se comuniquen con el sistema mediante peticiones HTTP y ofrece un mecanismo de diagnóstico para comprobar que el servicio está operativo.

### Aplicación de escritorio

El cliente JavaFX presenta una lista unificada, permite buscar por nombre y filtrar por casa en la interfaz. Las operaciones de creación, modificación y eliminación se limitan a los registros nuevos de Hogwarths; las casas históricas son de solo lectura.

### Aplicación móvil

El cliente Android permite consultar información de estudiantes mediante un identificador. Incorpora almacenamiento local mediante SQLite para recuperar datos previamente obtenidos y conservar el último identificador consultado.

### Cliente interactivo Unity

La aplicación desarrollada en Unity permite introducir el nombre de un estudiante, consultar su información y representar visualmente el Patronus asociado mediante un prefab. También contempla mensajes para entradas incorrectas y situaciones de error.

---

## 1.5. Arquitectura General

La solución se organiza en varias capas que separan las responsabilidades y facilitan el mantenimiento del sistema.

| Capa               | Responsabilidad                                                                  |
| ------------------ | -------------------------------------------------------------------------------- |
| **Clientes**       | Proporcionar las interfaces de usuario mediante JavaFX, Android y Unity.         |
| **API**            | Recibir las peticiones de los clientes y exponer las operaciones disponibles.    |
| **Servicios**      | Centralizar la lógica de negocio y coordinar las operaciones de acceso a datos.  |
| **Acceso a datos** | Gestionar las conexiones y consultas a los distintos sistemas de bases de datos. |
| **Persistencia**   | Almacenar la información integrada en los sistemas centrales.                    |
| **Caché móvil**    | Mantener localmente los datos consultados en Android mediante SQLite.            |

Esta separación permite que los clientes utilicen los servicios disponibles sin tener que conocer los detalles internos de cada conector. Asimismo, favorece la reutilización de la lógica común y reduce el acoplamiento entre componentes.

---

## 1.6. Tecnologías Utilizadas

Las tecnologías principales previstas en el proyecto son las siguientes:

| Tecnología          | Función dentro del proyecto                                             |
| ------------------- | ----------------------------------------------------------------------- |
| **Python**          | Desarrollo del backend y de la lógica de acceso a datos.                |
| **FastAPI**         | Exposición de la API REST.                                              |
| **Apache Derby**    | Sistema de base de datos de origen.                                     |
| **HSQLDB**          | Sistema de base de datos de origen.                                     |
| **H2**              | Sistema de base de datos de origen.                                     |
| **Oracle**          | Sistema de base de datos de origen.                                     |
| **MariaDB**         | Persistencia central de las escrituras sincronizadas.                   |
| **SQLite**          | Persistencia central y almacenamiento local móvil, según el componente. |
| **JavaFX**          | Desarrollo de la aplicación de escritorio.                              |
| **Android**         | Desarrollo de la aplicación móvil.                                      |
| **Unity**           | Desarrollo del cliente interactivo.                                     |
| **Git y GitHub**    | Control de versiones, colaboración y documentación del proyecto.        |

La utilización concreta de cada tecnología depende de la configuración y de los componentes implementados. La tabla describe su función prevista dentro de la solución.

---

## 1.7. Usuarios y Escenarios de Uso

El sistema está orientado a usuarios que necesitan consultar o gestionar información desde diferentes interfaces, así como a los integrantes del equipo responsables de su desarrollo, mantenimiento y validación.

Los principales escenarios de uso son:

- Consultar información almacenada en las bases de datos disponibles.
- Integrar datos procedentes de diferentes sistemas en una estructura centralizada.
- Gestionar registros mediante la aplicación de escritorio.
- Consultar estudiantes desde un dispositivo móvil y recuperar información almacenada localmente.
- Buscar estudiantes y visualizar su Patronus mediante el cliente Unity.
- Comprobar el estado de la API y diagnosticar incidencias durante la ejecución.

---

## 1.8. Criterios Generales de Calidad

El desarrollo del proyecto debe cumplir los requisitos técnicos del pliego y aplicar criterios básicos de calidad del software. Se consideran prioritarios los siguientes aspectos:

- **Fiabilidad:** Las operaciones deben ejecutarse de forma controlada y devolver resultados coherentes.
- **Consistencia:** Los datos deben conservar la correspondencia esperada entre los sistemas de origen y destino.
- **Mantenibilidad:** El código debe organizarse por capas y componentes con responsabilidades claras.
- **Reutilización:** Las operaciones comunes deben poder utilizarse desde distintos conectores sin duplicar innecesariamente la lógica.
- **Trazabilidad:** Los cambios, decisiones técnicas y errores relevantes deben poder identificarse y documentarse.
- **Usabilidad:** Las aplicaciones cliente deben ofrecer interfaces comprensibles y mensajes adecuados ante errores.
- **Reproducibilidad:** La configuración y las dependencias deben documentarse para facilitar la preparación del entorno de ejecución.

---

## 1.9. Resultado Esperado

El resultado esperado es un sistema integrado que permita acceder a diferentes bases de datos relacionales desde una arquitectura común, centralizar la información mediante el backend en Python y proporcionar varios clientes para su consulta y gestión.

La solución deberá demostrar el funcionamiento del flujo completo de datos, la persistencia de la información, la correcta comunicación entre componentes y el cumplimiento de las condiciones técnicas de aceptación.

La entrega se complementará con documentación técnica que describa la arquitectura, las decisiones de diseño, las pruebas realizadas, la resolución de incidencias y los procedimientos necesarios para instalar, ejecutar y mantener el sistema.
