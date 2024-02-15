# Diseño de Experimento #1: Disponibilidad

### Titulo del Experimiento: Alta disponibilidad en el procesamiento de Datos de Monitoreo

### Proposito del Experimento
Con este experimento se espera poder comprobar que las siguientes tácticas de aquitectura:
* El uso de la táctica de Ping-Echo como forma de manejo de fallas, comprobar que esta táctica puede ser utilizado como metodo de control para el escalamiento Horizontal de los Pods en un ambiente local.
* El efecto del uso de la Tactica de Retiro de la Operacion sobre el cumplimiento de la meta de Disponibilidad que se presenta en los ASR.
* Establecer un tiempo incial a ser utilizado en la Táctica de Limitar Tiempo de Ejecucion como logica en los microservicios y comprobar los efectos sobre la disponibilidad del sistema

### Resultados Esperados:
Con el experimento se espera poder comprobar los siguientes comportamientos:
* La forma y el uso que puede llegar a tener la táctica de Ping-Echo como forma de controlar el escalamiento horizontal de los Pods de Monitoreo de Actividad y verificar que en caso de los Pods se encuentren indisponibles estos se puedan reiniciar y aun asi cumplir con la disponibilidad esperada.
* El establecimiento de un Tiempo Limite de Ejecucion que se configure en nuestra logica de Microservicios que permita cumplir con las de disponibilidad de los ASR y que nos sirva de punto de partida para la configuracion del proyecto final.

### Recursos Requeridos:
Como elementos de Software necesitaremos:
* Minikube: Sistema para correr clusters de Kubernetes de manera Local.
* Python
* Docker
* JMeter

### Elementos de Arquitectura Involucrados

<table>
    <thead>
        <tr>
            <th>Elementos de Arquitectura</th>
            <th>Punto de Sensibilidad</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Ingress Load Balancer</td>
            <td rowspan="3" >Garantizar que el 99.99% de los eventos correspondientes a una actividad fisica siendo registrados en la App sean procesados y el modulo de Entrenamiento emita las notificaciones correspondientes a los datos ingresados.</td>
        </tr>
        <tr>
            <td>Micreoservicio de Gestor de Monitoreo</td>
        </tr>
        <tr>
            <td>Micreoservicio de Gestor de Entrenamiento</td>
        </tr>
    </tbody>
</table>

### Esfuerzo Estimado
Se estiman 20 horas de esfuerzo para la ejecucion de este experimento distrinbuidos en las siguientes actividades:
* Creación de los microservicios Mockup para el Gestor de Monitoreo.
* Creacion de la Configuracion DockerFiles como pre-requisito de los Kubernetes.
* Creacion de la Configuracion de Kubernetes para el despliegue del experimento.
* Creacion de los parametros de Prueba en JMeter para la comprobacion de Hipotesis.

### Hipotesis de Diseño
| Punto de Sensibilidad | Historia de Arquitectura asociada | Nivel de Incentidumbre |
|-----------------------|-----------------------------------|------------------------|
| Garantizar que el 99.99% de los eventos correspondientes a una actividad fisica siendo registrados en la App sean procesados y el modulo de Entrenamiento emita las notificaciones correspondientes a los datos ingresados. | Como usuario de SportApp (plan intermedio y premium), cuando me encuentre realizando una practica deportiva con los dispositivos de medicion conectados a la aplicacion movil dado que el sistema opera normalmente, quiero que el sistema de monitoreo funcione correctamente para poder visualizar los diferentes indicadores durante mi practica deportiva y recibir notificaciones y/o alertas. Esto debe suceder el 99.99% de las veces. | Medio |

### Estilos de Arquitectura asociados al experimento
Estilo de Arquitectura de Microservicios

### Análisis del estilo seleccionado
| Atributos de calidad favorecidos | Atributos de calidad desfavorecidos |
|----------------------------------|-------------------------------------|
| Capacidad de procesamiento autónomo e independiente | Complejidad en el desarrollo, pruebas y puesta en producción es más complicada |
| Se pueden trabajar tecnologías heterogéneas para su desarrollo | Consistencia eventual de los datos |
| Facilidad al implementar escalamiento y reinicio de servicios fallidos | Complejidad Operacional |

### Tácticas de Arquitectura
| Tácticas de Arquitectura asociadas al experimento | Descripción |
|---------------------------------------------------|-------------|
| Táctica de Retiro de la Operacion | Si el servicio de Monitoreo deja de responder positivamente a los eventos enviados debe ser retirado de la operacion para su reinicio y posterior puesta en operacion nuevamente, esto con la finalidad de manejar los errores que se presenten durante la operacion normal del sistema. |
| Táctica de Monitoreo Ping-Echo | Tanto el servicios de Monitoreo como el servicio entrenamiento deben responder a las peticiones de Ping-Echo que se envie desde el load balancer del cluster de Kubernetes para poder corroborar la ausencia de fallas en el sistema. |
| Táctica de Limite de Tiempo de Ejeccuion | El servicios de monitoreo debe ser capaz de responde ren un tiempo menor al establecido o la peticion debe ser desechada para cumplir con la disponibilidad del sistema y evitar cuellos de botella en el procesamiento de datos atipicos.  |

### Listado de componentes (Microservicios) involucrados en el experimento

| Microservicio | Propósito y comportamiento esperado | Tecnología Asociada |
|---------------|-------------------------------------|---------------------|
| Microservicio de Gestor de Monitoreo | Este microservicios se encargara de recibir los datos del entrenamiento en tiempo real capturado por el dispositivos de medicion conectados a la aplicacion movil y los procesara para comunicar eventos de salud y resultados parciales al gestor de entrenamientos.  | Python / Flask / Docker |
| Microservicio de Gestor de Monitoreo | Este microservicios se encargara de recibir los resultados y datos del gestor de monitoreo y con esta infomacion lanzar los eventos de notificaciones y guardar los resultados de las sesiones de entrenamiento de los usuarios. | Python / Flask / Docker |
| Ingress Load Balancer | Este componente se encargara de monitoreal el estado de salud de los microservicios y aplicar las reglas de escalamiento horizontal establecidad, de igual forma ayudara a rediriguir el trafico de las peticiones hacia los microservicios pertinentes. | Kuberentes |

### Listado de conectores  involucrados en el experimento

| Conector | Comportamiento deseado en el experimento | Tecnología Asociada |
|----------|------------------------------------------|---------------------|
| |  |  |

### Tecnología asociada con el experimento
| Tecnología asociada con el experimento | Descripcion |
|----------------------------------------|-------------|
| Lenguajes  de programación | Python |
| Plataforma de despliegue | Docker y Kubernetes |
| Bases de datos | SQLite |
| Herramientas para ejecución de pruebas | JMeter |
| Herramientas de análisis | Excel |
| Librerías | nginx |
| Frameworks de desarrollo | Flask |


### Distribución de actividades por integrante

| Integrante | Actividad | Esfuerzo Asociado |
|------------|-----------|-------------------|
|  | Creacion de Microservicio de Gestor de Monitoreo | 3 horas |
|  | Creacion de Microservicio de Gestor de Entrenamiento| 3 horas |
|  | Creacion Configuracion DockerFile | 1.5 horas |
|  | Creacion Configuracion de Kubernetes| 1.5 horas |
|  | Preparacion de Ambiente de Prueba | 3 horas |
|  | Creacion de Set de Pruebas | 2 horas |
|  | Ejecucion de Pruebas | 3 horas |
|  | Analisis de Datos | 3 horas |




