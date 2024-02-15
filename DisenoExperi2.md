# Diseño de Experimento #2: Latencia

### Titulo del Experimiento: Reduccion de Latencia en el Registro de Usuarios Simultaneos

### Proposito del Experimento
Con este experimento se espera poder comprobar que las siguientes tácticas de aquitectura:

* Escalamiento Horizontal de servicios criticos como forma de aumentar los recursos disponibles y alcanzar los niveles de desempeño esperado.
* Efecto negativo que se tiene cuando se aplica la táctica de retiro de la operacion sobre los servicios de registro de usuario durante diferentes picos de actividad en el sistema, para poder mitigarlos mediante la aplicacion de otras tácticas .

Pero mas alla de la comprobacion de las tácticas antes mecionadas, queremos:
* Determinar que parametros de Configuracion son los minimos necesarios para obtener los niveles de desempeño que nos permita manejar el registro simultaneo de 1000 usuarios como tope superior.
* Determinar que parametros de Configuracion son los minimos necesarios para obtener los niveles de desempeño que nos permita manejar el registro simultaneo de 50 usuarios como tope inferior.

### Resultados Esperados:
Con el experimento se espera poder comprobar los siguientes comportamientos:
* El establecimiento de parametros base en temas de inntancias de escalamiento Horizontal que nos sirvan como punto de partida al momento del desarrollo del proyecto final nos ayude reducir el riesgo, la incertidumbre y el consumo de recursos .
* Determinar si es necesaria la aplicacion de nuevas tacticas dado el efecto negativo de la táctica de Retiro de la Operacion antes la indisponibilidad del servico de registro de usuarios.

### Recursos Requeridos:
Como elementos de Software necesitaremos:
* Minikube: Sistema para correr clusters de Kubernetes de manera Local.
* Python
* Docker
* JMeter

### Elementos de Arquitectura Involucrados
*
*
*
*

### Esfuerzo Estimado
*
*
*

### Hipotesis de Diseño 1
| Punto de Sensibilidad | Historia de Arquitectura asociada | Nivel de Incentidumbre |
|-----------------------|-----------------------------------|------------------------|
|  |  |  |

### Hipotesis de Diseño 2
| Punto de Sensibilidad | Historia de Arquitectura asociada | Nivel de Incentidumbre |
|-----------------------|-----------------------------------|------------------------|
|  |  |  |

### Estilos de Arquitectura asociados al experimento
Estilo de Arquitectura de Microservicios

### Análisis (Atributos de calidad que favorece y desfavorece)
*
*
*
*

### Tácticas de Arquitectura
| Tácticas de Arquitectura asociadas al experimento | Descripción |
|---------------------------------------------------|-------------|
|  |  |

### Listado de componentes (Microservicios) involucrados en el experimento

| Microservicio | Propósito y comportamiento esperado | Tecnología Asociada |
|---------------|-------------------------------------|---------------------|
|  |  |  |

### Listado de conectores  involucrados en el experimento

| Conector | Comportamiento deseado en el experimento | Tecnología Asociada |
|----------|------------------------------------------|---------------------|
| |  |  |

### Tecnología asociada con el experimento
| Tecnología asociada con el experimento | Descripcion |
|----------------------------------------|-------------|
| Lenguajes  de programación | Python |
| Plataforma de despliegue | Docker |
| Bases de datos | SQLite |
| Herramientas para ejecución de pruebas | JMeter |
| Herramientas de análisis | Excel |
| Librerías | nginx |
| Frameworks de desarrollo | Flask |


### Distribución de actividades por integrante

| Integrante | Actividad | Esfuerzo Asociado |
|------------|-----------|-------------------|
|  |  |  |




