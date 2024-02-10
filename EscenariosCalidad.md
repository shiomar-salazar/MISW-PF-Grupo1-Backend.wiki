# Escenarios de Calidad para los Atributos escogidos

## Escalabilidad
#### Escenario # 1 
Historias de Usuario asociadas: [HU-M-04](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/wiki/HU-M-04), [HU-B-05](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/wiki/HU-B-05), [HU-B-06](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/wiki/HU-B-06) 
<table>
    <thead>
        <tr>
            <th>Fuente</th>
            <th>Estimulo</th>
            <th>Artefacto</th>
            <th>Ambiente</th>            
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>administrador de SportApp</td>
            <td>publicar en la aplicacion la programacion de un evento masivo como competencias o salidas deportivas</td>
            <td>Sistema</td>
            <td>Sobrecarga</td>            
        </tr>
    </tbody>
    <thead>
        <tr>
            <th colspan=2>Respuesta</th>
            <th colspan=2>Medida de la Respuesta</th>
        </tr>
    </thead>
    <tbody> 
        <tr>
            <td colspan=2>Registro exitoso de hasta 1000 usuarios simultáneos</td>
            <td colspan=2>95% de las veces</td>
        </tr>
    </tbody>
</table>

#### Escenario # 2
Historias de Usuario asociadas: [HU-B-07](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/wiki/HU%E2%80%90B%E2%80%9007)
<table>
    <thead>
        <tr>
            <th>Fuente</th>
            <th>Estimulo</th>
            <th>Artefacto</th>
            <th>Ambiente</th>            
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>administrador de SportApp</td>
            <td>enviar alertas y cambios a deportistas que estén participando en un evento masivo como travesías de ciclomontañismo o maratones</td>
            <td>Sistema</td>
            <td>Sobrecarga</td>            
        </tr>
    </tbody>
    <thead>
        <tr>
            <th colspan=2>Respuesta</th>
            <th colspan=2>Medida de la Respuesta</th>
        </tr>
    </thead>
    <tbody> 
        <tr>
            <td colspan=2>Envío exitoso de alertas y cambios en tiempo real para hasta 1000 usuarios simultáneos</td>
            <td colspan=2>95% de las veces</td>
        </tr>
    </tbody>
</table>

## Disponibilidad
#### Escenario # 1 
Historias de Usuario asociadas: [HU-W-02](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/wiki/HU-W-02), [HU-B-02](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/wiki/HU-B-02) 
<table>
    <thead>
        <tr>
            <th>Fuente</th>
            <th>Estimulo</th>
            <th>Artefacto</th>
            <th>Ambiente</th>            
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>usuario de SportApp</td>
            <td>Seleccionar la opción para registrarse en la aplicacion</td>
            <td>Sistema</td>
            <td>Operacion normal</td>            
        </tr>
    </tbody>
    <thead>
        <tr>
            <th colspan=2>Respuesta</th>
            <th colspan=2>Medida de la Respuesta</th>
        </tr>
    </thead>
    <tbody> 
        <tr>
            <td colspan=2>Registro exitoso de un usuario nuevo</td>
            <td colspan=2>99.99% de las veces</td>
        </tr>
    </tbody>
</table>

#### Escenario # 2 
Historias de Usuario asociadas: [HU-B-07](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/wiki/HU%E2%80%90B%E2%80%9007) 
<table>
    <thead>
        <tr>
            <th>Fuente</th>
            <th>Estimulo</th>
            <th>Artefacto</th>
            <th>Ambiente</th>            
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>usuario de SportApp (plan intermedio y premium)</td>
            <td>Realizar practica deportiva con los dispositivos de medicion conectados a la aplicacion movil</td>
            <td>Sistema</td>
            <td>Operacion normal</td>            
        </tr>
    </tbody>
    <thead>
        <tr>
            <th colspan=2>Respuesta</th>
            <th colspan=2>Medida de la Respuesta</th>
        </tr>
    </thead>
    <tbody> 
        <tr>
            <td colspan=2>Sistema de monitoreo funcionando correctamente</td>
            <td colspan=2>99.99% de las veces</td>
        </tr>
    </tbody>
</table>


## Confidencialidad

#### Escenario # 1 
Historias de Usuario asociadas: [HU-M-01](HU-M-01) [HU-W-01](HU-W-01)
<table>
    <thead>
        <tr>
            <th>Fuente</th>
            <th>Estimulo</th>
            <th>Artefacto</th>
            <th>Ambiente</th>            
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Usuario de SportApp</td>
            <td>Ingresar a la aplicacion con mi usuario y contraseña</td>
            <td>Sistema</td>
            <td>Operacion normal</td>            
        </tr>
    </tbody>
    <thead>
        <tr>
            <th colspan=2>Respuesta</th>
            <th colspan=2>Medida de la Respuesta</th>
        </tr>
    </thead>
    <tbody> 
        <tr>
            <td colspan=2>Garantizar que mis credenciales son correctas antes de acceder a mi perfil</td>
            <td colspan=2>100% de las veces.</td>
        </tr>
    </tbody>
</table>

#### Escenario # 2 
Historias de Usuario asociadas: [HU-W-02](HU-W-02) [HU-B-02](HU-B-02)
<table>
    <thead>
        <tr>
            <th>Fuente</th>
            <th>Estimulo</th>
            <th>Artefacto</th>
            <th>Ambiente</th>            
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Prestador de Servicios en SportApp</td>
            <td>Crear la oferta de un evento deportivo y/o servicio en la plataforma</td>
            <td>Sistema</td>
            <td>Operacion normal</td>            
        </tr>
    </tbody>
    <thead>
        <tr>
            <th colspan=2>Respuesta</th>
            <th colspan=2>Medida de la Respuesta</th>
        </tr>
    </thead>
    <tbody> 
        <tr>
            <td colspan=2>Solo el creador del servicio pueda ver los detalles internos del evento</td>
            <td colspan=2>100% de las veces.</td>
        </tr>
    </tbody>
</table>

## Integridad
#### Escenario # 1 
Historias de Usuario asociadas: [HU-B-06](HU-B-06)  [HU-W-06](HU-W-06)  [HU-M-05](HU-M-05)
<table>
    <thead>
        <tr>
            <th>Fuente</th>
            <th>Estimulo</th>
            <th>Artefacto</th>
            <th>Ambiente</th>            
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>usuario de SportApp</td>
            <td>Reservacion de una cita con un deportologo</td>
            <td>Sistema</td>
            <td>Operacion normal</td>            
        </tr>
    </tbody>
    <thead>
        <tr>
            <th colspan=2>Respuesta</th>
            <th colspan=2>Medida de la Respuesta</th>
        </tr>
    </thead>
    <tbody> 
        <tr>
            <td colspan=2>Solo el usuario pueda modificar la reservacion</td>
            <td colspan=2>100% de las veces.</td>
        </tr>
    </tbody>
</table>

#### Escenario # 2 
Historias de Usuario asociadas: [HU-W-03](HU-W-03)  [HU-B-03](HU-B-03)  
<table>
    <thead>
        <tr>
            <th>Fuente</th>
            <th>Estimulo</th>
            <th>Artefacto</th>
            <th>Ambiente</th>            
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Prestador de Servicios en SportApp</td>
            <td>Registre un evento de dentro de la plataforma</td>
            <td>Sistema</td>
            <td>Operacion normal</td>            
        </tr>
    </tbody>
    <thead>
        <tr>
            <th colspan=2>Respuesta</th>
            <th colspan=2>Medida de la Respuesta</th>
        </tr>
    </thead>
    <tbody> 
        <tr>
            <td colspan=2>Solo el creador pueda modificar los detalles del evento ofrecido</td>
            <td colspan=2>100% de las veces.</td>
        </tr>
    </tbody>
</table>


## Flexibilidad

#### Escenario # 1 
Historias de Usuario asociadas: [HU-W-03](HU-W-03)  [HU-B-03](HU-B-03)
<table>
    <thead>
        <tr>
            <th>Fuente</th>
            <th>Estimulo</th>
            <th>Artefacto</th>
            <th>Ambiente</th>            
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Usuario de SportApp (Prestador de servicios)</td>
            <td>Registro de un nuevo servicio y/o producto</td>
            <td>Sistema</td>
            <td>Operación normal</td>            
        </tr>
    </tbody>
    <thead>
        <tr>
            <th colspan=2>Respuesta</th>
            <th colspan=2>Medida de la Respuesta</th>
        </tr>
    </thead>
    <tbody> 
        <tr>
            <td colspan=2>El sistema permita el registro exitoso de un servicio y/o producto nuevo.</td>
            <td colspan=2>En menos de 10 minutos/hombre.</td>
        </tr>
    </tbody>
</table>

#### Escenario # 2 

Historias de Usuario asociadas: [HU-M-02](HU-M-02) [HU-W-04](HU-W-04) [HU-B-04](HU-B-04)
<table>
    <thead>
        <tr>
            <th>Fuente</th>
            <th>Estimulo</th>
            <th>Artefacto</th>
            <th>Ambiente</th>            
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Usuario de SportApp</td>
            <td>Creación de un nuevo plan de entrenamiento</td>
            <td>Sistema</td>
            <td>Operación normal</td>            
        </tr>
    </tbody>
    <thead>
        <tr>
            <th colspan=2>Respuesta</th>
            <th colspan=2>Medida de la Respuesta</th>
        </tr>
    </thead>
    <tbody> 
        <tr>
            <td colspan=2>El sistema permite realizar la creación de un nuevo plan de entrenamiento de forma exitosa.</td>
            <td colspan=2>En menos de 5 minutos/hombre.</td>
        </tr>
    </tbody>
</table>

## Latencia


#### Escenario # 1 
Historias de Usuario asociadas: [HU-M-04](HU-M-04)  [HU-M-07](HU-M-07)  [HU-W-08](HU-W-08)
<table>
    <thead>
        <tr>
            <th>Fuente</th>
            <th>Estimulo</th>
            <th>Artefacto</th>
            <th>Ambiente</th>            
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Usuario de SportApp</td>
            <td>Registro de sesion derpotiva o entrenamiento</td>
            <td>Sistema</td>
            <td>Operación normal</td>            
        </tr>
    </tbody>
    <thead>
        <tr>
            <th colspan=2>Respuesta</th>
            <th colspan=2>Medida de la Respuesta</th>
        </tr>
    </thead>
    <tbody> 
        <tr>
            <td colspan=2>El sistema debe realizar los calculos de indicadores de salud como FTP y VO2 max de forma exitosa.</td>
            <td colspan=2>En menos de 3 segundos.</td>
        </tr>
    </tbody>
</table>


#### Escenario # 2
Historias de Usuario asociadas: [HU-B-02](HU-B-02)  [HU-W-03](HU-W-03) 
<table>
    <thead>
        <tr>
            <th>Fuente</th>
            <th>Estimulo</th>
            <th>Artefacto</th>
            <th>Ambiente</th>            
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Usuario de SportApp</td>
            <td>Registro de Usuario</td>
            <td>Sistema</td>
            <td>Operación normal</td>            
        </tr>
    </tbody>
    <thead>
        <tr>
            <th colspan=2>Respuesta</th>
            <th colspan=2>Medida de la Respuesta</th>
        </tr>
    </thead>
    <tbody> 
        <tr>
            <td colspan=2>El sistema debe generar una notificación indicando que la operación fue exitosa y también la clasificación en el grupo de riesgo y recomendación de los planes</td>
            <td colspan=2>En menos de 3 segundos.</td>
        </tr>
    </tbody>
</table>
