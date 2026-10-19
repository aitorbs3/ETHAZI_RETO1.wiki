# 4. Backend Python

## 4.1. Introducción

El backend del proyecto Reto 01 constituye el núcleo central del sistema de integración de datos. Desarrollado íntegramente en Python utilizando **FastAPI**, su función principal es actuar como puente inteligente entre las bases de datos de origen heterogéneas y las aplicaciones cliente (JavaFX, Android y Unity).

El backend se ha diseñado siguiendo un patrón de arquitectura modular multicapa (patrón Repositorio y Servicio), lo que permite desacoplar la lógica HTTP, la lógica de negocio, el acceso a datos mediante conectores específicos y los sistemas de persistencia centralizada (MariaDB y SQLite).

Los objetivos principales del backend son:

* Exponer una interfaz API REST documentada y estandarizada.
* Gestionar las conexiones y consultas polimórficas hacia los distintos motores de bases de datos (`Apache Derby`, `HSQLDB`, `H2` y `Oracle`).
* Aplicar transformaciones, validaciones y reglas de negocio sobre los datos recuperados.
* Consolidar la información en los sistemas de almacenamiento central.
* Garantizar la observabilidad y el diagnóstico mediante endpoints específicos requeridos por el pliego.

---

## 4.2. Estructura de directorios del backend

El código fuente del servidor se organiza dentro de la carpeta `backend/` de acuerdo con una estructura clara y separada por responsabilidades:

```text
backend/
 ├── api/                 # Enrutadores HTTP y definición de endpoints de FastAPI
 ├── connectors/          # Conectores específicos para cada motor de base de datos
 ├── database/            # Almacenamiento local de ficheros y bases SQLite del sistema
 ├── drivers/             # Controladores JDBC empaquetados en formato JAR (Derby, H2, HSQLDB)
 ├── models/              # Modelos de validación, esquemas DTOs y estructuras Pydantic
 ├── repositories/        # Capa de acceso a datos y consultas de persistencia
 ├── services/            # Lógica de negocio, sincronización y servicios reutilizables
 ├── tests/               # Pruebas unitarias y de integración para cada conector
 ├── utils/               # Funciones auxiliares y gestores de configuración (.env)
 ├── Dockerfile           # Instrucciones para la contenerización del servicio con Docker
 └── requirements.txt     # Dependencias de Python necesarias para el funcionamiento

```

Cada subdirectorio encapsula un dominio funcional preciso, facilitando la mantenibilidad, el desarrollo colaborativo en equipo y la realización de pruebas independientes.

---

## 4.3. Capa de API y Endpoints (FastAPI)

Constituye el punto de entrada HTTP de la aplicación. Gestiona las solicitudes de los clientes de manera estructurada y limpia utilizando **FastAPI** y validación automática mediante esquemas **Pydantic**.

### Responsabilidades principales:

* Recibir las peticiones HTTP (`GET`, `POST`, etc.) provenientes de JavaFX, Android y Unity.
* Validar automáticamente los parámetros de entrada y los cuerpos de solicitud.
* Invocar los servicios correspondientes de la capa de negocio.
* Devolver respuestas JSON estructuradas con códigos de estado HTTP estándar.
* Gestionar los errores de forma controlada (lanzando excepciones HTTP normalizadas como `404 Not Found` o `422 Unprocessable Entity`).
* Exponer endpoints de diagnóstico y estado, incluyendo el identificador obligatorio `R01`.

Ejemplo esquemático del punto de entrada principal (`main.py`):

```python
from fastapi import FastAPI
from api.health import router as health_router
from api.students import router as students_router

app = FastAPI(
    title="R01 - Sistema de Interconexión de Datos",
    description="API para la integración de bases de datos heterogéneas.",
    version="1.0.0"
)

app.include_router(health_router)
app.include_router(students_router)

```

---

## 4.4. Capa de Servicios y Lógica de Negocio

Los servicios contienen la lógica funcional reutilizable del sistema. Su objetivo principal es desacoplar por completo los endpoints HTTP de los detalles de bajo nivel de los conectores de bases de datos.

### Funciones clave:

* Orquestar el flujo de operaciones (por ejemplo, buscar un alumno en los conectores de origen y sincronizarlo con el sistema central).
* Aplicar transformaciones y validaciones de negocio sobre los datos obtenidos.
* Gestionar excepciones de negocio y asegurar que los recursos de las conexiones se liberen correctamente.
* Evitar la duplicación de código entre distintas consultas equivalentes de los clientes.

---

## 4.5. Capa de Acceso a Datos y Repositorios

La capa de repositorios actúa como intermediaria entre los servicios y los conectores específicos. Su propósito es abstraer las consultas SQL y la recuperación de registros, aislando al resto de la aplicación de las peculiaridades de cada motor gestor.

Gracias al uso de interfaces unificadas o factorías de conectores, la capa de servicios puede invocar operaciones de consulta sin necesidad de conocer si el origen de datos proviene de Derby, H2, HSQLDB u Oracle.

---

## 4.6. Conectores heterogéneos y persistencia central

El backend implementa conectores especializados para cada entorno:

* **Bases de datos de origen:**
* *Apache Derby* (mediante controladores JDBC y `JayDeBeApi`).
* *H2 Database* (mediante puente JDBC).
* *HSQLDB* (mediante utilidades `SqlTool` y drivers embebidos).
* *Oracle Database* (mediante el conector oficial de Python `oracledb`).


* **Persistencia central:**
* *MariaDB* y *SQLite central*, encargadas de consolidar e integrar la información recogida de los orígenes para asegurar su durabilidad tras reiniciar los servicios.



---

## 4.7. Configuración, entorno y dependencias

Para garantizar la portabilidad y la seguridad, la configuración del backend se gestiona mediante factores externos:

* **Variables de entorno (`.env`):** Las rutas de bases de datos de ficheros, credenciales de Oracle/MariaDB y puertos se definen de forma externa y nunca se incrustan directamente en el código fuente (excluidas mediante `.gitignore`).
* **Dependencias (`requirements.txt`):** El entorno de Python incluye librerías esenciales como `fastapi`, `uvicorn`, `pydantic`, `python-dotenv`, `JayDeBeApi` y `JPype1` para asegurar la comunicación fluida con los drivers Java.

---

## 4.8. Consideraciones técnicas y pruebas

Para mantener la robustez del backend, se han tenido en cuenta los siguientes aspectos técnicos:

* **Gestión de recursos:** Uso sistemático de bloques de control y cierres de cursores/conexiones para evitar fugas de memoria o bloqueos en ficheros locales.
* **Pruebas unitarias (`tests/`):** Cada conector cuenta con scripts de prueba específicos (como `test_derby.py`, `test_h2.py`, etc.) que permiten validar de forma aislada la conexión, la creación automática de estructuras y la correcta recuperación de registros.
* **Trazabilidad:** Implementación de registros de logs para monitorizar el estado de arranque y los posibles errores de comunicación.

---

## 4.9. Conclusión

El backend en Python con FastAPI proporciona una base sólida, modular y escalable para el proyecto Reto 01. Su diseño multicapa permite aislar con éxito la complejidad de los diferentes motores de bases de datos heterogéneas, ofreciendo a las aplicaciones cliente (JavaFX, Android y Unity) una API REST limpia, segura y estandarizada para la integración y consulta centralizada de la información.