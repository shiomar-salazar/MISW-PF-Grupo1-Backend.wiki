## HU-B-07
| ID          | HU-B-07 |
|-------------|------|
| Nombre      | Generar Alerta/Notificacion Backend |
| Descripción | **Como** Administrador de SportApp **quiero** que la aplicacion tenga la capacidad de enviar alertas cuando el sistema detecte una situacion de riesgo para un usuario que se encuentre en una sesión de entrenamiento o envio de notificaciones de manera masiva **Para** que el usuario se detenga inmediatamente y pueda recibir asistencia. |
| Puntos      | 3 |
|Criterios de aceptación | El servicio debe recibir el ID del usuario o el ID del evento previamente validado desde la capa de interfaz grafica. |
| | El servicio debe recibir el Token JWT del usuario previamente validado desde la capa de interfaz grafica. |
| | El servicio debe recibir la informacion de posicion geografica previamente validado desde la capa de interfaz grafica. |
| | El servicio debe recibir un texto predefino previamente validado desde la capa de interfaz grafica. |
| | En caso de que la peticion venga sin el token de Autorizacion JWT, el servicio debe responder con un HTTP Codigo 401. |
| | En caso de que la Informacion recibida este incompleta, el servicio debe responder con un HTTP Codigo 400. |
| | En caso de que la Operacion sea exitosa, el servicio debe responder con un HTTP Codigo 200. |
| | En caso de que la Operacion sea exitosa, el servicio debe enviar las notificaciones de correo a los usuarios registrados. |
| | De manera transitoria y hasta que esta Historia de Usuario este terminada, el servicio debe responder HTTP Codigo 501. |
***
#### Actividades
- Creacion del servicio alerta de accidente.
- Creacion de pruebas Unitarias que prueben el correcto funcionaiento del servicio.
- Creacion de pruebas Unitarias que prueben el el correcto manejo de errores y condiciones limites del servicio.
***
#### MockUp de Interfaz Grafica
> Dado a este es un servicio de Backend que no esta en contacto con el usuario no posee una interfaz de usuario, por esta razon la seccion esta vacia.
