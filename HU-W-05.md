## HU-W-05
| ID          | HU-W-05 |
|-------------|------|
| Nombre      | HomePage Calendario Web |
| Descripción | **Como** Usuario de SportApp **quiero** ver en mi homepage el calendario de mi plan de entrenamiento y alimentacion **Para** poder hacer mi rutina de entrenamiento o cuidar mi dieta. |
| Puntos      | 3 |
|Criterios de aceptación | * Se debe ingresar autenticado como Usuario Deportista|
| | * Se debe visualizar una tabla con las fechas y entrenamiento a realizar de la semana en curso. |
| | * Se debe visualizar una tabla con las fechas y el plan de alimentacion de la semana en curso. |
| | * Se debe tener un espacio para listar los Eventor cercanos |
| | * Se debe tener un boton para ver los planes de alimentacion y entrenamiento |

***
#### Actividades
- [ ]  Creacion de la interfaz grafica de la plataforma Web para el homePage.
- [ ] Integracion de API del Servicio Backend con Interfaz Grafica de plataforma web.
- [ ] Creacion de pruebas E2E para la validacion del flujo correcto de trabajo.
***

**Pruebas a Realizar**
* Pruebas unitarias automatizadas
Se deben implementar pruebas unitarias automatizadas que seran ejecutadas por el pipeline de intgeracion continua cuando se genere algun proceso de despliegue.

Se debe probar carga de la pagina
Se debe probar que se cargue la tabla con la informacion de la semana
Se deben implememntar pruebas que permitan validar el comportamiento del sistema ante servicios no disponibles


**Pruebas E2E**

Se debe permitir que se realice el flujo completo de la funcionalidad que para este escenario, consta de Hacer Login en el Sistema e ingresar al Home, cuando se ingresa al Home se debe cargar la informacion de los planes para la semana.

#### MockUp de Interfaz Grafica
![image](https://github.com/shiomar-salazar/MISW-PF-Grupo1-Backend/assets/65821560/b9bfc75f-2b98-4894-bad6-b84c99c357fe)


#### Evidencias de Pruebas en Interfaz Gráfica

| ID          | HU-W-05 |
|-------------|------|
| Login de la aplicacion | <img width="1680" alt="image" src="https://github.com/shiomar-salazar/MISW-PF-Grupo1-Backend/assets/65821560/733dbe57-9cee-4141-ba55-ac8441ad44a8">|
|  |<img width="1680" alt="image" src="https://github.com/shiomar-salazar/MISW-PF-Grupo1-Backend/assets/65821560/a9caec81-a8ee-4679-8b99-9790d07814d7"> |
| Se muestran los planes del usuario | <img width="1680" alt="image" src="https://github.com/shiomar-salazar/MISW-PF-Grupo1-Backend/assets/65821560/0e4b9879-a977-4f56-ba4f-7a346d2fbf46">|
|       | |
