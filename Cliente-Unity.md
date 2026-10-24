# 9. Documentación Técnica: Cliente Unity para la Representación Interactiva de Estudiantes (Reto ETHAZI)

---

## 9.1. Objetivo de la Aplicación

El cliente Unity es una aplicación interactiva diseñada para consultar información de estudiantes mediante su nombre y representar visualmente el Patronus asociado a cada uno. Su finalidad principal es ofrecer una interfaz gráfica intuitiva para facilitar la consulta de los datos obtenidos a través del sistema del reto.

En esta arquitectura, Unity actúa como cliente del backend, mientras que la gestión, el almacenamiento y la recuperación de los datos corresponden a la API y a las capas de acceso a datos del sistema. Este desarrollo cumple rigurosamente con los requisitos del apartado 4.9 del pliego técnico, abarcando la consulta de estudiantes, la representación mediante prefabs y un tratamiento robusto de errores durante la interacción del usuario.

---

## 9.2. Funcionalidades Principales

La aplicación contempla funcionalidades clave como:

- **Búsqueda por nombre:** Búsqueda de estudiantes introduciendo su nombre.
- **Consulta backend:** Consulta de información recuperada a través del backend.
- **Representación visual:** Representación visual del Patronus mediante un prefab de Unity.
- **Validación de entradas:** Validación de entradas para detectar valores vacíos o incorrectos.
- **Gestión de errores:** Completa gestión de errores que muestra mensajes claros y comprensibles ante resultados nulos o problemas de conectividad.
- **Interfaz interactiva:** Dotada de controles visuales claros para introducir datos, iniciar búsquedas y visualizar resultados, estando preparada para ejecutarse directamente durante la demostración del proyecto sin requerir modificaciones en el código fuente.

---

## 9.3. Arquitectura y Comunicación con el Sistema

Unity opera como una capa de presentación independiente del backend, encargándose de recoger las entradas del usuario, realizar peticiones y mostrar los resultados.

### Componentes de la Arquitectura

- **Usuario e interfaz de Unity:** Campo de búsqueda, botón de acción y área de mensajes.
- **Scripts de gestión de Unity:** Encargados de la validación, la ejecución de peticiones HTTP y el tratamiento de respuestas.
- **API REST desarrollada con Python:** Responsable de recibir las consultas y devolver los datos estructurados.
- **Servicios y capa de acceso a datos:** Encargados de consultar las fuentes de información originales.

> **Nota de comunicación:** La comunicación entre Unity y el backend se efectúa mediante peticiones HTTP, permitiendo modificar la interfaz libremente sin acoplar la lógica de base de datos dentro de Unity.

---

## 9.4. Organización del Proyecto

Para mantener la escalabilidad y facilitar la comprensión del código, el proyecto se estructura de forma modular en escenas, scripts y prefabs con responsabilidades diferenciadas. La estructura de referencia incluye:

- **Escenas:** `Scenes/MainScene.unity`
- **Scripts:** `Scripts/Student.cs`, `StudentList.cs`, `StudentSearch.cs`, `StudentAPI.cs`
- **Prefabs:** `Prefabs/Patronus/`
- **Recursos:** Materiales, modelos y otros recursos gráficos

---

## 9.5. Scripts y Responsabilidades

El desarrollo del cliente se apoya en clases específicas para modelar los datos y orquestar las consultas:

- **Clase `Student`:** Modela a un estudiante mediante los atributos `id`, `nombre`, `casa` y `especie`. Está marcada con el atributo `[Serializable]` para garantizar su compatibilidad con los procesos de serialización y deserialización de JSON en Unity.
- **Clase `StudentList`:** Funciona como una clase contenedora que almacena un array de objetos `student` (`public Student[] estudiantes;`), adaptando de forma óptima las respuestas JSON raíz del backend al formato que Unity espera procesar.
- **Gestión de búsquedas:** Coordina el flujo completo desde la lectura de la entrada del usuario y su validación, pasando por la petición al backend y el procesamiento de la respuesta, hasta la visualización de los datos y la instanciación del Patronus o el aviso de errores.
- **Comunicación con la API:** Administra el envío de peticiones HTTP y diferencia claramente los errores de transporte (como servidores caídos o inaccesibles) de los resultados válidos vacíos, informando al usuario con mensajes claros y libres de tecnicismos innecesarios.

---

## 9.6. Interfaz de Usuario

La interfaz está diseñada para ofrecer una experiencia fluida y transparente, integrando:

1. Campo de texto para el nombre.
2. Botón para iniciar la consulta.
3. Zonas diferenciadas para la presentación de datos y la representación visual del Patronus.
4. Área dedicada a mostrar mensajes informativos, de validación y de error.

---

## 9.7. Representación Visual mediante Prefabs

Cumpliendo con los requisitos del pliego, el Patronus de cada estudiante se representa mediante un **prefab de Unity** (un objeto reutilizable que encapsula una configuración visual y de componentes).

### Procedimiento Operativo

1. Recibir la información del estudiante.
2. Identificar el Patronus correspondiente según las reglas establecidas.
3. Instanciar el prefab correspondiente en el espacio de representación de la escena y actualizar la vista.
4. Ante una nueva búsqueda, la aplicación destruye o limpia correctamente la representación anterior para evitar la acumulación de objetos visuales obsoletos.

---

## 9.8. Flujo de Funcionamiento

El ciclo de ejecución sigue una secuencia estricta:

```
[Entrada de Nombre] ➔ [Validación] ➔ [Petición HTTP a la API] ➔ [Procesamiento de Respuesta] ➔ [Renderizado de Datos + Prefab Patronus]

```

_Si la validación o la conectividad fallan, se interrumpe el flujo y se notifica al usuario de manera adecuada._

---

## 9.9. Gestión de Errores y Validaciones

La aplicación gestiona de forma robusta situaciones críticas como:

- Campos de búsqueda vacíos o entradas inválidas.
- Estudiantes inexistentes en la base de datos.
- Caídas o inaccesibilidad del backend.
- Errores en la estructura de la respuesta JSON.
- Ausencia de un prefab configurado.

Estas comprobaciones aseguran que la aplicación permanezca siempre en un estado coherente, impidiendo que una consulta fallida muestre información desactualizada o errónea de búsquedas anteriores.

---

## 9.10. Instalación y Ejecución

Para garantizar una evaluación exitosa y sin imprevistos durante la demostración, el entorno requiere:

- Tener instalada una versión compatible del editor de Unity.
- Contar con el proyecto completo con sus recursos y scripts.
- Tener el backend en Python configurado y en ejecución con un endpoint funcional.
- Definir correctamente los parámetros de conexión (evitando confusiones con direcciones `localhost` en entornos distribuidos o aislados).

---

## 9.11. Plan de Pruebas

El plan de verificación contempla casos de prueba específicos para:

- Consultas válidas.
- Nombres inexistentes.
- Campos vacíos.
- Desconexiones del backend.
- Ausencia de prefabs.
- Ejecuciones de búsquedas consecutivas.
- Comprobaciones de funcionamiento directo sin requerir ediciones de código fuente.

---

## 9.12. Cumplimiento de los Requisitos del Pliego

La implementación satisface plenamente las exigencias del apartado 4.9 del pliego técnico, aportando evidencias tangibles en:

- Consulta por nombre.
- Instanciación de prefabs para el Patronus.
- Claridad de los mensajes de error.
- Estructuración modular del proyecto.
- Clara separación de responsabilidades entre modelo, API e interfaz.
- Viabilidad de ejecución directa de la compilación.

---

## 9.13. Conclusión

El cliente Unity desarrollado ofrece una pasarela interactiva sólida y eficiente para consultar la información de los estudiantes del sistema ETHAZI. La clara separación entre capas y el uso de modelos serializables y prefabs garantizan un código mantenible, escalable y robusto ante situaciones de error, consolidando una integración fluida y coherente con el backend del proyecto.
