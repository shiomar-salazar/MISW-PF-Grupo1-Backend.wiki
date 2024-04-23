## HU-W-07
| ID          | HU-W-07 |
|-------------|------|
| Nombre      | Generar Alerta/Notificacion Web |
| Descripción | **Como** Usuario de SportApp **quiero** ser capaz generar una alerta de accidente desde la aplicación Web o enviar una notificación de forma masiva en caso de sufrir algún percance durante mis actividades deportivas **Para** poder recibir un asistencia oportuna. |
| Puntos      | 3 |
|Criterios de aceptación | La página debe ser responsive |
| | Se debe visualizar un botón “Alarma” en la ventana de registro de entrenamiento.  |
| | El botón “Alarma” debe tener un tamaño que sea fácil de identificar y sea llamativo. |
| | Una vez se dé clic sobre el botón “Alarma” se debe visualizar una notificación informando que el envio de la alarma fue exitoso.  |
| |  Debe llegarle un correo a los contactos de emergencia registrados del usuario con el asunto “SportApp Notificación de Alerta”, y la siguiente información: usuario, longitud, latitud y descripción del mensaje. |
| | En caso de que el proceso falle tambien se debe mostrar una notificación informando que el envio de la alarma no se pudo realizar. |

***
#### Actividades
- [ ]  Creacion de la interfaz grafica de la plataforma Web para generar una alerta de accidente.
- [ ] Integracion de API del Servicio Backend con Interfaz Grafica de plataforma web.
- [ ] Creacion de pruebas E2E para la validacion del flujo correcto de trabajo.
***
#### MockUp de Interfaz Grafica

![image](https://github.com/shiomar-salazar/MISW-PF-Grupo1-Backend/assets/110913673/24f797b4-53b1-41cf-8637-95786d98cd8b)
