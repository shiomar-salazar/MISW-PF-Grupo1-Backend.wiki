## HU-B-11
| ID          | HU-B-11 |
|-------------|------|
| Nombre      | Resultados de Alimentación Backend |
| Descripción | **Como** Administrador de SportApp **quiero** que la aplicación tenga la capacidad de capturar los resultados de un día de alimentación e ingesta de agua **Para** que el usuario pueda hacer un seguimiento de su salud y evolución de su estado físico |
| Puntos      | 2 |
|Criterios de aceptación | El servicio solo debe estar disponible para los usuarios tipo Cliente |
| | El servicio debe recibir el ID del usuario previamente validado desde la capa de interfaz gráfica. |
| | El servicio debe recibir el Token JWT del usuario previamente validado desde la capa de interfaz gráfica. |
| | El servicio debe recibir el ID del día de alimentación planeado al que se le desea agregar un resultado. |
| | El servicio debe recibir el número de calorías consumidas por el usuario previamente validado desde la capa de interfaz gráfica. |
| | El servicio debe recibir la cantidad de agua consumida por el usuario previamente validado desde la capa de interfaz gráfica. |
| | En caso de no existir ID de día de alimentación Planeado, el Servicio debe crearlo con los resultados del día de alimentación previamente validado desde la capa de interfaz gráfica. |
| | En caso de que la autenticación sea correcta, el servicio debe responder con un HTTP Código 200. |
| | En caso de que la Información recibida este incompleta, el servicio debe responder con un HTTP Código 400. |
| | En caso de que la petición venga sin el token de Autorización JWT, el servicio debe responder con un HTTP Código 401. |
| | En caso de que la petición venga de un usuario tipo Proveedor, el servicio debe responder con un HTTP Código 403. |
| | De manera transitoria y hasta que esta Historia de Usuario esté terminada, el servicio debe responder HTTP Código 501. |
***
#### Actividades
- Creación del servicio resultados de día de Alimentación.
- Creación de pruebas Unitarias que prueben el correcto funcionamiento del servicio.
- Creación de pruebas Unitarias que prueben el el correcto manejo de errores y condiciones límites del servicio. 
***
#### MockUp de Interfaz Grafica
> Dado a este es un servicio de Backend que no está en contacto con el usuario no posee una interfaz de usuario, por esta razón la sección esta vacía.
