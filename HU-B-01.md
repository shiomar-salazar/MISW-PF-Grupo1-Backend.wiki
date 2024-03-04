## HU-B-01
| ID          | HU-B-01 |
|-------------|------|
| Nombre      | Inicio de Sesion Backend |
| Descripción | **Como** adminstrador de SportApp **quiero** que la aplicacion tenga un serivico que retorne un token de autenticacion cuando los usuarios ingresen a su cuenta **Para** garantizar que los datos de acceso son los esperados. |
| Puntos      | 2 |
|Criterios de aceptación | El servicio debe recibir un nombre de usuario previamente validado desde la capa de interfaz grafica. |
| | El servicio debe recibir una contraseña previamente validado desde la capa de interfaz grafica. |
| | En caso de que la Informacion recibida este incompleta, el servicio debe responder con un HTTP Codigo 400. |
| | En caso de que la Operacion sea exitosa, el servicio debe responder con un HTTP Codigo 200. |
| | En caso de que la autenticacion sea correcta el servicio debe regresar un token de autorizacion JWT.  |
| | De manera transitoria y hasta que esta Historia de Usuario este terminada, el servicio debe responder HTTP Codigo 501. |
***
#### Actividades
- [ ] Creacion del serivicio de Inicio de Sesion.
- [ ] Creacion de pruebas Unitarias que prueben el correcto funcionaiento del servicio.
- [ ] Creacion de pruebas Unitarias que prueben el el correcto manejo de errores y condiciones limites del servicio.
***
#### Pruebas a Realizar
- [ ] Prueba Unitaria Negativa de Schema para los datos de la peticion.
- [ ] Prueba Unitaria Positiva de Correcto Funcionamiento.
***
#### MockUp de Interfaz Grafica
> Dado a este es un servicio de Backend que no esta en contacto con el usuario no posee una interfaz de usuario, por esta razon la seccion esta vacia.
