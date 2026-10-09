# **OPC UA** (Unified Architecture de OPC)
OPC UA es un **estándar abierto de comunicación industrial** que permite el intercambio de información entre dispositivos, sistemas de control, máquinas, aplicaciones empresariales y plataformas en la nube. Es una tecnología **independiente del fabricante, sistema operativo y lenguaje de programación**, diseñada para integrar equipos de automatización de manera segura, confiable e interoperable.
## Objetivo
Lograr que equipos y sistemas de diferentes fabricantes puedan comunicarse utilizando un lenguaje común.
## Características Principales
- **Abierto**. Su especificación es pública y puede ser implementada por diferentes fabricantes.
- **Interoperable**. Permite la comunicación entre equipos de diferentes fabricantes.
- **Multiplataforma**. Funciona en diferentes sistemas operativos, sistemas embebidos y otros entornos.
- **Escalable**. Puede utilizarse desde sensores pequeños hasta grandes sistemas industriales.
- **Seguro**. Incorpora mecanismos de autenticación, cifrado, firmas digitales y control de acceso.
- **Orientado a objetos**. Representa los datos no solo como valores, sino también con significado, propiedades y relaciones.
- **Extensible**. Permite crear modelos de información personalizados para sectores o equipos específicos.
## Arquitectura
Basada principalmente en modelo de comunicación cliente y servidor, aunque también admite un modelo de publicación y suscripción.
#### Modelo Cliente-Servidor
Es el modelo tradicional, el cliente solicita servicios al servidor.
1. El cliente localiza un servidor.
2. Se establece una conexión o sesión entre ambos.
3. El cliente verifica la identidad y seguridad del servidor.
4. El cliente solicita datos.
5. El servidor responde con el valor solicitado.
6. Si el cliente lo requiere, puede crear una suscripción para recibir actualizaciones automáticas.
Este modelo es adecuado cuando una aplicación necesita consultar o controlar directamente un dispositivo o sistema.
**Servidor**. El servidor es la aplicación o dispositivo que proporciona información a otros sistemas. Sus funciones principales son:
- Exponer datos del proceso.
- Organizar la información mediante un espacio de direcciones.
- Gestionar alarmas, eventos e históricos.
- Aplicar políticas de seguridad.
- Responder a las solicitudes de los clientes.
**Cliente**. El cliente es la aplicación o dispositivo que se conecta al servidor para consultar, leer, escribir o supervisar información. Sus funciones principales son:
- Descubrir servidores disponibles.
- Establecer una conexión segura.
- Leer y escribir variables.
- Suscribirse a cambios de datos.
- Recibir alarmas y eventos.
#### Modelo Publisher-Suscriber (PubSub)
También se incorpora este modelo, en este modelo:
- Un publicador genera y transmite datos.
- Uno o varios suscriptores reciben esos datos.
- No es necesario que cada suscriptor solicite individualmente la información.
Este enfoque es útil cuando varios sistemas requieren los mismos datos.
## Espacio de Direcciones
Estructura organizada que representa toda la información disponible en un servidor. No se limita a mostrar variables; también puede incluir objetos, métodos, alarmas, eventos y relaciones entre elementos. De esta forma no solo se obtienen datos, sino que se comprende la estructura y el significado de la información.
#### Nodos
Los elementos dentro del espacio de direcciones se denominan nodos. Cada nodo posee un identificador único (NodeId) y atributos asociados.
## Servicios
- **Descubrimiento**. Permiten localizar servidores disponibles dentro de una red.
- **Sesión**. Permiten crear, mantener y cerrar una sesión entre cliente y servidor, una sesión representa una relación lógica entre ambos sistemas durante la comunicación.
- **Lectura y escritura**. Permiten acceder a variables del servidor ya sea para leerlos o modificarlos.
- **Suscripciones y monitoreo**. Permiten que un cliente reciba actualizaciones cuando cambia un dato, sin tener que consultar constantemente al servidor reduciendo el tráfico de red y mejorando la eficiencia de la comunicación.
- **Métodos**. Permiten ejecutar acciones definidas por el servidor como iniciar una máquina, detener la línea de producción, etc.
- **Alarmas y eventos**. Permiten informar condiciones relevantes dentro de un proceso industrial.
- **Datos históricos**. Permiten consultar información almacenada previamente.
## Seguridad
Incorpora mecanismos para proteger la información y evitar accesos no autorizados. Los principales mecanismos son:
- **Autenticación**. Verifica la identidad del usuario, cliente o aplicación.
- **Certificados digitales**. Verifica la identidad de clientes y servidores.
- **Cifrado**. Protege los datos durante su transmisión.
- **Firmas digitales.** Garantiza que los mensajes no hayan sido modificados.
- **Autorización.** Define qué operaciones puede realizar cada usuario o aplicación.
- **Políticas de seguridad.** Establecen los algoritmos y niveles de protección utilizados.
## Transporte y Comunicación
Se pueden utilizar diferentes mecanismos de transporte según la aplicación y el entorno de red. Entre los más comunes se encuentran:
- **TCP**. Utilizado en redes industriales por su eficiencia.
- **HTTPS**. Adecuado para comunicaciones basadas en tecnologías web.
- **WebSocket**.
- **MQTT o AMPQ**. Utilizados principalmente en arquitecturas PubSub e integración con servicios de nube.
La elección depende de factores como rendimiento, seguridad, tipo de red y número de dispositivos afectados.