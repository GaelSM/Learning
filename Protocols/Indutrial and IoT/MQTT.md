# **MQTT** (Message Queuing Telemetry Transport)
**Protocolo de comunicación ligero**, basado en el modelo de publicación y suscripción, diseñado para intercambiar mensajes entre dispositivos, aplicaciones y servicios a través de una red. Se utiliza especialmente en entornos donde existen dispositivos con recursos limitados, conexiones inestables o necesidad de transmitir pequeñas cantidades de datos de forma eficiente.
## Objetivo
Permitir que diferentes dispositivos intercambien información de forma sencilla, rápida y con bajo consumo de ancho de banda.
## Caracterísiticas Principales
- **Ligero.** Utiliza mensajes pequeños y una estructura de comunicación simple.
- **Eficiente.** Consume poco ancho de banda y pocos recursos de procesamiento.
- **Escalable.** Permite conectar desde pocos dispositivos hasta grandes cantidades de clientes.
- **Basado en publicación y suscripción.** Los dispositivos no necesitan comunicarse directamente entre sí.
- **Asíncrono.** Los mensajes pueden enviarse sin que emisor y receptor estén conectados directamente (al mismo tiempo).
- **Flexible.** Puede emplearse en redes locales, internet, redes móviles o conexiones satelitales.
- **Compatible con IoT.** Es adecuado para sensores, actuadores y dispositivos embebidos.
- **Seguro.** puede utilizar autenticación, cifrado TLS y control de acceso.
## Arquitectura
Utiliza una **arquitectura centralizada** basada en tres elementos principales:
- **Cliente**. Dispositivo o aplicación que se conecta a un broker, este puede desempeñar uno o ambos roles:
	- Publicador. Envía mensajes a un tema.
	- Suscriptor. Recibe mensajes de uno o varios temas.
- **Broker**. Componente central, su función es recibir los mensajes enviados por los clientes y distribuirlos a los clientes que estén suscritos al tema correspondiente.
#### Temas
Los temas son una ruta o nombre que identifica un tipo de información, estos suelen organizarse de manera jerárquica.
#### Mensajes
- **Topic.** indica a qué canal o categoría pertenece el mensaje.
- **Payload.** Contiene la información transmitida en un formato específico.
- **QoS:** Define el nivel de garantía de entrega.
- **Retain.** Indica si el broker debe conservar el último mensaje.
- **Timestamp.** Puede agregarse dentro del contenido del mensaje, si la aplicación lo requiere.
## **Calidad de Servicio (QoS)**
Ofrece tres niveles de calidad de servicio. Estos niveles determinan qué tan confiable debe ser la entrega del mensaje.

| Nivel | Nombre              | Descripción                                                                                 |
| ----- | ------------------- | ------------------------------------------------------------------------------------------- |
| 0     | Como máximo una vez | Mensaje de entrega sin confirmación. Es rápido, pero puede perderse.                        |
| 1     | Al menos una vez    | El emisor recibe confirmación de recepción. El mensaje podría recibirse más de una vez.     |
| 2     | Exactamente una vez | Garantiza que el mensaje llegue una sola vez. Es confiable, pero requiere más comunicación. |