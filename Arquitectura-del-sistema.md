# 2. Arquitectura del sistema

## 2.1. Introducción

El proyecto Reto 01 consiste en desarrollar un sistema de integración de datos capaz de conectar diferentes bases de datos relacionales, centralizar la información y permitir su consulta desde distintas aplicaciones cliente.

La solución se basa en una arquitectura modular y multicapa, en la que Python actúa como núcleo del sistema. El backend gestiona las conexiones a las bases de datos, implementa la lógica de acceso a los datos y expone las operaciones mediante una API REST desarrollada con FastAPI.

El sistema integra tres tipos de clientes: una aplicación de escritorio desarrollada con JavaFX, una aplicación móvil para Android y un cliente interactivo desarrollado en Unity.

Los principales objetivos de esta arquitectura son:

- Integrar diferentes sistemas gestores de bases de datos.
- Centralizar la lógica de negocio y el acceso a los datos.
- Reutilizar los servicios independientemente del conector utilizado.
- Persistir la información en los sistemas de almacenamiento central.
- Facilitar el mantenimiento, las pruebas y la ampliación del sistema.

---

## 2.2. Visión general de la arquitectura

La arquitectura se organiza en cuatro capas principales: clientes, API y servicios, acceso a datos y persistencia.

Cada capa tiene una responsabilidad específica y se comunica con las demás mediante interfaces definidas. De esta manera, las aplicaciones cliente no necesitan implementar directamente las conexiones con las bases de datos de origen.

### Diagrama general de componentes

```mermaid
flowchart LR
    subgraph CLIENTES["Capa de clientes"]
        direction TB
        JFX["Aplicación de escritorio<br/>JavaFX"]
        AND["Aplicación móvil<br/>Android"]
        UNI["Cliente interactivo<br/>Unity"]
    end

    subgraph BACKEND["Backend Python"]
        direction TB
        API["API REST<br/>FastAPI"]
        SERV["Capa de servicios<br/>Lógica reutilizable"]
        DATOS["Capa de acceso a datos<br/>Configuración y conectores"]
    end

    subgraph ORIGEN["Bases de datos de origen"]
        direction TB
        DERBY["Apache Derby"]
        HSQL["HSQLDB"]
        H2["H2"]
        ORACLE["Oracle"]
    end

    subgraph CENTRAL["Persistencia central"]
        direction TB
        MYSQL["MariaDB"]
        SQLITE["SQLite"]
    end

    JFX --> API
    AND --> API
    UNI --> API

    API --> SERV
    SERV --> DATOS

    DATOS --> DERBY
    DATOS --> HSQL
    DATOS --> H2
    DATOS --> ORACLE

    DATOS --> MYSQL
    DATOS --> SQLITE

```

El diagrama representa la arquitectura lógica del sistema y las relaciones entre sus componentes. No implica que todas las operaciones de los clientes utilicen necesariamente el mismo recorrido interno.

---

## 2.3. Descripción de las capas

### 2.3.1. Capa de clientes

Esta capa contiene las aplicaciones con las que interactúa el usuario. Su responsabilidad es presentar la información, recoger las entradas y enviar las solicitudes correspondientes al backend.

**Aplicación de escritorio — JavaFX**

Permite buscar estudiantes por nombre y filtrar la lista por casa en la propia interfaz. La creación, modificación y eliminación se limitan a los estudiantes nuevos de Hogwarths; las bases históricas son de solo lectura.

**Aplicación móvil — Android**

Permite buscar y consultar información de estudiantes mediante sus identificadores u otros criterios implementados. Incorpora una base de datos SQLite local para almacenar consultas anteriores y facilitar su recuperación sin conexión.

La caché local reduce la dependencia de la red para recuperar información que ya se ha obtenido anteriormente. Su contenido debe gestionarse teniendo en cuenta que los datos almacenados localmente pueden no estar actualizados.

**Cliente interactivo — Unity**

Permite introducir el nombre de un estudiante y consultar su información. A partir de la respuesta recibida, representa visualmente el Patronus asociado mediante los elementos gráficos configurados en el proyecto.

Los tres clientes mantienen responsabilidades propias de presentación e interacción, evitando duplicar la lógica de acceso a las bases de datos.

### 2.3.2. Capa de API y servicios

Esta capa constituye el punto de entrada al backend y centraliza las operaciones disponibles para los clientes.

**API REST con FastAPI**

La API expone endpoints HTTP que permiten consultar información, ejecutar las operaciones implementadas y comprobar el estado del backend.

Sus responsabilidades principales son:

- Recibir y procesar las solicitudes de los clientes.
- Validar los datos de entrada.
- Invocar los servicios correspondientes.
- Devolver respuestas estructuradas.
- Gestionar y comunicar los errores producidos durante las operaciones.
- Proporcionar un endpoint de diagnóstico que identifique el reto como R01.

**Capa de servicios**

Los servicios contienen la lógica funcional reutilizable del sistema. Su objetivo es evitar que una misma operación tenga que implementarse de manera independiente para cada base de datos.

Por ejemplo, una operación de consulta puede utilizar el conector correspondiente según la configuración recibida, mientras que la lógica común de tratamiento de resultados se mantiene centralizada.

Esta separación facilita el mantenimiento y permite incorporar nuevos conectores o modificar los existentes sin tener que rehacer toda la API.

### 2.3.3. Capa de acceso a datos

Esta capa se encarga de establecer la comunicación con los distintos sistemas gestores de bases de datos.

El proyecto contempla los siguientes conectores de origen:

- **Apache Derby**: Acceso a los datos de origen.
- **HSQLDB**: Acceso a los datos de origen.
- **H2**: Acceso a los datos de origen.
- **Oracle**: Acceso a los datos de origen.

Los conectores permiten adaptar las operaciones de acceso a las particularidades de cada sistema gestor.

Esta capa debe aislar, en la medida de lo posible, las diferencias de conexión y ejecución de consultas. Así, la capa de servicios puede reutilizar operaciones comunes sin depender directamente de los detalles específicos de cada motor.

La configuración de las conexiones debe mantenerse separada de la lógica funcional para facilitar los cambios de entorno y evitar que los datos sensibles queden incorporados directamente al código fuente.

### 2.3.4. Capa de persistencia

El backend utiliza MariaDB como destino central de las escrituras sincronizadas y SQLite para conservar los registros locales, la caché de búsquedas y la cola de operaciones pendientes. Las bases históricas son de solo lectura. Android mantiene además una base SQLite propia para su caché en el dispositivo.

Si MariaDB no está disponible, los cambios permanecen en la cola local para reintentarse. El backend vuelve a procesar la cola al arrancar.

---

## 2.4. Flujo de datos

En una búsqueda por nombre, la API consulta primero SQLite y la caché. Si no hay coincidencias, el repositorio consulta las fuentes históricas y almacena los resultados para búsquedas posteriores.

En una escritura, el backend guarda el cambio y una operación pendiente en SQLite; después intenta sincronizarla con MariaDB. Si falla, la operación se conserva para un nuevo intento al arrancar el backend.

### Diagrama de secuencia de sincronización de escrituras

```mermaid
sequenceDiagram
    actor Usuario
    participant Cliente
    participant API as API FastAPI
    participant Servicio as StudentService
    participant Repo as StudentRepository
    participant SQLite
    participant Cola as PendingOperationsRepository
    participant Sync as SyncService
    participant MariaDB

    Usuario->>Cliente: Guarda un estudiante Hogwarths
    Cliente->>API: POST /students o PUT/DELETE /students/{id}
    API->>Servicio: Ejecuta la operación
    Servicio->>Repo: Guarda cambio y encola operación
    Repo->>SQLite: Transacción: estudiante y operación pendiente
    SQLite-->>Repo: Confirmación local
    Servicio->>Sync: sincronizar_pendientes()
    Sync->>Cola: Lee operaciones pendientes
    Cola->>SQLite: Consulta la cola
    SQLite-->>Cola: Operaciones pendientes
    Cola-->>Sync: Devuelve operaciones
    Sync->>MariaDB: Aplica el cambio
    alt Sincronización correcta
        MariaDB-->>Sync: Confirmación
        Sync->>Cola: Elimina operación procesada
    else Error de sincronización
        Sync->>Cola: Registra fallo y conserva operación
    end
    Servicio-->>API: Resultado local
    API-->>Cliente: Respuesta HTTP
```

---

## 2.5. Comunicación entre componentes

La comunicación entre las aplicaciones cliente y el backend se realiza mediante peticiones HTTP a la API REST.

La API actúa como intermediaria entre los clientes y las capas internas del sistema. Esto permite mantener una interfaz común de comunicación y evita que cada aplicación tenga que implementar por separado los mecanismos de conexión con los diferentes sistemas gestores.

El backend procesa las solicitudes, ejecuta la lógica correspondiente y devuelve respuestas con los resultados o los errores detectados.

En la aplicación Android existe además una comunicación interna con la base de datos SQLite del dispositivo, que permite recuperar información previamente almacenada sin necesidad de realizar una petición al servidor para cada consulta.

---

## 2.6. Principios de diseño

La arquitectura sigue los siguientes principios:

- **Separación de responsabilidades.** Cada capa tiene una función definida: interacción con el usuario, exposición de operaciones, lógica funcional, acceso a datos o persistencia.
- **Modularidad.** Los componentes se organizan de forma independiente para facilitar su comprensión, mantenimiento y evolución.
- **Reutilización.** Las operaciones comunes se implementan mediante servicios reutilizables, reduciendo la duplicación de código entre conectores.
- **Abstracción de los conectores.** Las particularidades de los sistemas gestores se aíslan en la capa de acceso a datos siempre que sea posible.
- **Validación y gestión de errores.** Las entradas se validan antes de ejecutar las operaciones y los errores deben comunicarse mediante respuestas comprensibles.
- **Persistencia.** Los datos integrados deben almacenarse de forma duradera y poder recuperarse después de reiniciar los servicios.
- **Configurabilidad.** Los parámetros de conexión y las opciones de ejecución se gestionan mediante configuración externa cuando corresponda.
- **Trazabilidad.** Las operaciones relevantes y los errores deben generar información de diagnóstico que facilite la detección de problemas.

---

## 2.7. Ventajas de la arquitectura

La organización propuesta aporta varias ventajas al sistema:

- Permite integrar bases de datos heterogéneas desde un backend común.
- Reduce la duplicación de lógica entre operaciones equivalentes.
- Facilita el mantenimiento de la API y de los conectores.
- Permite desarrollar clientes con tecnologías diferentes sin duplicar la lógica de acceso a datos.
- Favorece la realización de pruebas independientes sobre los servicios y las conexiones.
- Facilita la detección de errores mediante la separación de componentes.
- Permite ampliar el sistema incorporando nuevos conectores o clientes.

---

## 2.8. Consideraciones técnicas

Para mantener la coherencia de la arquitectura, deben tenerse en cuenta los siguientes aspectos:

- Las credenciales y los parámetros sensibles no deben almacenarse directamente en el repositorio.
- Las conexiones a las bases de datos deben gestionarse adecuadamente y liberar los recursos utilizados.
- Las operaciones de persistencia deben controlar los errores y las transacciones cuando corresponda.
- Los datos transferidos entre sistemas deben conservar su significado y su estructura.
- La caché de Android debe distinguirse de la persistencia central del backend.
- Los clientes deben gestionar los errores de conexión, las respuestas inválidas y la ausencia de resultados.
- Las pruebas deben comprobar tanto las operaciones individuales como el flujo completo de integración.

---

## 2.9. Conclusión

La arquitectura del Reto 01 se basa en un backend Python con FastAPI que centraliza la comunicación entre las aplicaciones cliente, los conectores de bases de datos y los sistemas de persistencia.

La separación por capas permite mantener una lógica de negocio reutilizable, aislar las particularidades de cada sistema gestor y ofrecer una interfaz común a los clientes JavaFX, Android y Unity.

De esta forma, el sistema proporciona una base modular para la integración de datos, su almacenamiento centralizado y su consulta desde diferentes aplicaciones.

---

