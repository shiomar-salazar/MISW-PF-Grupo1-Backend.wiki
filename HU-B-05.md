## HU-B-05
| ID          | HU-B-05 |
|-------------|------|
| Nombre      | Servicio de Consultas Backend |
| Descripción | **Como** Administrador de SportApp **quiero** que la aplicacion tenga la capacidad orquestas diferentes consultas entre los servicios de la paltaforma **Para** poder tener la informacion mas actualziada cuando se alimente el Dashboard de los Clientes. |
| Puntos      | 2 |
|Criterios de aceptación | El servicio debe recibir el ID del usuario previamente validado desde la capa de interfaz grafica. |
| | El servicio debe recibir el Token JWT del usuario previamente validado desde la capa de interfaz grafica. |
| | En caso de que la peticion venga sin el token de Autorizacion JWT, el servicio debe responder con un HTTP Codigo 401. |
| | En caso de que la Informacion recibida este incompleta, el servicio debe responder con un HTTP Codigo 400. |
| | En caso de que la autenticacion sea correcta, el servicio debe responder con un HTTP Codigo 200. |
| | En caso de que la autenticacion sea correcta, el servicio debe resegresar los planes de alimentacion del usuario. |
| | En caso de que la autenticacion sea correcta, el servicio debe resegresar los planes de entrenamiento del usuario. |
| | En caso de que la autenticacion sea correcta, el servicio debe resegresar los resultados de alimentacion del usuario. |
| | En caso de que la autenticacion sea correcta, el servicio debe resegresar los resultados de entrenamientos del usuario. |
| | En caso de que la autenticacion sea correcta, el servicio debe resegresar los datos de los servicios registrados del usuario. |
| | De manera transitoria y hasta que esta Historia de Usuario este terminada, el servicio debe responder HTTP Codigo 501. |
***
#### Actividades
- [ ] Creacion del serivicio de Consultas.
- [ ] Creacion de pruebas Unitarias que prueben el correcto funcionaiento del servicio.
- [ ] Creacion de pruebas Unitarias que prueben el el correcto manejo de errores y condiciones limites del servicio.
***

#### Pruebas a Realizar
**Pruebas Unitarias**

Se implementarán las pruebas unitarias que permitirán garantizar la calidad de las funcionalidades que hacen parte del backend del servicio de consultas. Estas pruebas harán parte del código de la aplicación y se lanzarán de forma automatizada a través el pipeline de despliegue que contendrá todos los pasos para ejecutar la pruebas haciendo uso de los frameworks de Pytest:

* Correcto Funcionamiento
* Manejo de errores
* Validacion de Token de Autorizacion.

#### MockUp de Interfaz Grafica
> Dado a este es un servicio de Backend que no esta en contacto con el usuario no posee una interfaz de usuario, por esta razon la seccion esta vacia.
