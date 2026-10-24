# 6. Documentación de la API

## 6.1. Introducción

La capa de API REST constituye la interfaz de comunicación estándar y el contrato formal entre el backend del proyecto **ETHAZI_RETO1** y las distintas aplicaciones cliente (**JavaFX**, **Android** y **Unity**). Desarrollada íntegramente con **FastAPI**, la API desacopla por completo las tecnologías de los clientes de la complejidad interna del backend, permitiendo que cualquier plataforma interactúe con el sistema mediante peticiones HTTP estándar sobre JSON.

Los objetivos principales de la API son:

- Exponer operaciones claras, predecibles y documentadas para la consulta, filtrado y gestión de la información integrada.
- Garantizar la validación estricta de los datos de entrada y salida mediante esquemas tipados (**Pydantic**).
- Centralizar la gestión de errores y excepciones devolviendo códigos de estado HTTP normalizados.
- Proveer endpoints de diagnóstico y observabilidad requeridos por las especificaciones técnicas del pliego (como la identificación del reto `R01`).
- Ofrecer documentación interactiva automatizada accesible de forma nativa sin necesidad de herramientas externas.

---

## 6.2. Estándares de Diseño y Especificación OpenAPI

La arquitectura de la API sigue rigurosamente los principios del estilo **REST (Representational State Transfer)**:

- **Stateless (Sin estado):** Cada petición HTTP procedente de los clientes contiene toda la información necesaria para ser procesada de forma independiente por el servidor.
- **Formato Uniforme:** Todas las comunicaciones de intercambio de datos se realizan exclusivamente en formato JSON.
- **Documentación Interactiva Nativa:** Gracias a las capacidades intrínsecas de FastAPI, el servidor genera de manera automática y en tiempo real la especificación OpenAPI (Swagger). Al arrancar el backend, los desarrolladores y evaluadores pueden acceder a:
- **Swagger UI:** `http://localhost:8000/docs` (permite probar todos los endpoints interactivamente).
- **ReDoc:** `http://localhost:8000/redoc` (proporciona una vista estructurada y formal de la documentación técnica).

---

## 6.3. Catálogo real de endpoints

La API no publica rutas para iniciar manualmente una sincronización ni para consultar `/status`. Las rutas disponibles son:

| Método y ruta | Función | Resultado normal |
| --- | --- | --- |
| `GET /health` | Comprueba que la API responde. | `200`; `{"reto":"R01","status":"ok"}` |
| `GET /students` | Lista los estudiantes locales y los que están en caché. | `200`; lista de estudiantes |
| `GET /students?nombre=Harry` | Busca por coincidencia parcial del nombre, sin distinguir mayúsculas/minúsculas. | `200`; lista de coincidencias |
| `GET /students/{student_id}` | Busca por el identificador del estudiante (UUID), no por DNI. | `200`; estudiante o `404` |
| `POST /students` | Crea un registro. El servidor genera el identificador. | `200`; estudiante creado |
| `PUT /students/{student_id}` | Modifica un estudiante existente; solo permite editar registros de Hogwarths y mantener esa casa. | `200`; estudiante actualizado |
| `DELETE /students/{student_id}` | Elimina un registro de Hogwarths. | `200`; resumen de borrado y sincronización |
| `GET /connectors/{connector}/students` | Lee todos los registros de una fuente histórica. | `200`; lista de estudiantes |
| `GET /connectors/{connector}/students/{nombre}` | Busca por nombre en una fuente histórica. | `200`; lista de coincidencias |

Los valores admitidos para `{connector}` son `derby`, `h2`, `hsqldb` y `oracle`. Las rutas históricas son de consulta: la API no ofrece CRUD sobre esas bases. `GET /students` solo admite el filtro `nombre`; un parámetro adicional `casa` se ignora y no filtra resultados. El selector de casa de JavaFX filtra la lista en el cliente.

### Ejemplos de consulta comprobados

Con Docker Compose iniciado, estos ejemplos se pueden ejecutar desde PowerShell:

```powershell
$base = "http://localhost:8000"
Invoke-RestMethod "$base/health" | ConvertTo-Json -Compress
```

Respuesta verificada:

```json
{"reto":"R01","status":"ok"}
```

Buscar por nombre:

```powershell
Invoke-RestMethod "$base/students?nombre=Harry" | ConvertTo-Json -Depth 5
```

Ejemplo de respuesta `200 OK` verificada (el identificador y los datos dependen de la base instalada):

```json
[
  {
    "id": "3b57e3cb-b023-4900-a273-eb9b6a9c8e81",
    "nombre": "Harry James Potter",
    "casa": "Gryffindor",
    "especie": "Human",
    "genero": "Male",
    "nacimiento": "1980-07-31",
    "nacionalidad": "English",
    "patronus": "Stag",
    "imagen": "https://static.wikia.nocookie.net/harrypotter/images/c/ce/Harry_Potter_DHF1.jpg"
  }
]
```

El identificador anterior corresponde al entorno comprobado; puede variar en otra instalación. Para consultar directamente una fuente histórica:

```powershell
Invoke-RestMethod "$base/connectors/derby/students/Harry" | ConvertTo-Json -Depth 5
```

En la instancia comprobada, esa petición respondió `200 OK` con una coincidencia de Harry Potter, con los mismos campos del ejemplo anterior.

La petición `GET /students?casa=Slytherin` se comprobó y devuelve la misma lista que `GET /students`: ese parámetro no está implementado como filtro.

### Ejemplos de escritura

`POST /students` recibe un objeto JSON. `nombre` es obligatorio; los demás campos son opcionales. La fecha, si se especifica, usa `AAAA-MM-DD`. No se envía `id`, porque lo genera el backend.

```powershell
$body = @{
  nombre = "Estudiante de prueba"
  casa = "Hogwarths"
  especie = "Humano"
  genero = "Otro"
  nacimiento = $null
  nacionalidad = $null
  patronus = $null
  imagen = $null
} | ConvertTo-Json

$created = Invoke-RestMethod "$base/students" -Method Post -ContentType "application/json" -Body $body
$created | ConvertTo-Json -Depth 5
```

La respuesta `200 OK` es un objeto estudiante con un `id` UUID generado y los campos enviados. Se puede utilizar ese identificador para probar la actualización y el borrado:

```powershell
$updateBody = @{
  nombre = "Estudiante de prueba actualizado"
  casa = "Hogwarths"
  especie = "Humano"
  genero = "Otro"
  nacimiento = $null
  nacionalidad = $null
  patronus = $null
  imagen = $null
} | ConvertTo-Json

$id = $created.id
$updated = Invoke-RestMethod "$base/students/$id" -Method Put -ContentType "application/json" -Body $updateBody
$updated | ConvertTo-Json -Depth 5

$deleted = Invoke-RestMethod "$base/students/$id" -Method Delete
$deleted | ConvertTo-Json -Depth 5
```

El borrado responde con `mensaje`, `student_id` y `sincronizacion`; el detalle de sincronización varía según el resultado de MariaDB. Las escrituras persisten primero en SQLite. Estos comandos modifican datos: ejecútalos solo en una instancia de prueba.

No existe `POST /students/sync`. La sincronización es interna: al crear, editar o borrar un registro, el servicio intenta enviar la operación encolada desde SQLite a MariaDB. Si MariaDB no está disponible, se conserva la operación pendiente; el backend también procesa la cola al arrancar.

---

## 6.4. Modelos y validación

Las respuestas de estudiantes contienen `id` (cadena), `nombre`, `casa`, `especie`, `genero`, `nacimiento`, `nacionalidad`, `patronus` e `imagen`. Los campos salvo `id` son opcionales en las respuestas; en la creación `nombre` es obligatorio. FastAPI valida el tipo y la forma del JSON antes de llamar al servicio. Un cuerpo o tipo incompatible produce `422`; las reglas de negocio, como un nombre vacío, responden `400`.

---

## 6.5. Códigos de respuesta observados

- **`200 OK`:** consultas correctas y escrituras completadas. Las escrituras no responden `201`.
- **`400 Bad Request`:** reglas de negocio incumplidas o conector no soportado.
- **`404 Not Found`:** identificador de estudiante inexistente.
- **`405 Method Not Allowed`:** por ejemplo, al intentar `POST /students/sync`; la operación no está registrada.
- **`422 Unprocessable Entity`:** cuerpo o valor incompatible con el modelo Pydantic.
- **`404` en `GET /status`:** esa ruta no está implementada; la comprobación correcta es `GET /health`.

La respuesta comprobada de `GET /students/no-existe` es:

```json
{"detail":"No se encontró el alumno."}
```

También se comprobó que `GET /status` responde `404` con `{"detail":"Not Found"}` y `POST /students/sync` responde `405` con `{"detail":"Method Not Allowed"}`.

---

## 6.6. Uso desde los clientes

JavaFX consulta `/health` y `/students`, y utiliza `POST`, `PUT` y `DELETE` para los registros nuevos de Hogwarths. La URL de ese cliente está fijada en `http://127.0.0.1:8000`; por ello debe ejecutarse en el mismo equipo que el backend. Android permite cambiar la URL desde **Configurar API**. Unity también tiene `http://127.0.0.1:8000` fijada y debe ejecutarse junto al backend.

---

## 6.7. Documentación interactiva

Con la API en marcha, Swagger está disponible en `http://localhost:8000/docs` y ReDoc en `http://localhost:8000/redoc`. Swagger refleja las rutas registradas por la aplicación; se puede usar para probar consultas y escrituras sin inventar endpoints.
