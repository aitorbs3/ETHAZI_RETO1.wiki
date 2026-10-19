# 6. Documentación de la API

## 6.1. Introducción

La capa de API REST constituye la interfaz de comunicación estándar y el contrato formal entre el backend del proyecto **ETHAZI_RETO1** y las distintas aplicaciones cliente (**JavaFX**, **Android** y **Unity**). Desarrollada íntegramente con **FastAPI**, la API desacopla por completo las tecnologías de los clientes de la complejidad interna del backend, permitiendo que cualquier plataforma interactúe con el sistema mediante peticiones HTTP estándar sobre JSON.

Los objetivos principales de la API son:

* Exponer operaciones claras, predecibles y documentadas para la consulta, filtrado y gestión de la información integrada.
* Garantizar la validación estricta de los datos de entrada y salida mediante esquemas tipados (**Pydantic**).
* Centralizar la gestión de errores y excepciones devolviendo códigos de estado HTTP normalizados.
* Proveer endpoints de diagnóstico y observabilidad requeridos por las especificaciones técnicas del pliego (como la identificación del reto `R01`).
* Ofrecer documentación interactiva automatizada accesible de forma nativa sin necesidad de herramientas externas.

---

## 6.2. Estándares de Diseño y Especificación OpenAPI

La arquitectura de la API sigue rigurosamente los principios del estilo **REST (Representational State Transfer)**:

* **Stateless (Sin estado):** Cada petición HTTP procedente de los clientes contiene toda la información necesaria para ser procesada de forma independiente por el servidor.
* **Formato Uniforme:** Todas las comunicaciones de intercambio de datos se realizan exclusivamente en formato JSON.
* **Documentación Interactiva Nativa:** Gracias a las capacidades intrínsecas de FastAPI, el servidor genera de manera automática y en tiempo real la especificación OpenAPI (Swagger). Al arrancar el backend, los desarrolladores y evaluadores pueden acceder a:
* **Swagger UI:** `http://localhost:8000/docs` (permite probar todos los endpoints interactivamente).
* **ReDoc:** `http://localhost:8000/redoc` (proporciona una vista estructurada y formal de la documentación técnica).



---

## 6.3. Catálogo y Detalle de Endpoints

Los endpoints de la API se estructuran modularmente según el dominio funcional al que pertenecen:

### 6.3.1. Endpoints de Diagnóstico y Estado del Sistema

Diseñados para comprobar la operatividad del servidor backend y cumplir con los requisitos obligatorios de trazabilidad del pliego.

* **`GET /status` (o `/health`)**
* **Descripción:** Verifica que el servidor FastAPI se encuentra activo y operativo, devolviendo la clave de identificación del reto.
* **Respuesta Exitosa (`200 OK`):**
```json
{
  "status": "operativo",
  "reto": "R01",
  "version": "1.0.0"
}

```





### 6.3.2. Endpoints de Gestión y Consulta de Estudiantes

Permiten recuperar los registros procedentes de las bases de datos de origen heterogéneas (`Apache Derby`, `H2`, `HSQLDB` y `Oracle`) o de la persistencia centralizada.

* **`GET /students`**
* **Descripción:** Devuelve un listado completo de todos los estudiantes integrados en el sistema central.
* **Parámetros de consulta opcionales:** `casa` (filtra por la casa correspondiente: *Gryffindor*, *Hufflepuff*, *Slytherin*, *Ravenclaw*).
* **Respuesta Exitosa (`200 OK`):**
```json
[
  {
    "id": 1,
    "nombre": "Harry Potter",
    "casa": "Gryffindor",
    "patronus": "Ciervo",
    "origen": "derby"
  },
  ...
]

```




* **`GET /students/{dni}` (o por identificador)**
* **Descripción:** Busca y recupera la información detallada de un estudiante específico a partir de su documento identificador o DNI.
* **Parámetros de ruta:** `dni` (Cadena de texto única del alumno).
* **Respuesta Exitosa (`200 OK`):** Objeto JSON con los datos del alumno.
* **Respuesta de Error (`404 Not Found`):** Si el estudiante no existe en ninguna de las fuentes consultadas.
```json
{
  "detail": "El estudiante con DNI especificado no existe en el sistema de origen."
}

```




* **`POST /students/sync`**
* **Descripción:** Activa de forma manual la rutina de sincronización y verificación cruzada de persistencia, volcando los datos de los conectores de origen hacia los sistemas de almacenamiento central (**MariaDB** y **SQLite**).



---

## 6.4. Validación de Modelos y DTOs (Pydantic)

Para garantizar la integridad y evitar la inyección de datos incorrectos, la API utiliza esquemas de validación basados en **Pydantic** (`models/student.py`).

* Cualquier carga útil (*payload*) enviada en peticiones `POST` o `PUT` es validada automáticamente antes de llegar a la capa de servicios.
* Si un cliente envía campos con tipos de datos erróneos o ausentes, FastAPI intercepta la petición y genera de forma automática una respuesta de error enriquecida con código **`422 Unprocessable Entity`**, detallando exactamente qué campo ha fallado en la validación.

---

## 6.5. Gestión de Errores y Códigos de Estado HTTP

La API implementa un control exhaustivo de excepciones para estandarizar las respuestas ante situaciones imprevistas:

* **`200 OK` / `201 Created`:** Operaciones de lectura y escritura realizadas con éxito.
* **`400 Bad Request`:** Solicitud malformada o parámetros inválidos enviados por el cliente.
* **`404 Not Found`:** Recurso no encontrado (por ejemplo, un alumno cuyo DNI no figura en las bases de datos).
* **`422 Unprocessable Entity`:** Error de validación de esquemas Pydantic en los datos de entrada.
* **`500 Internal Server Error`:** Fallos críticos no controlados en la conexión con los conectores JDBC o caídas de los contenedores de bases de datos.

---

## 6.6. Consumo de la API por parte de los Clientes

La arquitectura REST unificada permite que los tres clientes del proyecto consuman los endpoints con total independencia tecnológica:

1. **JavaFX (Escritorio):** Realiza peticiones HTTP (utilizando librerías como `HttpClient` de Java) para poblar las tablas (`TableView`) de la interfaz gráfica y ejecutar operaciones CRUD.
2. **Android (Móvil):** Utiliza clientes HTTP (como `Retrofit` o `Ktor`) para consultar los endpoints de estudiantes, almacenando opcionalmente las respuestas en su base de datos SQLite local para habilitar la estrategia de caché *offline-first*.
3. **Unity (Interactivo):** Emplea `UnityWebRequest` para enviar el nombre del estudiante consultado por el usuario y procesar la respuesta JSON con el fin de instanciar y representar visualmente el *Patronus* asociado en la escena 3D.

---

## 6.7. Conclusión

La documentación y diseño de la API en FastAPI proporcionan un punto de conexión robusto, seguro y altamente escalable. Al estandarizar las respuestas en JSON, aplicar validación estricta mediante Pydantic y mantener una separación limpia respecto a los conectores de bases de datos, el sistema garantiza que cualquier aplicación cliente pueda interactuar de forma fluida con el núcleo de integración del proyecto **ETHAZI_RETO1**.