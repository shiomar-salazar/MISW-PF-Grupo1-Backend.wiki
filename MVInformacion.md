# Vista de Información

### Modelo Flujo De Datos E Información
El modelo presentado permite visualizar de forma global los flujos de información que harán parte de nuestro sistema según el alcance definido con base a las diferentes Historias de usuario detalladas y priorizadas de nuestro backlog [Backlog de Historias de Usuario](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/wiki/BacklogHU).

![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/110913673/9883162e-dfe8-42b9-8d05-c7f1b2348fe9)

[Enlace para Imagen ampliada](https://uniandes-my.sharepoint.com/:i:/g/personal/s_salazarc_uniandes_edu_co/Eeo-jxEsvdtJvnL5-9S8jDsBEzkxj6BfFyJaBHbZrq606A?e=vpdmcV)

#### Flujo seleccionado

Adicional a esto, con el fin de identificar las diferentes tácticas de arquitectura y patrones de diseño seleccionados para dar respuesta a los ASR’s que guiaran los experimentos del proyecto [ASR escogidos](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/wiki/ASR_S4y5), nos enfocaremos en el flujo especifico en el que un usuario de la Aplicación Móvil de Sport App hace el registro de eventos deportivos y registro de Alarmas de Accidente, y el sistema se encarga de la propagación de las notificaciones a los diferentes interesados.

![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/110913673/accbe794-07a6-4046-998d-7c8cb2352c5a)

### Tácticas Utilizadas

* **Táctica Monitor** para de la detección de fallas y favorecer la **Disponibilidad**.
* **Táctica Ping – Echo** para de la detección de fallas y favorecer la **Disponibilidad**.
* **Táctica Redundancia Activa** para la preparación/reparación de fallas y favorecer la **Disponibilidad** y **Latencia**.
* **Táctica Reconfiguración** para la preparación/reparación de fallas y favorecer la **Disponibilidad**.
* **Táctica Balanceo de Carga** para la distribución de carga y favorecer **Disponibilidad** y **Latencia**.
* **Táctica Procesamiento Asíncrono** para el manejo de eventos y favorecer la **Disponibilidad**.
* **Táctica Publicación/Suscripción** para el manejo de eventos y favorecer la **Disponibilidad**.
* **Táctica Priorización de Eventos** para el manejo de eventos y favorecer la **Disponibilidad**.
* **Táctica Reintentos de Eventos** para el manejo de errores/tolerancia a fallos y favorecer la **Disponibilidad**.


### Patrones Utilizados

* **Bajo acoplamiento:** El flujo de envio de notificaciones permite un acoplamiento mínimo entre los diferentes componentes, ya que implementa procesamiento asíncrono a través del uso de colas de mensajería.  
* **Alta cohesión y Principio de Responsabilidad Única:** Cada componente del sistema se encarga de suministrar funcionalidades que están asociadas entre sí y hacen parte de un mismo objetivo, es decir tienen una única razón para cambiar. Por ejemplo, el componente Gestor Eventos Deportivos expone las funcionalidades asociadas con la gestión de eventos deportivos nomas, como lo es el registro y envio de eventos deportivos; si se llegase a necesitar otro tipo de funcionalidad asociada con eventos deportivos es en este componente que se agregaría.
* **Patrón Fachada y Principio de Abierto/Cerrado:** Como se puede visualizar en el diagrama, la implementación del API Gateway ofrece un único punto de entrada a las diferentes funcionalidades del sistema y si se desease extender o agregar nuevas funcionalidades, no habría afectación ya que las funcionalidades existentes seguirían siendo las mismas (sus firmas no cambian).
* **Singleton:** Este patrón de diseño se puede visualizar en los diferentes componentes del sistema, como los son Gestor Eventos Deportivos, Gestor Monitoreo, Gestor Monitoreo, etc. Ya que, aunque existen varias réplicas de cada uno, solo hay una instancia de este ejecutándose en un solo Pod. Esto se puede detallar mejor en el Diagrama de Despliegue.
* **Mediador:** Este patrón de diseño está muy de la mano con las tácticas de procesamiento asíncrono y el patrón de Bajo acoplamiento (descritos anteriormente), ya que permite centralizar las comunicaciones entre componentes en un sistema sin la necesidad de que estos se interactúen directamente, lo que permite un mayor desacoplamiento de componentes y simplificación la comunicación entre estos.


## Razonamiento sobre Principales decisiones de Diseño

| Decision de Diseño | Razonamiento |
|--------------------|--------------|
| Monitor | El componente API Gateway incorpora un componente Monitor el cual se encarga de validar constantemente el estado de los servicios, lo que permite identificar de forma oportuna que componente está fallando y darle el tratamiento correspondiente. |
| Ping – Echo | Esta táctica es implementada por el componente Monitor el cual envía mensajes de ping a las diferentes instancias de servicios y espera una respuesta (echo) para verificar que se encuentren arriba y respondiendo. |
| Redundancia activa | El uso de esta táctica permite que cada componente (Gestor Eventos Deportivos, Gestor Monitoreo, Gestor Notificaciones) tenga varias réplicas activas, y en caso de que una falle otra asumirá el control y responderá las peticiones entrantes. |
| Balanceo de carga | Esta táctica depende de la implementación de la táctica de Redundancia activa, ya que el balanceador de carga distribuirá equitativamente la carga entre las múltiples réplicas de componentes de servicio para evitar cuellos de botella, garantizando así una alta disponibilidad y baja latencia. |
| Reconfiguración | Esta táctica depende de la implementación de la táctica de Redundancia activa, la táctica Monitor y la táctica Balanceo de carga, ya que cuando Monitor identifique que una instancia de un componente no se encuentra respondiendo, informará al Balanceador de carga para que este reasigne las responsabilidades de dicho componente entre otros componentes que se encuentren disponibles. |
| Procesamiento asíncrono | Como se puede observar en la comunicación de los componentes Gestor Eventos Deportivos y Gestor Monitoreo se realizarán operaciones de manera asíncrona, esto con la finalidad para liberar recursos y permitir que otros procesos continúen sin generar un bloqueo en el sistema. |
| Publicación/Suscripción | Esta táctica hace parte del Procesamiento asíncrono pero detalla un poco más del el proceso. Como se puede observar en la comunicación de los componentes Gestor Eventos Deportivos y Gestor Monitoreo (publicadores) publican eventos a una cola de mensajería de Notificaciones. El componente Gestor Notificaciones (suscriptor) se registra para recibir los eventos que lleguen a la cola de mensajería y realiza el procesamiento correspondiente. |
| Priorización de Eventos | Esta táctica permite asignar una prioridad a los eventos según su importancia, asegurando que los eventos críticos se procesen antes. En este diagrama se puede visualizar el componente Gestor Monitoreo al igual que el componente Gestor Eventos Deportivos hacen envio de mensajes a la cola de Notificaciones, sin embargo, el mensaje que viene del componente Gestor Monitoreo (punteado por línea morada más gruesa) tiene una mayor prioridad ya que los eventos que dispara son Alertas de accidentes. |
| Reintentos de Eventos | Esta táctica permite reintentar el envío o procesamiento de eventos en caso de falla al momento comunicarse con el componente destino, esto garantiza que lo que se demina perdida de información 0, es decir el mensaje simpre sera entregado y procesado. |