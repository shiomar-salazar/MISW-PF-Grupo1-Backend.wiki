## HU-B-08
| ID          | HU-B-08 |
|-------------|------|
| Nombre      | Resultados de Alimentacion Backend |
| Descripción | **Como** Administrador de SportApp **quiero** que la aplicacion tenga la capacidad de capturar los resultados cde un dia de alimentacion e ingesta de agua **Para** que el usuario pueda hacer un seguimiento de su salud y evolucion de su estado fisico |
| Puntos      | 2 |
|Criterios de aceptación | El servicio solo debe estar disponible para los usuarios tipo Cliente |
| | El servicio debe recibir el ID del usuario previamente validado desde la capa de interfaz grafica. |
| | El servicio debe recibir el Token JWT del usuario previamente validado desde la capa de interfaz grafica. |
| | El servicio debe recibir el ID del dia de alimentacion planeado al que se le desea agregar un resultado. |
| | El servicio debe recibir el numero de calorias consumidas por el usuario previamente validado desde la capa de interfaz grafica. |
| | El servicio debe recibir la cantidad de agua consumida por el usuario previamente validado desde la capa de interfaz grafica. |
| | En caso de no existir ID de dia de alimentacion Planeado, el Servicio debe crearlo con los resultados del dia de alimentacion previamente validado desde la capa de interfaz grafica. |
| | En caso de que la peticion venga sin el token de Autorizacion JWT, el servicio debe responder con un HTTP Codigo 401. |
| | En caso de que la peticion venga de un usuario tipo Proveedor, el servicio debe responder con un HTTP Codigo 406. |
| | En caso de que la Informacion recibida este incompleta, el servicio debe responder con un HTTP Codigo 400. |
| | En caso de que la autenticacion sea correcta, el servicio debe responder con un HTTP Codigo 200. |
| | De manera transitoria y hasta que esta Historia de Usuario este terminada, el servicio debe responder HTTP Codigo 501. |
***
#### Actividades
- Creacion del servicio resultados de dia de Alimentacion.
- Creacion de pruebas Unitarias que prueben el correcto funcionaiento del servicio.
- Creacion de pruebas Unitarias que prueben el el correcto manejo de errores y condiciones limites del servicio. 
***
#### MockUp de Interfaz Grafica
> Dado a este es un servicio de Backend que no esta en contacto con el usuario no posee una interfaz de usuario, por esta razon la seccion esta vacia.
