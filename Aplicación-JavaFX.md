# 7. Aplicación JavaFX

## 7.1. Introducción y descripción general

La aplicación JavaFX constituye la interfaz gráfica de escritorio del proyecto ETHAZI_RETO1. Su función principal es proporcionar un entorno visual mediante el cual los usuarios puedan interactuar con las funcionalidades del sistema de una manera clara, organizada e intuitiva.

El proyecto tiene como objetivo desarrollar un sistema centralizado de gestión académica inspirado en el universo de Hogwarts. Dentro de esta arquitectura, la aplicación JavaFX representa la capa de presentación, es decir, la parte del sistema que permite mostrar información al usuario, recoger sus acciones y facilitar el acceso a las operaciones disponibles.

La utilización de una interfaz gráfica permite abstraer al usuario de los detalles técnicos relacionados con la ejecución de consultas, la gestión de los datos o la comunicación entre los distintos componentes del sistema. En lugar de tener que ejecutar instrucciones manualmente o acceder directamente a los sistemas de almacenamiento, el usuario puede interactuar con los elementos visuales proporcionados por la aplicación.

JavaFX es una tecnología del ecosistema Java diseñada para desarrollar aplicaciones con interfaces gráficas. Ofrece componentes visuales, mecanismos de gestión de eventos, herramientas de diseño y opciones de personalización que permiten construir aplicaciones de escritorio estructuradas y mantenibles.

En ETHAZI_RETO1, la aplicación JavaFX debe entenderse como un componente integrado en una solución más amplia, no como un sistema independiente. Su funcionamiento depende de la comunicación con las capas responsables de procesar las operaciones y gestionar la información, cuando estas funcionalidades están implementadas en el backend.

## 7.2. Objetivos de la aplicación

El desarrollo de la aplicación JavaFX persigue varios objetivos relacionados con la usabilidad, la organización del código y la integración con el resto del proyecto.

### 7.2.1. Facilitar la interacción con el sistema

El primer objetivo consiste en proporcionar una interfaz que permita acceder a las funcionalidades disponibles sin necesidad de conocer los detalles internos de la implementación.

La interfaz gráfica actúa como intermediaria entre el usuario y el sistema. Los controles visuales permiten introducir información, seleccionar opciones, ejecutar acciones y consultar los resultados de las operaciones.

### 7.2.2. Centralizar el acceso a las funcionalidades

La aplicación permite reunir en un mismo entorno las distintas operaciones que ofrece el sistema. De esta manera, el usuario dispone de un punto de acceso común desde el que utilizar las funcionalidades implementadas.

La organización de estas operaciones en ventanas, vistas o secciones facilita la navegación y evita que el usuario tenga que recurrir a diferentes herramientas para realizar tareas relacionadas.

### 7.2.3. Separar la interfaz de la lógica de negocio

Otro objetivo importante es evitar que la presentación visual contenga toda la lógica del sistema.

La interfaz debe encargarse principalmente de mostrar información y recoger las acciones del usuario. El procesamiento de las operaciones y la gestión de los datos deben delegarse en los componentes correspondientes.

Esta separación permite modificar el diseño visual sin tener que reescribir necesariamente la lógica de negocio, así como evolucionar el backend sin reconstruir toda la interfaz, siempre que se mantengan las interfaces de comunicación entre los componentes.

### 7.2.4. Facilitar el mantenimiento y la ampliación

Una estructura organizada permite incorporar nuevas funcionalidades, corregir errores y modificar componentes existentes con menor impacto sobre el resto de la aplicación.

La modularidad resulta especialmente importante en un proyecto académico de estas características, ya que permite distribuir el desarrollo en diferentes componentes y trabajar sobre ellos de forma más ordenada.

## 7.3. Tecnologías y herramientas utilizadas

La aplicación se desarrolla utilizando tecnologías del ecosistema Java. Cada una de ellas desempeña una función específica dentro de la construcción y ejecución de la interfaz gráfica.

### 7.3.1. Java

Java es el lenguaje de programación utilizado para implementar las clases de la aplicación y gestionar su comportamiento.

Mediante Java se pueden definir los controladores, procesar los eventos de los componentes gráficos, validar los datos introducidos por el usuario y coordinar las operaciones necesarias para comunicarse con otros componentes del sistema.

Además, el uso de Java permite mantener una coherencia tecnológica con otros componentes del proyecto que también puedan estar desarrollados en este lenguaje.

### 7.3.2. JavaFX

JavaFX proporciona los elementos necesarios para construir la interfaz gráfica de la aplicación.

Entre sus principales características se encuentran:

- **Controles visuales:** botones, etiquetas, campos de texto, tablas, listas y otros componentes de interacción.
- **Gestión de eventos:** permite responder a acciones como pulsaciones de botones, selección de elementos o introducción de información.
- **Organización de componentes:** facilita la distribución de los elementos visuales mediante contenedores y estructuras de diseño.
- **Personalización visual:** permite adaptar la apariencia de la aplicación a través de estilos y propiedades de los componentes.
- **Integración con Java:** facilita la conexión entre la interfaz gráfica y las clases que implementan el comportamiento de la aplicación.

Estas características permiten desarrollar una interfaz organizada y separar la representación visual de las operaciones que se ejecutan cuando el usuario interactúa con ella.

### 7.3.3. FXML

FXML es un formato basado en XML que permite definir declarativamente la estructura de una interfaz JavaFX.

Cuando se utiliza, los elementos visuales pueden describirse en archivos independientes de las clases Java. Posteriormente, JavaFX carga estos archivos y construye la vista correspondiente.

Esta separación ofrece varias ventajas:

- Permite distinguir el diseño de la interfaz de la lógica de control.
- Facilita la lectura y modificación de las vistas.
- Favorece la organización del proyecto en archivos con responsabilidades específicas.
- Permite utilizar herramientas de diseño compatibles con JavaFX.

El uso de FXML debe confirmarse en la implementación concreta del proyecto, ya que JavaFX también permite construir interfaces directamente mediante código Java.

### 7.3.4. CSS

JavaFX permite utilizar hojas de estilo CSS para personalizar la apariencia de los componentes gráficos.

Mediante CSS es posible modificar propiedades visuales como colores, tipografías, fondos, bordes, márgenes y otros aspectos de presentación compatibles con JavaFX.

La separación de los estilos respecto al código de control facilita mantener una apariencia visual coherente y realizar cambios estéticos sin alterar la lógica de funcionamiento.

La utilización de hojas CSS dependerá de cómo se haya desarrollado la interfaz del proyecto.

## 7.4. Arquitectura interna de la aplicación

Para comprender el funcionamiento de JavaFX dentro de ETHAZI_RETO1, es importante distinguir las responsabilidades de los diferentes componentes que intervienen en la aplicación.

Conceptualmente, la arquitectura puede dividirse en una capa de presentación, una capa de control y una capa de comunicación con los servicios externos, si esta última forma parte de la implementación.

### 7.4.1. Capa de presentación

La capa de presentación está formada por los elementos gráficos que se muestran al usuario.

Su responsabilidad es representar visualmente la información y proporcionar los controles necesarios para interactuar con el sistema.

Entre los elementos que pueden formar parte de esta capa se encuentran las ventanas, los formularios, los botones, las tablas de datos, las etiquetas informativas y los componentes de navegación.

Esta capa debe centrarse en la representación de la información y evitar asumir responsabilidades que corresponden al procesamiento de negocio o al acceso a los datos.

Por ejemplo, una tabla puede mostrar los registros obtenidos del backend, pero no debería encargarse de gestionar directamente las conexiones con las bases de datos.

### 7.4.2. Capa de control

La capa de control coordina las acciones que se producen cuando el usuario interactúa con la interfaz.

En JavaFX, esta responsabilidad puede implementarse mediante clases controladoras asociadas a las vistas. Los controladores reciben los eventos, obtienen los valores introducidos en los formularios, realizan las validaciones correspondientes y solicitan la ejecución de las operaciones necesarias.

Por ejemplo, cuando el usuario pulsa un botón para consultar información, el controlador puede recoger los parámetros de búsqueda, invocar el componente encargado de realizar la consulta y actualizar la interfaz con el resultado.

La capa de control sirve, por tanto, como enlace entre la presentación visual y los componentes que procesan las operaciones.

### 7.4.3. Capa de comunicación

Cuando la aplicación JavaFX utiliza una API para comunicarse con el backend, resulta conveniente disponer de componentes responsables de realizar las peticiones y procesar las respuestas.

Esta capa evita que cada controlador tenga que implementar de manera independiente todos los detalles de la comunicación.

Sus responsabilidades pueden incluir:

- Construir las solicitudes dirigidas al backend.
- Enviar los datos necesarios para ejecutar una operación.
- Recibir y procesar las respuestas.
- Gestionar los errores de comunicación.
- Convertir los datos recibidos en objetos que puedan utilizarse en la interfaz.

Esta organización reduce el acoplamiento entre la interfaz y los servicios externos, y facilita la modificación del mecanismo de comunicación.

### 7.4.4. Relación entre las capas

Las capas anteriores trabajan de manera coordinada. La presentación recoge la interacción del usuario, el controlador interpreta la acción y, cuando es necesario, utiliza la capa de comunicación para solicitar una operación al backend.

Una vez recibida la respuesta, el controlador coordina la actualización de la vista para mostrar la información o comunicar el resultado de la operación.

La separación de responsabilidades contribuye a que el código sea más comprensible, facilita la detección de errores y permite modificar una parte de la aplicación sin afectar innecesariamente a las demás.

## 7.5. Integración con el backend

La integración con el backend es uno de los aspectos más relevantes de una aplicación de escritorio que forma parte de una arquitectura distribuida.

En ETHAZI_RETO1, el backend concentra las operaciones que requieren procesamiento y acceso a la información del sistema. La aplicación JavaFX puede actuar como cliente de estos servicios, proporcionando una interfaz desde la que solicitar operaciones y mostrar sus resultados.

Cuando esta integración se realiza mediante una API REST, la comunicación se lleva a cabo a través de peticiones HTTP dirigidas a los endpoints definidos por el backend.

Cada endpoint representa una operación o un recurso accesible mediante una URL y un método HTTP. Por ejemplo, una petición GET suele utilizarse para consultar información, mientras que POST puede emplearse para enviar datos o solicitar la creación de un recurso, según el contrato de la API.

El procedimiento general de integración sería el siguiente:

1. El usuario realiza una acción desde la interfaz gráfica.
2. El controlador obtiene los datos necesarios y comprueba que sean válidos.
3. El componente de comunicación prepara y envía la petición al endpoint correspondiente.
4. El backend recibe la solicitud y ejecuta la operación solicitada.
5. El backend devuelve una respuesta con el resultado de la operación o la información del error.
6. La aplicación JavaFX procesa la respuesta y actualiza la interfaz para informar al usuario.

Este modelo permite mantener separadas las responsabilidades de presentación y procesamiento. Además, el backend puede centralizar la interacción con los sistemas de almacenamiento y gestionar las reglas de negocio comunes a los diferentes clientes del sistema.

No obstante, el mecanismo concreto de integración debe corresponderse con el que realmente se haya implementado en ETHAZI_RETO1.

## 7.6. Flujo de funcionamiento de una operación

Para comprender mejor la relación entre la interfaz y el backend, puede analizarse el funcionamiento de una operación genérica de consulta de información.

En primer lugar, el usuario accede a la sección correspondiente de la aplicación e introduce los datos necesarios para realizar la consulta. A continuación, pulsa el botón asociado a esa acción.

El controlador recibe el evento generado por el botón y obtiene los valores introducidos. Antes de continuar, puede comprobar que los campos obligatorios estén completos y que los datos tengan el formato esperado.

Si la operación requiere consultar información del backend, el controlador solicita la ejecución de la petición a través del componente de comunicación. Este componente envía la solicitud y espera la respuesta del servicio.

Cuando el backend devuelve los datos, la aplicación procesa el resultado y actualiza los elementos gráficos correspondientes. La información puede mostrarse en una tabla, una lista, un formulario o cualquier otro componente adecuado para la vista.

Si la solicitud falla, la aplicación debe gestionar el error y comunicarlo de forma comprensible, evitando mostrar información técnica innecesaria al usuario final.

Este flujo representa un ejemplo conceptual del funcionamiento de la integración. Los detalles concretos dependerán de las operaciones y los componentes implementados en el proyecto.

## 7.7. Gestión de eventos y actualización de la interfaz

JavaFX utiliza un modelo de eventos que permite ejecutar acciones como respuesta a las interacciones del usuario.

Un evento puede generarse al pulsar un botón, seleccionar un elemento, modificar un campo de texto o realizar cualquier otra acción que tenga asociado un comportamiento.

Los controladores definen cómo debe reaccionar la aplicación ante estos eventos. De esta forma, cada componente gráfico puede tener asociada una operación concreta.

Por ejemplo, un botón de búsqueda puede iniciar una consulta, mientras que un botón de limpieza puede restablecer los campos de un formulario.

La actualización de la interfaz debe realizarse de manera controlada. En JavaFX, los cambios sobre los componentes gráficos deben gestionarse desde el JavaFX Application Thread. Por este motivo, las operaciones que puedan tardar en completarse, como determinadas peticiones de red, no deberían bloquear el hilo encargado de mantener la interfaz receptiva.

Para evitarlo, pueden utilizarse mecanismos de ejecución asíncrona, como `Task`, `Service` o un ejecutor de tareas, según las necesidades de la aplicación.

Una gestión adecuada de los eventos mejora la experiencia de usuario, evita bloqueos innecesarios y contribuye a que la aplicación responda correctamente durante las operaciones.

## 7.8. Validación de datos y tratamiento de errores

La validación de datos es necesaria para reducir los errores provocados por entradas incorrectas y mejorar la fiabilidad de las operaciones.

La aplicación puede realizar comprobaciones antes de enviar una solicitud al backend. Entre ellas se encuentran verificar que los campos obligatorios estén completos, comprobar formatos y validar restricciones básicas de los valores introducidos.

Sin embargo, la validación de la interfaz no sustituye a las comprobaciones que debe realizar el backend. Los servicios deben verificar de forma independiente los datos recibidos y aplicar las reglas de negocio correspondientes.

También es necesario contemplar situaciones en las que una operación no pueda completarse correctamente. Algunos ejemplos son los errores de conexión, las respuestas inesperadas del servidor, los datos no válidos o la ausencia de resultados.

Un tratamiento adecuado de los errores debe permitir:

- Informar al usuario de lo ocurrido mediante mensajes claros.
- Evitar que la aplicación termine inesperadamente ante un fallo recuperable.
- Registrar información técnica útil para la depuración cuando corresponda.
- Restaurar el estado de la interfaz cuando sea necesario.
- Evitar que una operación fallida se presente como si hubiera finalizado correctamente.

Estas medidas mejoran la robustez del sistema y facilitan su mantenimiento.

## 7.9. Seguridad y separación de responsabilidades

La aplicación JavaFX forma parte de un sistema que puede manejar información académica y otros datos gestionados por el backend. Por ello, es importante que las responsabilidades de seguridad estén correctamente distribuidas.

La interfaz puede realizar validaciones iniciales para mejorar la experiencia de usuario, pero no debe considerarse un mecanismo de seguridad suficiente por sí solo. El backend debe verificar las solicitudes recibidas, controlar los permisos y aplicar las restricciones necesarias antes de ejecutar las operaciones.

Asimismo, cuando la aplicación utiliza una API, debe evitar almacenar credenciales o secretos sensibles directamente en el código fuente y debe utilizar mecanismos de comunicación y autenticación adecuados para el entorno de ejecución.

La separación entre JavaFX y el backend también permite centralizar determinadas comprobaciones y reducir la duplicación de lógica entre diferentes interfaces o clientes.

## 7.10. Pruebas y validación de la aplicación

La validación de la aplicación JavaFX debe comprobar tanto el comportamiento de la interfaz como su integración con los componentes externos.

Las pruebas funcionales permiten verificar que los controles ejecuten las acciones esperadas y que los datos se presenten correctamente.

Las pruebas de integración permiten comprobar que las solicitudes enviadas al backend sean correctas y que las respuestas se procesen de forma adecuada.

También resulta conveniente comprobar el comportamiento de la aplicación ante situaciones anómalas, como campos incompletos, respuestas sin resultados, errores del servidor o problemas de conectividad.

Entre los aspectos que deberían verificarse se encuentran:

- La carga correcta de las vistas.
- El funcionamiento de los controles interactivos.
- La validación de los datos introducidos.
- La correcta ejecución de las operaciones disponibles.
- La actualización de la interfaz después de recibir una respuesta.
- El tratamiento de los errores recuperables.
- La capacidad de mantener la interfaz receptiva durante las operaciones externas.

La documentación de estas pruebas debe reflejar los casos ejecutados realmente y los resultados obtenidos durante la validación.

## 7.11. Ventajas de utilizar JavaFX en el proyecto

La elección de JavaFX proporciona diversas ventajas para el desarrollo de una aplicación de escritorio.

**Integración con Java.** Permite aprovechar el lenguaje y las herramientas del ecosistema Java para desarrollar la interfaz y su comportamiento.

**Separación de responsabilidades.** La combinación de vistas, controladores y componentes de comunicación facilita organizar el código y reducir el acoplamiento entre sus partes.

**Flexibilidad visual.** Los controles, los contenedores de diseño y las hojas de estilo permiten adaptar la interfaz a las necesidades del proyecto.

**Mantenibilidad.** Una estructura modular facilita corregir errores, ampliar funcionalidades y modificar el diseño.

**Integración con servicios externos.** JavaFX puede actuar como cliente de una API, lo que permite utilizar la interfaz de escritorio para acceder a funcionalidades proporcionadas por el backend.

Estas ventajas dependen de que la aplicación se diseñe siguiendo buenas prácticas de programación y de que la integración entre los componentes esté correctamente implementada.

## 7.12. Conclusión

La aplicación JavaFX representa la capa de presentación de ETHAZI_RETO1 y proporciona el entorno gráfico desde el que los usuarios pueden interactuar con las funcionalidades del sistema.

Su desarrollo permite aplicar conocimientos de programación orientada a objetos, interfaces gráficas, gestión de eventos, validación de datos y comunicación entre componentes. Además, su integración con el backend permite separar la interacción visual del procesamiento de las operaciones y de la gestión de la información.

Una organización adecuada de las vistas, los controladores y los componentes de comunicación favorece la legibilidad del código, facilita las tareas de mantenimiento y permite ampliar la aplicación de forma progresiva.

En definitiva, JavaFX aporta el componente visual necesario para ofrecer una experiencia de uso accesible y estructurada, mientras que su integración con la arquitectura general del proyecto contribuye a construir una solución modular y coherente.
