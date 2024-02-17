# Vista Funcional

### Modelo
![Diagrama Funcional_C C drawio](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/111403006/6191ea6f-c109-4002-be48-a97606b035a9)

## Razonamiento sobre Principales decisiones de Diseño

### Estilo Utilizado
Para esta arquitectura se utilizo el estilo N-niveles, donde se agrupan componentes que tienen relacion entre si de forma logica. Esto favorece atributos de calidad que demandan tiempos de respuesta cortos y un buen manejo del incremento en la carga (latencia, escalabilidad).\
La funcion que tiene cada una de estas capas se pueden separa fisicamente, corriendo en maquinas separadas. Un nivel puede llamar a otro nivel directamente o utilizar patrones de mensajería asincrónica a través de una cola de mensajes. La separación física de los niveles mejora la escalabilidad y la resiliencia, pero también agrega latencia a la comunicación de red adicional. Al segregar una aplicación en niveles, tiene la ventaja de que se puede modificar o agregar un nivel específico, en lugar de volver a trabajar en toda la aplicación. 

### Tacticas Utilizadas
1. Tacticas para seguridad:
* **Autenticar actores:** El componente Autenticador permite verificar que el actor (persona o sistema) es quien dice ser. Esto se logra mediante palabras clave, certificados, dispositivos biometricos o dobles factores de autenticacion. El componente Autenticador lo hara mediante palabras clave.

* **Autorizar actores:** El componente Autorizador se asegura de que los actores tengan los permisos y niveles de autorizacion requeridos. Por ejemplo los usuarios tendran acceso a los diferentes funcionalidades dependiendo del plan al que se encuentren suscritos.

2. Tacticas para facilidad de modificacion
* **Usar intermediarios:** Esta tactica evita que los componentes interactuen directamente, de forma que los componentes son mas facil de reemplazar y modificar.  

* **Incrementar cohesion:** Los componentes son disenados para realizar una tarea especifica y bien definida. A mayor cohesion es mas probable que un cambio no afecte a otros componentes

* **Reducir acoplamiento:** Los componentes son disenados para que la dependencia con otros componentes sea minima o nula. A menor acoplamiento es mas probable que un cambio no afecte a otros componentes.

### Patrones Utilizados
* **Alta cohesion (patron GRASP):** Se busca que las operaciones que provee un objeto esten altamente relacionadas entre si. Se favorece la facilidad de mantenimiento del software, su reutilizacion y el bajo acoplamiento. Por ejemplo los componentes gestor CuentaUsuario gestor Eventos, gestor PlanNutricional y gestor PlanEntrenamiento cada uno tiene una responsabilidad clara y bien definida, de forma que no dependen de otros componentes, aunque envian y reciben mensajes para interactuar.

* **Bajo acoplamiento (patron GRASP):** Se busca minimizar la dependencia entre objetos para facilitar el mantenimiento, reuso y eficiencia de los objetos. Por ejemplo los componentes gestor CuentaUsuario, gestor Eventos, gestor PlanNutricional y gestor PlanEntrenamiento se comunican por mensajes, lo que los hace bajamente acoplados y mas facil de reemplazar y modificar sin afectar a otros componentes. De igual forma sucede con el componente Sistema Notificaciones quien interactua con el resto de componentes a traves de mensajes.

* **Unica responsabilidad (patron SOLID):** Cada componente tiene una responsabilidad sobre solo una parte de la funcionalidad provista por el software. Por ejemplo el componente Sistema Notificaciones es el unico objeto encargado de enviar notificaciones al usuario. Actua como un centro de recibo y despacho de mensajes que otros objetos generan y que requieren ser enviados a los clientes. 

* **API Gateway:** Este patrón utiliza un componente (API Gateway) que proporciona un punto de entrada único para acceso a los componentes de la logica de negocio, actuando como un proxy inverso, enrutando solicitudes de clientes a servicios.
 

