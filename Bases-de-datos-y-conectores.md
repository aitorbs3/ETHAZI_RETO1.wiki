# 5. Bases de datos y conectores

## 5.1. Introducción

La capa de bases de datos y conectores es uno de los pilares fundamentales del proyecto **ETHAZI_RETO1**. Su propósito principal es resolver el desafío de la interoperabilidad y la heterogeneidad tecnológica, permitiendo que el backend en Python se comunique de manera uniforme con sistemas de almacenamiento sumamente diversos.

El sistema debe integrar múltiples fuentes de datos de origen (pertenecientes a distintas "casas" o módulos temáticos del reto) que emplean diferentes motores gestores, tecnologías de conectividad (JDBC y drivers nativos) y modelos de persistencia (ficheros locales embebidos frente a servidores centralizados en contenedores Docker).

Los objetivos clave de esta capa son:

* Aislar las particularidades sintácticas y de conexión de cada motor gestor de bases de datos.
* Proporcionar una interfaz unificada para que la capa de servicios pueda realizar consultas sin acoplarse a un motor específico.
* Gestionar de forma segura las credenciales, rutas y parámetros de conexión mediante configuración externa (`.env`).
* Garantizar la persistencia duradera y la sincronización hacia los sistemas centrales de almacenamiento (`MariaDB` y `SQLite`).

---

## 5.2. Arquitectura de Conectores y Patrón Polimórfico

Para evitar la duplicación de código y cumplir con los principios de modularidad y separación de responsabilidades, la arquitectura de acceso a datos implementa un diseño modular basado en conectores especializados (`connectors/`) y repositorios (`repositories/`).

Cada motor de base de datos cuenta con su propio módulo conector (`derby.py`, `h2.py`, `hsqldb.py`, `oracle.py`, `mariadb.py` y `sqlite.py`). Estos módulos encapsulan:

1. La carga dinámica de los drivers necesarios (especialmente los controladores JDBC mediante puentes de Python como `JayDeBeApi` y `JPype1`).
2. La apertura y cierre seguro de conexiones y cursores mediante bloques de control de excepciones.
3. La ejecución adaptada de las sentencias SQL de consulta y extracción de registros.

---

## 5.3. Bases de Datos de Origen: Ficheros Locales y Embebidas

Las bases de datos basadas en ficheros locales representan entornos de almacenamiento autónomos que no requieren un servicio de servidor de red permanente en ejecución, facilitando la portabilidad del proyecto.

### 5.3.1. Apache Derby (Gryffindor)

* **Tecnología:** Motor relacional escrito en Java, embebido en formato de ficheros locales.
* **Características de almacenamiento:** Crea una estructura de directorios específica (`log`, `seg0`, `tmp`) junto con ficheros de control como `service.properties` y bloqueos de estado `db.lck`.
* **Conectividad:** Se comunica mediante el driver JDBC oficial de Derby utilizando la librería `JayDeBeApi`.
* **Inicialización:** Sus drivers se distribuyen de forma embebida en el proyecto dentro de `backend/drivers/derby/` (`derby.jar`, `derbyshared.jar`, `derbytools.jar`), permitiendo su gestión mediante la herramienta de consola interactiva `ij` o de forma desatendida desde el backend.

### 5.3.2. H2 Database (Hufflepuff)

* **Tecnología:** Base de datos relacional ligera en Java de alto rendimiento.
* **Características de almacenamiento:** A diferencia de Derby, H2 destaca por su simplicidad al generar un único fichero binario con la extensión `.mv.db` (por ejemplo, `hufflepuff.mv.db`).
* **Automatización:** El driver JDBC de H2 cuenta con la capacidad de crear automáticamente el archivo de base de datos y su estructura la primera vez que la aplicación establece una conexión si la ruta especificada no existe.
* **Conectividad:** Se gestiona mediante el conector local y el controlador `h2.jar` ubicado en `backend/drivers/h2/`.

### 5.3.3. HSQLDB (Slytherin)

* **Tecnología:** Sistema de gestión de bases de datos relacionales en memoria y basada en ficheros (HyperSQL).
* **Características de almacenamiento:** Utiliza un conjunto de ficheros locales (`.properties`, `.data`, `.script`) para persistir la información de las tablas asociadas a la casa Slytherin.
* **Conectividad y Herramientas:** Se integra mediante los drivers `hsqldb.jar` y la utilidad de automatización `sqltool.jar` situados en `backend/drivers/hsqldb/`, permitiendo la ejecución de scripts SQL de carga mediante parámetros en línea (*inlineRc*).

---

## 5.4. Bases de Datos de Origen Centralizadas: Contenedores Docker

### 5.4.1. Oracle Database (Ravenclaw)

* **Tecnología:** Sistema gestor de bases de datos relacional de gran escala de nivel empresarial.
* **Despliegue:** Al tratarse de un motor pesado que requiere un servidor dedicado, se ejecuta de forma aislada y controlada mediante contenedores gestionados por **Docker Compose** en el entorno de desarrollo y pruebas.
* **Conectividad:** El backend se comunica con la instancia de Oracle utilizando el conector oficial de Python para bases de datos (`oracledb`), gestionando pools de conexiones eficientes y credenciales parametrizadas.

---

## 5.5. Sistemas de Persistencia Central (Destino de Integración)

La capa de persistencia central es la encargada de almacenar de forma consolidada e integrada la información extraída de los diversos orígenes heterogéneos, asegurando que los datos perduren tras reiniciar los servicios.

* **MariaDB / MySQL:** Sistema relacional central principal desplegado mediante contenedores Docker. Alberga la estructura unificada donde se vuelcan los registros procesados por los servicios del backend.
* **SQLite (Central y Móvil):** Sistema de almacenamiento central complementario basado en un único fichero (`sqlite_reto.db`), requerido por las especificaciones del pliego. Adicionalmente, la aplicación Android implementa su propia instancia local de SQLite destinada a implementar una estrategia de caché *offline-first* para optimizar el rendimiento en dispositivos móviles.

---

## 5.6. Gestión de Drivers JDBC y Dependencias de Conexión

La interacción entre el ecosistema de Python y los conectores basados en Java (`Derby`, `H2`, `HSQLDB`) se realiza mediante un puente tecnológico compuesto por dos librerías críticas especificadas en el `requirements.txt`:

1. **`JPype1`:** Permite inicializar y controlar una Máquina Virtual de Java (JVM) directamente dentro del proceso de ejecución de Python.
2. **`JayDeBeApi`:** Actúa como interfaz estándar de Python emulando la API de bases de datos DB-API 2.0, pero enrutando las peticiones a través de los drivers JDBC de Java.

Los controladores JAR se encuentran permanentemente organizados y versionados dentro de la ruta `backend/drivers/`, garantizando la reproducibilidad del entorno en cualquier equipo sin necesidad de descargas externas.

---

## 5.7. Inicialización y Carga No Destructiva de Datos (*Bootstrapping*)

Para garantizar la integridad de los datos de prueba y cumplir con los requisitos de robustez, el backend incorpora un servicio de arranque (*bootstrap*) dotado de las siguientes características:

* **Lectura de scripts SQL originales:** Los ficheros DDL y DML de cada casa se emplean como fuente de verdad estructural.
* **Política no destructiva:** Los analizadores de scripts están programados para omitir instrucciones destructivas peligrosas como `DROP TABLE IF EXISTS` o comandos de cierre de transacción manuales (`COMMIT`), evitando el borrado accidental de información previamente integrada.
* **Verificación cruzada:** El sistema comprueba mediante metadatos si las tablas ya contienen registros, completando únicamente los identificadores ausentes o validando la consistencia entre los orígenes y los sistemas centrales (MariaDB y SQLite).

---

## 5.8. Conclusión

La capa de bases de datos y conectores del proyecto **ETHAZI_RETO1** resuelve con éxito la complejidad de un entorno heterogéneo. Mediante la combinación de drivers JDBC empaquetados, contenedores Docker para los motores pesados, persistencia basada en ficheros locales y un patrón de diseño modular en Python, el sistema ofrece una infraestructura robusta, mantenible y totalmente preparada para alimentar de información a las aplicaciones cliente JavaFX, Android y Unity.