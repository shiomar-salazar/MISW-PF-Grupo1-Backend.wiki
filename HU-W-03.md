## HU-W-03
| ID          | HU-W-03 |
|-------------|------|
| Nombre      | Registro de Servicio |
| Descripción | **Como** Usuario de SportApp **quiero** registrar un servicio profesional como prestador de servicios **Para** permitir a otros usuario poder tener un seguimiento a sus entrenamientos, salud o alimentación. |
| Puntos      | 3 |
|Criterios de aceptación |* La pagina debe ser responsive |
| | * La pantalla de registro de servicios cuenta con varios campos que se deben diligenciar para que el registro sea exitoso. |
| | * El campo "usuario" es obligatorio y es el mismo que se utilizo para crear la cuenta en la aplicacion |
| | * El campo "contraseña" es obligatoria y debe ser la misma que la utilizada actualmente para ingresar a la aplicacion |
| | * El campo "RUT" (Registro unico tributario del prestador de servicios) es un campo alfanumerico obligatorio |
| | * El campo "tarjeta profesional/licencia" es un campo alfanumerico obligatorio |
| | * La lista desplegable "Servicios" muestra una lista fija de tipo de servicios que se pueden prestar. Se debe seleccionar al menos una opcion |
| | * La lista desplegable "Años de Experiencia" muestra una lista fija valores enteros. Se debe seleccionar al menos un valor |
| | * El campo "descripcion del servicio" es un campo alfanumerico obligatorio  |
| | * El campo "recomendaciones para la toma del servicio" es un campo alfanumerico opcional |
| | * La pantalla de registro de servicios cuenta con el boton Registrar para enviar y validar la informacion. Si el proceso fue exitoso se debe mostrar una notificacion mostrando que el registro fue exitoso. En caso de que el proceso sea fallido tambien se debe mostar una notificacion mostrando que el registro no pudo ser realizado.|

***
#### Actividades
- [ ]  Creacion de la interfaz grafica de la plataforma Web para registrar un servicio.
- [ ] Integracion de API del Servicio Backend con Interfaz Grafica de plataforma web.
- [ ] Creacion de pruebas E2E para la validacion del flujo correcto de trabajo.
***
#### Pruebas a Realizar
##### Pruebas unitarias automatizadas
Se deben implementar pruebas unitarias automatizadas que verificaran la correcta implementacion de las funcionalidades que hacen parte de la interfaz de Registro de Servicio. Estas pruebas se ejecutaran a traves del pipeline de intgeracion continua cuando se genere algun proceso de despliegue.
* Se debe probar carga de la pagina
* Se debe probar registro exitoso. 

##### Pruebas Automatizadas Negativas de Limites y Condiciones Extremas
Se deben implememntar pruebas automatizadas negativas que permitan validar el comportamiento del sistema ante datos ingresados por el usuario no esperados.
* Probar datos de limite para garantizar la estabilidad de la plataforma.
* Validar que la combinacion de usuario y contrasena pertenecen al usuario de la sesion.
* Probar caracteres o datos invalidos.

##### Pruebas E2E
Se implementarán las pruebas automatizadas positivas que permitirán verificar el correcto funcionamiento del sistema cuando se realice el flujo completo de la funcionalidad que para este escenario, el cual consta de ingresar a la pantalla de inicio de sesion de la aplicacion, iniciar sesion, una vez en la pagina principal escoger la opcion "Registrar servicio", realizar el registro del servicio y guardar los cambios.

##### Pruebas exploratorias usando Rippers
Se implementarán las pruebas de exploración sistemática de interfaz gráfica o GUI haciendo uso del API RIPuppet, con la finalidad de simular el comportamiento de un usuario y buscan reconstruir el flujo de interacción y experiencia del mismo para comprobar que está correctamente construido y que las funcionalidades requeridas para la aplicación son satisfechas.
***
#### MockUp de Interfaz Grafica

Interfaz de registro de Servicio
![mockup 1](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/111403006/7ae3741d-9df0-4d1c-8da2-76b4681b3860)

Interfaz de registro de Servicio con error de validacion de datos
![mockup 2](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/111403006/c930ada4-c4fa-4dce-9112-4fae4fec41fb)
