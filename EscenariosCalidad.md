# Escenarios de Calidad para los Atributos escogidos

## Escalabilidad
#### Escenario # 1 
Historias de Usuario asociadas: [HU-M-04]()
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
            <td>Seleccionar la opción para registrarse a un evento masivo como competencias o salidas deportivas</td>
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
            <td colspan=2>Registro exitoso de hasta 1000 usuarios simultáneos</td>
            <td colspan=2>95% de las vecess</td>
        </tr>
    </tbody>
</table>

#### Escenario # 2
Historias de Usuario asociadas:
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
            <td colspan=2>Envío exitoso de alertas y cambios a los deportistas en tiempo real</td>
            <td colspan=2>Hasta 1000 usuarios simultáneos</td>
        </tr>
    </tbody>
</table>

## Disponibilidad
#### Escenario # 1 
Historias de Usuario asociadas: [HU-W-02]() 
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
Historias de Usuario asociadas: [HU-W-07]() 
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


### Confidencialidad

| ID | ASR | HU ligado |
|----|-----|-----------|
| **_ASR 5_** | **Como** Usuario de SportApp, **cuando** exista un ingreso a la plataforma **dado que** el sistema opera normalmente, **quiero** que se garantice que el ingreso al sistema haya sido autorizado por mi mismo  **para** garantizar que si sea yo el que hace uso de mi perfil. **Esto debe suceder** 100% de las veces. | [HU-M-01](HU-M-01) [HU-W-01](HU-W-01) |
| **_ASR 6_** | **Como** Prestador de SportApp, **cuando** este ofreciendo un evento deportivo dentro de la plataforma **dado que** el sistema opera normalmente, **quiero** que se garantice que solo yo puedo ver los datos privados del evento **para** proteger mi informacion confidencial de negocio. **Esto debe suceder** 100% de las veces. | [HU-W-02](HU-W-02) [HU-B-02](HU-B-02) |


### Integridad

| ID | ASR | HU ligado |
|----|-----|-----------|
| **_ASR 7_** | **Como** Usuario de SportApp, **cuando** haga una reservacion para una cita con deportologo **dado que** el sistema opera normalmente, **quiero** ser el unico capaz de modificar la reserva **para** garantizar que solo la persona que crea reservas pueda modificarlas. **Esto debe suceder** 100% de las veces. | [HU-B-06](HU-B-06)  [HU-W-06](HU-W-06)  [HU-M-05](HU-M-05) |
| **_ASR 8_** | **Como** Prestador de Servicios en SportApp, **cuando** haga la creacion de un evento deportivo **dado que** el sistema opera normalmente, **quiero** ser el unico capaz de modificar las condiciones de dicho evento **para** garantizar que solo la persona que crea evenetos pueda modificarlas. **Esto debe suceder** 100% de las veces. | [HU-W-03](HU-W-03)  [HU-B-03](HU-B-03)  |

### Flexibilidad


### Latencia

