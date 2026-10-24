# 8. Aplicación Android

## 8.1. Introducción y descripción general

La aplicación Android constituye el componente móvil del proyecto ETHAZI_RETO1. Su finalidad es proporcionar un medio de acceso al sistema desde dispositivos móviles, permitiendo al usuario interactuar con las funcionalidades disponibles mediante una interfaz adaptada a las características de este tipo de dispositivos.

El proyecto ETHAZI_RETO1 consiste en el desarrollo de un sistema centralizado de gestión académica inspirado en el universo de Hogwarts. Dentro de esta arquitectura, la aplicación Android representa uno de los posibles puntos de acceso al sistema, complementando la aplicación de escritorio JavaFX y los servicios proporcionados por el backend.

El desarrollo de una aplicación móvil permite trasladar las funcionalidades del sistema a un entorno portátil, facilitando su utilización desde un teléfono o una tableta. Para ello, es necesario adaptar tanto la presentación de la información como los mecanismos de interacción a las particularidades de Android, teniendo en cuenta aspectos como el tamaño de la pantalla, la navegación táctil, el ciclo de vida de los componentes y la conectividad.

Android proporciona un entorno de desarrollo basado en el sistema operativo Android, sus bibliotecas y las herramientas del Android SDK. Mediante estas tecnologías es posible construir aplicaciones que gestionen interfaces gráficas, respondan a las acciones del usuario y se comuniquen con servicios externos.

Dentro de ETHAZI_RETO1, la aplicación Android debe integrarse con la arquitectura general del proyecto, manteniendo una separación clara entre la interfaz móvil, la lógica de la aplicación y los componentes responsables de procesar las operaciones y gestionar la información.

## 8.2. Objetivos de la aplicación

El desarrollo de la aplicación Android persigue una serie de objetivos relacionados con la accesibilidad, la usabilidad y la integración con el resto del sistema.

### 8.2.1. Facilitar el acceso móvil al sistema

El objetivo principal es proporcionar una interfaz que permita utilizar las funcionalidades disponibles desde un dispositivo Android.

La aplicación debe adaptar la presentación y la interacción a un entorno móvil, ofreciendo controles adecuados para pantallas táctiles y una navegación comprensible para el usuario.

### 8.2.2. Proporcionar una interfaz intuitiva

La interfaz debe permitir que el usuario comprenda fácilmente qué información está consultando y qué acciones puede realizar.

Para ello, resulta importante organizar los elementos visuales de forma coherente, utilizar textos descriptivos y proporcionar información clara sobre los resultados de las operaciones.

La usabilidad es especialmente relevante en dispositivos móviles, donde el espacio disponible es limitado y las interacciones se realizan principalmente mediante gestos y pulsaciones.

### 8.2.3. Integrar la aplicación con el backend

La aplicación móvil debe poder utilizar los servicios que el sistema pone a su disposición cuando esta integración forma parte de la implementación.

De esta manera, las operaciones y los datos pueden gestionarse desde una infraestructura común, evitando que la aplicación móvil tenga que reproducir por su cuenta toda la lógica del sistema.

Si Android y JavaFX consumen los mismos servicios, ambas aplicaciones pueden ofrecer acceso a las funcionalidades comunes del backend, aunque cada una adapte su interfaz a su propio entorno.

### 8.2.4. Separar la interfaz de la lógica de negocio

Otro objetivo es mantener una organización del código que facilite el mantenimiento y la evolución de la aplicación.

La interfaz debe encargarse principalmente de presentar información y recoger las acciones del usuario, mientras que la lógica de la aplicación debe coordinar las operaciones necesarias y los componentes de comunicación deben gestionar las solicitudes externas cuando corresponda.

Esta separación reduce el acoplamiento entre componentes y permite introducir modificaciones sin afectar innecesariamente al conjunto de la aplicación.

### 8.2.5. Facilitar futuras ampliaciones

Una arquitectura organizada permite incorporar nuevas pantallas, operaciones o servicios conforme evolucionen las necesidades del proyecto.

Asimismo, facilita la corrección de errores y la adaptación de la aplicación a futuras versiones de Android, siempre que se tengan en cuenta los requisitos de compatibilidad y las dependencias utilizadas.

## 8.3. Tecnologías y herramientas utilizadas

El desarrollo de una aplicación Android puede implicar diferentes tecnologías. Las que se enumeran a continuación deben contrastarse con la configuración real del proyecto para identificar cuáles se han utilizado efectivamente.

### 8.3.1. Android SDK

El Android Software Development Kit (SDK) proporciona las herramientas y bibliotecas necesarias para desarrollar, compilar, probar y ejecutar aplicaciones Android.

Incluye las API del sistema operativo y herramientas que permiten construir la aplicación, gestionar sus dependencias, generar paquetes de instalación y comprobar su funcionamiento en dispositivos físicos o emuladores.

El SDK también proporciona acceso a los componentes fundamentales de Android, como las actividades, los recursos, los permisos y los mecanismos de navegación.

### 8.3.2. Kotlin o Java

Kotlin y Java son lenguajes utilizados para desarrollar aplicaciones Android.

Mediante el lenguaje empleado en el proyecto se implementan las clases responsables del comportamiento de la aplicación, el procesamiento de eventos, la validación de datos y la coordinación de las operaciones.

Kotlin incorpora características como la seguridad frente a valores nulos y una sintaxis concisa, mientras que Java permite aprovechar el ecosistema tradicional de bibliotecas y herramientas de Android.

La documentación definitiva debe indicar cuál de los dos lenguajes se ha utilizado realmente en ETHAZI_RETO1.

### 8.3.3. Android Studio

Android Studio es el entorno de desarrollo integrado oficial para Android. Proporciona herramientas para editar código, configurar proyectos, gestionar dependencias, ejecutar aplicaciones y depurar su comportamiento.

También permite utilizar emuladores para probar la aplicación en diferentes configuraciones de dispositivos y versiones del sistema operativo.

Cuando se emplea en el proyecto, facilita la detección de errores durante el desarrollo y la validación del comportamiento de las distintas pantallas.

### 8.3.4. XML y diseño de interfaces

En los proyectos Android que utilizan vistas tradicionales, los archivos XML permiten definir la estructura visual de las pantallas.

Estos archivos describen elementos como botones, etiquetas, campos de texto, listas y contenedores. Posteriormente, la aplicación carga las vistas y las conecta con la lógica implementada en las clases correspondientes.

La separación entre los archivos de diseño y el código de la aplicación facilita el mantenimiento de la interfaz y permite modificar la presentación sin alterar necesariamente el comportamiento de los componentes.

Si el proyecto utiliza Jetpack Compose, la interfaz se define mediante funciones composables en lugar de depender de diseños XML tradicionales. Por tanto, debe documentarse el mecanismo que realmente utiliza la aplicación.

### 8.3.5. Gradle

Gradle es una herramienta de automatización de compilación utilizada habitualmente en proyectos Android.

Permite configurar cómo se construye la aplicación, gestionar las bibliotecas externas y definir parámetros como las versiones del SDK, las variantes de compilación y las dependencias del proyecto.

Una configuración adecuada facilita reproducir el proceso de compilación y mantener un entorno de desarrollo coherente entre los integrantes del equipo.

### 8.3.6. Comunicación HTTP y API REST

Cuando la aplicación Android consume una API REST, necesita mecanismos de comunicación HTTP para enviar solicitudes y recibir respuestas del backend.

La implementación puede apoyarse en las bibliotecas de red utilizadas por el proyecto, que se encargan de realizar las peticiones, procesar las respuestas y gestionar los posibles errores de comunicación.

La biblioteca concreta debe identificarse a partir de las dependencias y del código fuente de la aplicación.

## 8.4. Arquitectura de la aplicación

La arquitectura de una aplicación Android organiza los componentes que participan en la presentación de la información, la gestión de las acciones del usuario y la obtención de los datos.

Una separación adecuada de responsabilidades favorece la legibilidad del código, facilita las pruebas y permite mantener la aplicación a medida que se incorporan nuevas funcionalidades.

### 8.4.1. Capa de presentación

La capa de presentación contiene los elementos que el usuario ve y utiliza para interactuar con la aplicación.

Está formada por las pantallas, los componentes visuales y los elementos de navegación que permiten acceder a las funcionalidades disponibles.

Dependiendo de la tecnología empleada, esta capa puede implementarse mediante actividades, fragmentos y diseños XML, o mediante funciones composables de Jetpack Compose.

Su principal responsabilidad consiste en representar la información y mostrar el estado de la aplicación de forma comprensible.

Por ejemplo, si la aplicación necesita presentar un conjunto de registros académicos, esta capa se encarga de mostrar los resultados mediante los componentes visuales adecuados.

La presentación no debería gestionar directamente las conexiones con las bases de datos ni contener toda la lógica necesaria para ejecutar las operaciones del sistema.

### 8.4.2. Capa de lógica de presentación

Esta capa coordina el comportamiento de las pantallas y transforma las acciones del usuario en operaciones que puede ejecutar la aplicación.

Puede incluir controladores, modelos de estado o componentes como `ViewModel`, dependiendo de la arquitectura utilizada.

Entre sus responsabilidades se encuentran:

- Procesar las acciones del usuario.
- Gestionar el estado de las pantallas.
- Coordinar las solicitudes de información.
- Preparar los datos para su representación visual.
- Comunicar los resultados y errores a la interfaz.

Cuando se utiliza un `ViewModel`, es posible mantener determinados datos de presentación separados de las actividades o los fragmentos, facilitando la gestión de cambios de configuración y el mantenimiento del estado de la interfaz.

### 8.4.3. Capa de acceso a datos

La capa de acceso a datos es responsable de proporcionar a la aplicación la información que necesita para ejecutar sus funcionalidades.

Si la aplicación consume un backend mediante una API, esta capa puede incluir servicios HTTP, clientes de red, modelos de datos y componentes encargados de interpretar las respuestas.

Su objetivo es evitar que cada pantalla tenga que implementar de forma independiente las operaciones de comunicación.

Esta organización también permite centralizar aspectos como la conversión de datos, la gestión de respuestas y el tratamiento de determinados errores.

La implementación concreta dependerá de cómo se haya estructurado el proyecto y de si utiliza patrones adicionales, como el patrón Repository.

### 8.4.4. Relación entre las capas

Las diferentes capas trabajan conjuntamente para ejecutar las operaciones solicitadas por el usuario.

Cuando se realiza una acción, la interfaz comunica el evento a la lógica de presentación. Esta coordina la operación y, cuando es necesario, solicita información a la capa de acceso a datos.

Una vez obtenida la respuesta, la aplicación actualiza el estado correspondiente y presenta el resultado al usuario.

Esta separación permite modificar una pantalla sin tener que reescribir necesariamente el mecanismo de acceso a datos, siempre que se mantengan las interfaces entre los componentes.

## 8.5. Integración con el backend

La integración con el backend permite que la aplicación Android acceda a las funcionalidades y a la información gestionadas por los servicios centrales del proyecto.

Cuando esta integración se realiza mediante una API REST, la aplicación móvil actúa como cliente y el backend como proveedor de servicios.

La comunicación se establece a través de endpoints que exponen determinadas operaciones mediante solicitudes HTTP. Cada endpoint define una dirección, un método y, cuando corresponde, unos parámetros de entrada y un formato de respuesta.

Por ejemplo, una API podría ofrecer un endpoint para consultar información, otro para recuperar el estado del servicio y otros para ejecutar operaciones relacionadas con la gestión académica. Los endpoints concretos deben corresponderse con los definidos realmente en ETHAZI_RETO1.

El proceso general de integración sigue estos pasos:

1. El usuario realiza una acción desde la aplicación Android.
2. La aplicación obtiene los datos necesarios para ejecutar la operación.
3. Se valida la información antes de enviarla, cuando procede.
4. El componente de comunicación prepara y envía la solicitud HTTP al backend.
5. El backend procesa la petición y ejecuta la operación correspondiente.
6. El servidor devuelve una respuesta con los datos solicitados o con información sobre el resultado de la operación.
7. La aplicación procesa la respuesta y actualiza la interfaz para mostrar el resultado.

Esta arquitectura permite centralizar las operaciones y la gestión de la información en el backend, mientras que la aplicación móvil se concentra en ofrecer una experiencia de uso adaptada a Android.

Además, si JavaFX y Android utilizan los mismos servicios, ambas aplicaciones pueden compartir parte de la funcionalidad del sistema sin necesidad de duplicar la lógica de negocio.

La integración real debe documentarse indicando los endpoints utilizados, los métodos HTTP, los modelos de datos y el mecanismo de comunicación implementado.

## 8.6. Navegación y organización de las pantallas

La navegación es un elemento fundamental en una aplicación móvil, ya que permite al usuario desplazarse entre las diferentes secciones y acceder a las operaciones disponibles.

La estructura de navegación debe facilitar la identificación de las funcionalidades y mantener una relación coherente entre las pantallas.

En Android, la navegación puede organizarse mediante actividades, fragmentos, componentes de navegación o mecanismos equivalentes, según la arquitectura del proyecto.

Cada pantalla debe tener una responsabilidad definida y mostrar la información necesaria para la operación que representa.

Por ejemplo, una pantalla puede estar destinada a mostrar información, otra a recoger datos mediante un formulario y otra a presentar los resultados de una consulta. Estos son ejemplos de posibles funciones y no implican que todas estén implementadas en ETHAZI_RETO1.

Una navegación bien organizada debe tener en cuenta aspectos como:

- La facilidad para acceder a las diferentes secciones.
- La posibilidad de volver a la pantalla anterior cuando corresponda.
- La conservación del estado cuando sea necesario.
- La claridad de los mensajes y las acciones disponibles.
- La adaptación de los elementos visuales a diferentes tamaños de pantalla.

La documentación definitiva debería incluir las pantallas reales de la aplicación y explicar brevemente la función de cada una.

## 8.7. Gestión de eventos y ciclo de vida

A diferencia de una aplicación de escritorio convencional, Android gestiona los componentes de la aplicación teniendo en cuenta el ciclo de vida de sus pantallas y las restricciones de los dispositivos móviles.

Las actividades y otros componentes pueden pasar por diferentes estados cuando el usuario cambia de pantalla, minimiza la aplicación, vuelve a ella o cuando el sistema necesita recuperar recursos.

Por este motivo, la aplicación debe gestionar adecuadamente la creación, la reanudación, la pausa y la destrucción de sus componentes.

También es importante evitar que la lógica de la aplicación dependa exclusivamente de una instancia concreta de una pantalla, ya que esta puede recrearse durante determinados cambios de configuración.

Cuando corresponda, pueden utilizarse mecanismos de gestión de estado y componentes como `ViewModel` para conservar los datos de presentación durante estos cambios.

Asimismo, las operaciones que impliquen comunicaciones de red o cálculos prolongados deben ejecutarse de forma que no bloqueen el hilo principal de la aplicación. Si este hilo queda bloqueado durante demasiado tiempo, la interfaz puede dejar de responder y el sistema puede mostrar errores de aplicación no receptiva.

Una gestión correcta del ciclo de vida y de las operaciones asíncronas mejora la estabilidad de la aplicación y contribuye a ofrecer una experiencia de uso fluida.

## 8.8. Gestión de errores y conectividad

La aplicación Android debe contemplar los posibles errores que puedan producirse durante su ejecución, especialmente cuando necesita comunicarse con un servicio externo.

Entre las situaciones que pueden afectar al funcionamiento se encuentran la pérdida de conexión a Internet, la indisponibilidad temporal del backend, las respuestas inesperadas del servidor y los datos introducidos incorrectamente por el usuario.

La aplicación debe gestionar estos casos de manera controlada, evitando que un error recuperable provoque el cierre inesperado de la aplicación.

Cuando se produce un fallo, resulta conveniente informar al usuario mediante mensajes comprensibles y permitirle repetir la operación cuando sea apropiado.

También es importante diferenciar entre los errores de validación, los problemas de conectividad y los errores devueltos por el backend, ya que cada situación puede requerir una respuesta diferente.

Entre las medidas que pueden aplicarse se encuentran:

- Comprobar los datos antes de enviar una solicitud.
- Detectar y gestionar los errores de conexión.
- Interpretar correctamente los códigos de respuesta HTTP.
- Mostrar mensajes informativos cuando una operación no pueda completarse.
- Evitar que las solicitudes pendientes bloqueen la interfaz.
- Controlar los estados de carga y los resultados vacíos.
- Registrar información técnica útil para la depuración, evitando exponer datos sensibles.

La implementación de estas medidas debe adaptarse a las funcionalidades y a las bibliotecas utilizadas por la aplicación.

## 8.9. Seguridad y permisos

La seguridad es un aspecto relevante en cualquier aplicación móvil que intercambie información con servicios externos.

Android dispone de mecanismos de permisos que permiten controlar el acceso a determinados recursos del dispositivo. Los permisos necesarios dependen de las funcionalidades que utilice la aplicación.

Por ejemplo, una aplicación que necesite comunicarse con un backend a través de Internet debe disponer de la configuración de red correspondiente. Otras funcionalidades podrían requerir permisos adicionales, pero únicamente deben declararse si realmente son necesarios.

Cuando se realizan peticiones a una API, es importante utilizar mecanismos de comunicación adecuados y validar las respuestas recibidas.

Además, la aplicación no debe considerarse una barrera de seguridad suficiente para proteger las operaciones del sistema. El backend debe comprobar los datos recibidos, verificar los permisos del usuario y aplicar las reglas de acceso correspondientes.

Las credenciales y otros secretos sensibles no deberían incluirse directamente en el código fuente ni almacenarse de forma insegura.

La aplicación también debe evitar mostrar información interna del sistema, como detalles técnicos innecesarios, credenciales o trazas completas de errores, en los mensajes destinados al usuario final.

## 8.10. Pruebas y validación de la aplicación

Las pruebas permiten comprobar que la aplicación Android funciona correctamente y que su integración con el backend se comporta según lo esperado.

La validación debe abarcar tanto los componentes individuales como las operaciones que requieren la colaboración de varios componentes.

### 8.10.1. Pruebas de interfaz

Las pruebas de interfaz permiten comprobar que las pantallas se muestran correctamente, que los controles responden a las acciones del usuario y que la navegación funciona de manera coherente.

También permiten detectar problemas de distribución, legibilidad o interacción en diferentes tamaños de pantalla.

### 8.10.2. Pruebas funcionales

Las pruebas funcionales verifican que cada operación produzca el resultado esperado.

Se comprueba, por ejemplo, que los botones ejecuten las acciones correspondientes, que los formularios validen los datos necesarios y que los resultados se presenten correctamente.

Los casos concretos deben definirse según las funcionalidades que realmente ofrece la aplicación.

### 8.10.3. Pruebas de integración

Las pruebas de integración permiten comprobar que la aplicación se comunica correctamente con el backend.

Se debe verificar que las solicitudes se construyan de acuerdo con el contrato de la API, que los parámetros se envíen correctamente y que las respuestas se procesen de forma adecuada.

También conviene comprobar el comportamiento cuando el servidor devuelve errores o no está disponible.

### 8.10.4. Pruebas de compatibilidad y estabilidad

La aplicación debe probarse en las versiones de Android y configuraciones de dispositivo que se hayan establecido como objetivo.

Estas pruebas permiten detectar diferencias de comportamiento relacionadas con la versión del sistema operativo, la resolución de pantalla o las condiciones de conectividad.

La documentación debe registrar los casos ejecutados, el entorno de pruebas y los resultados obtenidos, sin afirmar que se han realizado pruebas que no se hayan llevado a cabo.

## 8.11. Ventajas de la aplicación Android dentro del proyecto

La incorporación de una aplicación Android aporta varias ventajas a ETHAZI_RETO1.

**Accesibilidad móvil.** Permite acceder a las funcionalidades disponibles desde dispositivos Android, sin depender exclusivamente de un ordenador.

**Adaptación al entorno móvil.** Ofrece la posibilidad de diseñar una interfaz optimizada para pantallas táctiles y para las características de los dispositivos móviles.

**Integración con los servicios centrales.** Si consume el mismo backend que el resto de los clientes, puede acceder a funcionalidades comunes y mantener una gestión centralizada de la información.

**Modularidad.** Una arquitectura bien organizada facilita la separación entre la interfaz, la lógica de presentación y el acceso a datos.

**Posibilidad de ampliación.** La estructura de la aplicación puede permitir incorporar nuevas pantallas y funcionalidades conforme evolucione el proyecto.

**Aplicación práctica de conocimientos.** Su desarrollo permite poner en práctica conocimientos de programación, diseño de interfaces, gestión de eventos, consumo de servicios y pruebas de software.

Estas ventajas dependen de las funcionalidades implementadas y de las decisiones arquitectónicas adoptadas durante el desarrollo.

## 8.12. Conclusión

La aplicación Android constituye el componente móvil de ETHAZI_RETO1 y permite ampliar las posibilidades de interacción con el sistema mediante una interfaz adaptada a dispositivos móviles.

Su desarrollo implica trabajar con las tecnologías y los mecanismos propios de Android, incluyendo la construcción de interfaces, la gestión de eventos, el ciclo de vida de los componentes, la validación de datos y el tratamiento de errores.

Cuando la aplicación se integra con el backend mediante una API, puede acceder a las funcionalidades centralizadas del sistema y presentar sus resultados de forma adaptada al usuario móvil. Esta separación permite mantener diferenciadas las responsabilidades de presentación, procesamiento y gestión de la información.

En conjunto, la aplicación Android contribuye a la arquitectura global del proyecto al proporcionar un cliente móvil complementario a las demás interfaces disponibles. Su calidad depende tanto de su funcionamiento técnico como de la claridad de la interfaz, la estabilidad de las operaciones y la correcta integración con el resto de los componentes de ETHAZI_RETO1.
