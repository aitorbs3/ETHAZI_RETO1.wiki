# 10. Diagramas UML

## 10.1. Introducción

Los diagramas UML (Unified Modeling Language) permiten representar visualmente la estructura del sistema y las interacciones que se producen entre sus componentes. En el proyecto ETHAZI Reto 01 se utilizan para documentar la arquitectura de la solución, la organización de sus capas y el flujo de información desde las bases de datos de origen hasta los clientes que consultan los datos.

El sistema está compuesto por un backend desarrollado en Python, una API REST, una capa de acceso a datos, diferentes sistemas de persistencia y varios clientes de interacción: una aplicación de escritorio JavaFX, una aplicación móvil Android y una aplicación desarrollada en Unity.

Esta documentación incluye los siguientes diagramas:

- **Diagrama de componentes y arquitectura:** representa los módulos principales del sistema y sus dependencias.
- **Diagrama de clases:** representa los elementos lógicos del backend y las relaciones entre ellos.
- **Diagramas de secuencia:** muestran una búsqueda de estudiante y la sincronización interna de escrituras.

Los diagramas deben mantenerse actualizados cuando se produzcan cambios relevantes en la arquitectura o en la implementación.

---

## 10.2. Diagrama de arquitectura del sistema

El diagrama refleja los componentes implementados y separa las consultas a fuentes históricas de la cola de escritura local que se sincroniza con MariaDB.

```mermaid
flowchart TB
    subgraph CLIENTES["Clientes"]
        DESKTOP["JavaFX"]
        MOBILE["Android"]
        UNITY["Unity"]
    end

    subgraph BACKEND["Backend Python / FastAPI"]
        API["Routers HTTP"]
        SERVICE["StudentService"]
        REPO["StudentRepository"]
        SYNC["SyncService"]
        PENDING["PendingOperationsRepository"]
        FACTORY["ConnectorFactory"]
    end

    subgraph HISTORICAS["Fuentes históricas de solo lectura"]
        DERBY["Apache Derby"]
        H2["H2"]
        HSQL["HSQLDB"]
        ORACLE["Oracle"]
    end

    SQLITE[("SQLite<br/>alumnos, caché y cola")]
    MARIADB[("MariaDB<br/>persistencia central")]

    DESKTOP --> API
    MOBILE --> API
    UNITY --> API
    API --> SERVICE
    SERVICE --> REPO
    REPO --> SQLITE
    REPO --> FACTORY
    FACTORY --> DERBY
    FACTORY --> H2
    FACTORY --> HSQL
    FACTORY --> ORACLE
    SERVICE --> SYNC
    SYNC --> PENDING
    PENDING --> SQLITE
    SYNC --> MARIADB
```

Los endpoints `/connectors/...` consultan las bases históricas; sus operaciones son de solo lectura. `GET /students` devuelve los datos locales y la caché, mientras que una búsqueda por nombre puede consultar las fuentes históricas si no encuentra coincidencias locales. Las escrituras se guardan en SQLite junto con una operación pendiente y el servicio intenta aplicarlas en MariaDB. No existe un endpoint HTTP para iniciar la sincronización manualmente.

---

## 10.3. Diagrama de clases

El diagrama recoge las clases y los componentes de acceso a datos existentes en el backend.

```mermaid
classDiagram
    class StudentsRouter
    class StudentService {
        +get_all_students()
        +search_students_by_name(nombre)
        +create_student(student_data)
        +update_student_by_id(student_id, student_data)
        +delete_student_by_id(student_id)
    }
    class StudentRepository {
        +get_all_students()
        +get_student(student_id)
        +search_students_by_name(nombre)
        +create_student(student)
        +update_student_by_id(student_id, student)
        +delete_student_by_id(student_id)
    }
    class SyncService {
        +sincronizar_pendientes()
    }
    class PendingOperationsRepository
    class BaseConnector {
        <<abstract>>
    }
    class BaseCRUDConnector {
        <<abstract>>
    }
    class DerbyConnector
    class H2Connector
    class HSQLDBConnector
    class OracleConnector
    class MariaDBConnector
    class Student

    StudentsRouter --> StudentService : delega
    StudentService --> StudentRepository : consulta y guarda
    StudentService --> SyncService : intenta sincronizar
    StudentService --> Student : valida y devuelve
    SyncService --> PendingOperationsRepository : procesa cola
    SyncService --> MariaDBConnector : aplica cambios
    StudentRepository --> Student : mapea registros
    StudentRepository --> BaseConnector : usa factory
    BaseConnector <|-- DerbyConnector
    BaseConnector <|-- H2Connector
    BaseConnector <|-- HSQLDBConnector
    BaseConnector <|-- OracleConnector
    BaseConnector <|-- BaseCRUDConnector
    BaseCRUDConnector <|-- MariaDBConnector
```

| Elemento implementado | Responsabilidad |
| --- | --- |
| `StudentsRouter` | Expone las rutas de estudiantes mediante FastAPI. |
| `StudentService` | Aplica reglas de negocio y coordina el repositorio y la sincronización. |
| `StudentRepository` | Consulta SQLite, caché y conectores históricos; registra las escrituras locales. |
| `SyncService` y `PendingOperationsRepository` | Procesan la cola de cambios y los envían a MariaDB. |
| `BaseConnector` y conectores concretos | Definen y realizan la lectura de las fuentes históricas. |
| `MariaDBConnector` | Aplica los cambios pendientes en la base central. |
| `Student` | Modelo de datos devuelto por la API y utilizado por los servicios. |

---

## 10.4. Diagrama de secuencia: búsqueda por nombre

Este diagrama representa `GET /students?nombre=...`: se buscan primero coincidencias locales y en caché; solo si no hay resultados se consultan las fuentes históricas.

```mermaid
sequenceDiagram
    actor Usuario
    participant Cliente
    participant API as API estudiantes
    participant Servicio as StudentService
    participant Repo as StudentRepository
    participant SQLite as SQLite local y caché
    participant Factory as ConnectorFactory
    participant Fuentes as Bases históricas

    Usuario->>Cliente: Busca "Harry"
    Cliente->>API: GET /students?nombre=Harry
    API->>Servicio: search_students_by_name("Harry")
    Servicio->>Repo: search_students_by_name("Harry")
    Repo->>SQLite: Busca nombre parcial en alumnos y caché
    SQLite-->>Repo: Coincidencias locales
    alt Hay coincidencias locales
        Repo-->>Servicio: Lista de estudiantes
    else No hay coincidencias locales
        loop Cada conector histórico
            Repo->>Factory: get_connector(nombre)
            Factory->>Fuentes: Busca coincidencias por nombre
            Fuentes-->>Repo: Registros encontrados
        end
        Repo->>SQLite: Guarda resultados en caché
        Repo-->>Servicio: Lista de estudiantes
    end
    Servicio-->>API: Lista JSON
    API-->>Cliente: 200 OK
    Cliente-->>Usuario: Muestra los resultados

```

### Explicación del flujo

1. El cliente envía el nombre como parámetro de consulta.
2. El servicio valida que el texto no esté vacío y delega en el repositorio.
3. El repositorio busca en SQLite y la caché; si no encuentra datos, consulta las fuentes históricas.
4. Los resultados históricos se guardan en caché antes de devolverse como JSON.

---

## 10.5. Diagrama de secuencia: sincronización interna de escrituras

La sincronización no se inicia con una petición HTTP propia. Se intenta después de una escritura válida y también al arrancar el backend.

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
    Cliente->>API: Solicitud de escritura
    API->>Servicio: Ejecuta la operación
    Servicio->>Repo: Guarda cambio y encola operación
    Repo->>SQLite: Transacción: estudiante y operación pendiente
    SQLite-->>Repo: Confirmación local
    Repo-->>Servicio: Cambio guardado
    Servicio->>Sync: sincronizar_pendientes()
    Sync->>Cola: Lee operaciones pendientes
    Cola->>SQLite: Consulta la cola
    SQLite-->>Cola: Operaciones pendientes
    Cola-->>Sync: Devuelve operaciones
    Sync->>MariaDB: Aplica cada operación
    alt MariaDB disponible
        MariaDB-->>Sync: Operación aplicada
        Sync->>Cola: Elimina operación procesada
    else Error de conexión o escritura
        MariaDB-->>Sync: Error
        Sync->>Cola: Registra fallo y conserva operación
    end
    Servicio-->>API: Resultado local
    API-->>Cliente: Respuesta HTTP

```

### Explicación del flujo

1. El servicio escribe el cambio y la operación pendiente dentro de SQLite.
2. Intenta procesar la cola y aplicar los cambios en MariaDB.
3. Si la sincronización falla, conserva el evento para reintentar en un arranque posterior; no existe una ruta `/students/sync`.

---

## 10.6. Relación entre los diagramas y los requisitos del proyecto

| Requisito del pliego                      | Documentación asociada                               |
| ----------------------------------------- | ---------------------------------------------------- |
| **4.1–4.2.** Conectores y sistema central | Arquitectura y secuencia de sincronización interna. |
| **4.3.** Backend y API en Python          | Diagrama de arquitectura y secuencia de consulta.    |
| **4.4.** Flujo completo de datos          | Diagramas de búsqueda y sincronización interna.       |
| **4.5.** Reutilización de servicios       | Diagrama de clases y separación por capas.           |
| **4.6.** Capa de acceso a datos           | Diagrama de arquitectura y diagrama de clases.       |
| **4.10.** Modelado y diseño               | Diagramas UML de arquitectura, clases y secuencia.   |
| **4.11–4.12.** Consistencia y validación  | Secuencias de consulta y sincronización.             |

---

## 10.7. Conclusión

El modelado UML permite comprender cómo se organiza el sistema ETHAZI Reto 01, qué responsabilidad tiene cada capa y cómo circulan los datos entre los clientes, el backend y los sistemas de almacenamiento.
