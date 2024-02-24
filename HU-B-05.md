## HU-B-05
| ID          | HU-B-05 |
|-------------|------|
| Nombre      | Registro de Sesion Deportiva Backend |
| Descripción | **Como** adminsitrador de SportAPP **quiero** que la aplicacion tenga la capacidad de recibir la informacion de una sesion deportiva **Para** que esta sera registrada dentro de los resultados de un usuario y se vea su progreso en cumplimiento de su plan de entrenamiento. |
| Puntos      | 2 |
|Criterios de aceptación | El servicio solo debe estar disponible para los usuarios tipo Cliente |
| | El servicio debe recibir el ID del usuario previamente validado desde la capa de interfaz grafica. |
| | El servicio debe recibir el Token JWT del usuario previamente validado desde la capa de interfaz grafica. |
| | El servicio debe recibir el ID del entrenamiento planeado al que se le desea agregar un resultado. |
| | El servicio debe recibir el tiempo del entrenamiento planeado al que se le desea agregar un resultado. |
| | El servicio debe recibir el Dato de resultado del entrenamiento planeado al que se le desea agregar un resultado. (VoMax o FTP) |
| | En caso de no existir ID de entrenamiento Planeado, el Servicio debe crearlo con los resultados del entrenamiento previamente validado desde la capa de interfaz grafica. |
| | En caso de no existir ID de entrenamiento Planeado, el Servicio debe recibir el tipo de entrenamiento previamente validado desde la capa de interfaz grafica. (Ciclismo o Atletismo) |
| | En caso de no existir ID de entrenamiento Planeado, el Servicio debe recibir la distancia del entrenamiento previamente validado desde la capa de interfaz grafica.|
| | En caso de que la peticion venga sin el token de Autorizacion JWT, el servicio debe responder con un HTTP Codigo 401. |
| | En caso de que la peticion venga de un usuario tipo Proveedor, el servicio debe responder con un HTTP Codigo 406. |
| | En caso de que la Informacion recibida este incompleta, el servicio debe responder con un HTTP Codigo 400. |
| | En caso de que la autenticacion sea correcta, el servicio debe responder con un HTTP Codigo 200. |
| | De manera transitoria y hasta que esta Historia de Usuario este terminada, el servicio debe responder HTTP Codigo 501. |
***
#### Actividades
- [ ] Creacion del serivicio de Registro de Sesion Deportiva.
- [ ] Creacion de pruebas Unitarias que prueben el correcto funcionaiento del servicio.
- [ ] Creacion de pruebas Unitarias que prueben el el correcto manejo de errores y condiciones limites del servicio.
***
#### MockUp de Interfaz Grafica
> Dado a este es un servicio de Backend que no esta en contacto con el usuario no posee una interfaz de usuario, por esta razon la seccion esta vacia.
