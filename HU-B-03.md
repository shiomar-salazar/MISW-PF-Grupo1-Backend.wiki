## HU-B-03
| ID          | HU-B-03 |
|-------------|------|
| Nombre      | Registro de Servicio Backend |
| Descripción | **Como** adminsitrador de SportApp **quiero** que la aplicacion pueda registrar un servicio profesional como prestador de servicios **Para** permitir a otros usuario poder tener un seguimiento a sus entrenamientos, salud o alimentación.  |
| Puntos      | 2 |
|Criterios de aceptación | El servicio solo debe estar disponible para los usuarios tipo Proveedor |
| | El servicio debe recibir el ID del usuario previamente validado desde la capa de interfaz grafica. |
| | El servicio debe recibir el dia del servicio ofrecido por el usuario previamente validado desde la capa de interfaz grafica. |
| | El servicio debe recibir la frecuencia del servicio ofrecido por el usuario previamente validado desde la capa de interfaz grafica. |
| | El servicio debe recibir el costo del servicio ofrecido por el usuario previamente validado desde la capa de interfaz grafica. |
| | El servicio debe recibir el numero minimo de participantes del servicio ofrecido por el usuario previamente validado desde la capa de interfaz grafica. |
| | El servicio debe recibir el numero maximo de participantes del servicio ofrecido por el usuario previamente validado desde la capa de interfaz grafica. |
| | El servicio debe recibir el lugar del servicio ofrecido por el usuario previamente validado desde la capa de interfaz grafica. |
| | En caso de que la peticion venga sin el token de Autorizacion JWT, el servicio debe responder con un HTTP Codigo 401. |
| | En caso de que la peticion venga de un usuario tipo Cliente, el servicio debe responder con un HTTP Codigo 406. |
| | En caso de que la Informacion recibida este incompleta, el servicio debe responder con un HTTP Codigo 400. |
| | En caso de que la Operacion sea exitosa, el servicio debe responder con un HTTP Codigo 200. |
| | De manera transitoria y hasta que esta Historia de Usuario este terminada, el servicio debe responder HTTP Codigo 501. |
***
#### Actividades
- [ ] Creacion del serivicio de Registro de Servicio.
- [ ] Creacion de pruebas Unitarias que prueben el correcto funcionaiento del servicio.
- [ ] Creacion de pruebas Unitarias que prueben el el correcto manejo de errores y condiciones limites del servicio.
***
#### Pruebas a Realizar
**Pruebas Unitarias**

Se implementarán las pruebas unitarias que permitirán garantizar la calidad de las funcionalidades que hacen parte del backend de Registro de Servicios. Estas pruebas harán parte del código de la aplicación y se lanzarán de forma automatizada a través el pipeline de despliegue que contendrá todos los pasos para ejecutar la pruebas haciendo uso de los frameworks DE PyTest:

* Correcto Funcionamiento
* Manejo de errores
* Validacion de Token de Autorizacion.

***
#### MockUp de Interfaz Grafica
> Dado a este es un servicio de Backend que no esta en contacto con el usuario no posee una interfaz de usuario, por esta razon la seccion esta vacia.
