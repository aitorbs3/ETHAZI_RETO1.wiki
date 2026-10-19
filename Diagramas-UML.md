# 10. Diagramas UML

## 10.1. Introducción

Los diagramas UML (Unified Modeling Language) permiten representar visualmente la estructura del sistema y las interacciones que se producen entre sus componentes. En el proyecto ETHAZI Reto 01 se utilizan para documentar la arquitectura de la solución, la organización de sus capas y el flujo de información desde las bases de datos de origen hasta los clientes que consultan los datos.

El sistema está compuesto por un backend desarrollado en Python, una API REST, una capa de acceso a datos, diferentes sistemas de persistencia y varios clientes de interacción: una aplicación de escritorio JavaFX, una aplicación móvil Android y una aplicación desarrollada en Unity.

Esta documentación incluye los siguientes diagramas:

* **Diagrama de componentes y arquitectura:** representa los módulos principales del sistema y sus dependencias.
* **Diagrama de clases:** representa los elementos lógicos del backend y las relaciones entre ellos.
* **Diagramas de secuencia:** muestran el orden de las comunicaciones durante una consulta y durante el proceso de integración y persistencia de datos.

Los diagramas deben mantenerse actualizados cuando se produzcan cambios relevantes en la arquitectura o en la implementación.

---

## 10.2. Diagrama de arquitectura del sistema

El siguiente diagrama representa la arquitectura general del sistema y la separación entre los clientes, la API, la lógica de negocio, el acceso a datos y los sistemas de almacenamiento.

```mermaid
flowchart TB
    subgraph CLIENTES["Capa de clientes"]
        DESKTOP["Aplicación de escritorio<br/>JavaFX"]
        MOBILE["Aplicación móvil<br/>Android"]
        UNITY["Aplicación interactiva<br/>Unity"]
    end

    subgraph BACKEND["Backend Python"]
        API["API REST<br/>FastAPI"]
        SERVICES["Capa de servicios"]
        DATA["Capa de acceso a datos"]
        CONNECTORS["Adaptadores de conexión"]
    end

    subgraph ORIGEN["Bases de datos de origen"]
        DERBY["Apache Derby"]
        HSQL["HSQLDB"]
        H2["H2"]
        ORACLE["Oracle"]
    end

    subgraph CENTRAL["Persistencia central"]
        MYSQL["MySQL / MariaDB"]
        SQLITE["SQLite"]
    end

    DESKTOP <--> API
    MOBILE <--> API
    UNITY <--> API

    API --> SERVICES
    SERVICES --> DATA
    DATA --> CONNECTORS

    CONNECTORS --> DERBY
    CONNECTORS --> HSQL
    CONNECTORS --> H2
    CONNECTORS --> ORACLE

    DATA --> MYSQL
    DATA --> SQLITE

```

### Descripción del diagrama

La arquitectura se organiza en capas con responsabilidades diferenciadas:

1. **Capa de clientes:** contiene las aplicaciones desde las que el usuario consulta e interactúa con los datos. Los clientes se comunican con el backend a través de la API, sin tener que implementar por su cuenta la lógica de acceso a las bases de datos de origen.
2. **API REST:** desarrollada con FastAPI, recibe las peticiones HTTP, valida los parámetros de entrada y devuelve las respuestas correspondientes. También dispone de un endpoint de diagnóstico que permite comprobar el estado del backend e identificar el reto R01.
3. **Capa de servicios:** centraliza la lógica de negocio y coordina las operaciones solicitadas por los clientes. Su objetivo es evitar la duplicación de código y permitir reutilizar las operaciones independientemente del cliente que las solicite.
4. **Capa de acceso a datos:** contiene la lógica necesaria para consultar los sistemas de origen y trabajar con los sistemas de persistencia central. La selección del conector o del destino debe depender de la configuración y de los parámetros de la operación.
5. **Conectores de origen:** permiten acceder a las bases de datos heterogéneas definidas en el reto: Apache Derby, HSQLDB, H2 y Oracle.
6. **Persistencia central:** almacena los datos integrados procedentes de los sistemas de origen. Según los requisitos del reto, contempla MySQL o MariaDB y SQLite. La implementación efectiva de cada motor debe corresponderse con la configuración y el código del proyecto.

Esta separación permite modificar o ampliar un componente sin tener que reescribir toda la solución, siempre que se mantengan las interfaces de comunicación establecidas.

---

## 10.3. Diagrama de clases

El diagrama de clases permite representar los elementos lógicos que intervienen en el funcionamiento del backend y las relaciones entre sus responsabilidades.

```mermaid
classDiagram
    class API {
        +consultar_estudiantes()
        +insertar_datos()
        +obtener_estado()
    }

    class ServicioEstudiantes {
        +consultar_estudiante(identificador)
        +obtener_estudiantes()
        +sincronizar_datos()
    }

    class AccesoDatos {
        +consultar(origen, parametros)
        +insertar(destino, datos)
    }

    class ConectorBaseDatos {
        <<interface>>
        +conectar()
        +consultar(consulta)
        +cerrar_conexion()
    }

    class ConectorH2 {
        +conectar()
        +consultar(consulta)
        +cerrar_conexion()
    }

    class ConectorHSQLDB {
        +conectar()
        +consultar(consulta)
        +cerrar_conexion()
    }

    class PersistenciaCentral {
        +insertar(datos)
        +consultar(criterios)
    }

    class ModeloEstudiante {
        +identificador
        +nombre
        +casa
        +especie
    }

    API --> ServicioEstudiantes : utiliza
    ServicioEstudiantes --> AccesoDatos : solicita operaciones
    AccesoDatos --> ConectorBaseDatos : utiliza
    ConectorBaseDatos <|.. ConectorH2 : implementa
    ConectorBaseDatos <|.. ConectorHSQLDB : implementa
    AccesoDatos --> PersistenciaCentral : persiste datos
    ServicioEstudiantes --> ModeloEstudiante : procesa

```

### Descripción de las clases

| Elemento | Responsabilidad |
| --- | --- |
| **API** | Expone las operaciones del backend mediante endpoints HTTP. |
| **ServicioEstudiantes** | Coordina las operaciones de consulta y sincronización de estudiantes. |
| **AccesoDatos** | Centraliza las operaciones de lectura y escritura sobre los sistemas de datos. |
| **ConectorBaseDatos** | Representa el contrato común para los conectores, si la implementación utiliza una interfaz o abstracción equivalente. |
| **ConectorH2 y ConectorHSQLDB** | Representan adaptadores específicos de motores de bases de datos. |
| **PersistenciaCentral** | Representa la lógica de almacenamiento y consulta en los destinos centrales. |
| **ModeloEstudiante** | Representa los datos de un estudiante utilizados por el sistema. |

El modelo muestra la intención de separar la exposición HTTP, la lógica de negocio y el acceso a datos. Las clases concretas, sus métodos y sus relaciones deberán coincidir con los módulos realmente implementados.

---

## 10.4. Diagrama de secuencia: consulta de un estudiante

Este diagrama representa el flujo general de una consulta realizada desde uno de los clientes.

```mermaid
sequenceDiagram
    actor Usuario
    participant Cliente as Cliente
    participant API as API FastAPI
    participant Servicio as Servicio de estudiantes
    participant Datos as Acceso a datos
    participant BD as Base de datos

    Usuario->>Cliente: Introduce identificador
    Cliente->>API: Petición HTTP de consulta
    API->>API: Valida los parámetros
    API->>Servicio: Solicita la consulta
    Servicio->>Datos: Consulta por identificador
    Datos->>BD: Ejecuta la consulta
    BD-->>Datos: Devuelve los registros
    Datos-->>Servicio: Devuelve los datos
    Servicio-->>API: Resultado de la operación
    API-->>Cliente: Respuesta HTTP
    Cliente-->>Usuario: Muestra los datos

```

### Explicación del flujo

1. El usuario introduce un identificador en el cliente.
2. El cliente envía una petición HTTP al endpoint correspondiente.
3. La API comprueba que los parámetros recibidos sean válidos.
4. El servicio ejecuta la operación solicitada.
5. La capa de acceso a datos selecciona el origen correspondiente y realiza la consulta.
6. Los resultados se devuelven a través de las capas hasta llegar a la API.
7. El cliente recibe la respuesta y presenta la información al usuario.

---

## 10.5. Diagrama de secuencia: integración y persistencia de datos

Este diagrama describe el proceso de lectura de datos desde un sistema de origen, su tratamiento y su almacenamiento en el sistema central.

```mermaid
sequenceDiagram
    actor Usuario
    participant Cliente
    participant API as API FastAPI
    participant Servicio as Servicio de integración
    participant Origen as Base de datos de origen
    participant Persistencia as Base de datos central

    Usuario->>Cliente: Solicita integración
    Cliente->>API: Petición HTTP
    API->>Servicio: Inicia la operación
    Servicio->>Origen: Consulta de datos
    Origen-->>Servicio: Datos de origen
    Servicio->>Servicio: Valida y transforma los datos
    Servicio->>Persistencia: Inserta los datos
    Persistencia-->>Servicio: Resultado de la inserción
    Servicio-->>API: Resultado de la operación
    API-->>Cliente: Respuesta HTTP
    Cliente-->>Usuario: Muestra el resultado

```

### Explicación del flujo

1. El cliente solicita una operación de integración mediante la API.
2. El servicio consulta los datos en la base de datos de origen seleccionada.
3. Los datos recuperados se validan y se transforman cuando es necesario.
4. El servicio envía los datos a la base de datos central.
5. El sistema recibe el resultado de la inserción y comunica el estado de la operación al cliente.

---

## 10.6. Relación entre los diagramas y los requisitos del proyecto

| Requisito del pliego | Documentación asociada |
| --- | --- |
| **4.1–4.2.** Conectores y sistema central | Diagrama de arquitectura y secuencia de integración. |
| **4.3.** Backend y API en Python | Diagrama de arquitectura y secuencia de consulta. |
| **4.4.** Flujo completo de datos | Diagrama de secuencia de integración y persistencia. |
| **4.5.** Reutilización de servicios | Diagrama de clases y separación por capas. |
| **4.6.** Capa de acceso a datos | Diagrama de arquitectura y diagrama de clases. |
| **4.10.** Modelado y diseño | Diagramas UML de arquitectura, clases y secuencia. |
| **4.11–4.12.** Consistencia y validación | Secuencias de consulta e integración. |

---

## 10.7. Conclusión

El modelado UML permite comprender cómo se organiza el sistema ETHAZI Reto 01, qué responsabilidad tiene cada capa y cómo circulan los datos entre los clientes, el backend y los sistemas de almacenamiento.