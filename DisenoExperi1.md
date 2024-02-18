# Diseño de Experimento #1: Disponibilidad

### Titulo del Experimiento: Alta disponibilidad de los Servicios de Alerta/Notificaciones

### Proposito del Experimento


### Resultados Esperados:


### Recursos Requeridos:


### Elementos de Arquitectura Involucrados


### Esfuerzo Estimado


### Hipotesis de Diseño
| Punto de Sensibilidad | Historia de Arquitectura asociada | Nivel de Incentidumbre |
|-----------------------|-----------------------------------|------------------------|
| Garantizar que el sistema pueda procesar al menos 99.99% de las peticiones de alerta y notificaciones que realizan las plataformas web y movil, de al menos 1000 usuarios de manera concurrente.   | **Como** Usuario de SportApp, **cuando** haga uso de la funcionalidad de Alerta de Emergencia **dado que** el sistema opera normalmente, **quiero** que dicha alerta llegue por correo a mi contacto de emergencia previamente regsitrado **para** que yo pueda recibir asistencia de forma oportuna. **Esto debe suceder** el 99.99% de las veces. | Media |

### Estilos de Arquitectura asociados al experimento
Estilo de Arquitectura de Microservicios

### Análisis del estilo seleccionado
| Atributos de calidad favorecidos | Atributos de calidad desfavorecidos |
|----------------------------------|-------------------------------------|
| Capacidad de procesamiento autónomo e independiente. | Complejidad en el desarrollo, pruebas y puesta en producción es más complicada. |
| Se pueden trabajar tecnologías heterogéneas para su desarrollo. | Consistencia eventual de los datos. |
| Facilidad al implementar escalamiento y reinicio de servicios fallidos. | Complejidad Operacional. |

### Tácticas de Arquitectura
| Tácticas de Arquitectura asociadas al experimento | Descripción |
|---------------------------------------------------|-------------|
|  |  |

### Listado de componentes (Microservicios) involucrados en el experimento

| Microservicio | Propósito y comportamiento esperado | Tecnología Asociada |
|---------------|-------------------------------------|---------------------|
| Microservicio de Gestor de Notificaciones |  | Python / Flask / Docker |
| Microservicio de Gestor de Entrenamiento |  | Python / Flask / Docker |
| Microservicio de Gestor de Servcios|  | Python / Flask / Docker |
| Ingress Load Balancer |  | Kuberentes |
| Configuraciones de Cola GCP Pub/Sub |  | Consola de GCP |

### Listado de conectores  involucrados en el experimento

| Conector | Comportamiento deseado en el experimento | Tecnología Asociada |
|----------|------------------------------------------|---------------------|
| |  |  |

### Tecnología asociada con el experimento
| Tecnología asociada con el experimento | Descripcion |
|----------------------------------------|-------------|
|  |  |


### Distribución de actividades por integrante

| Integrante | Actividad | Esfuerzo Asociado |
|------------|-----------|-------------------|
|  |  |  |




