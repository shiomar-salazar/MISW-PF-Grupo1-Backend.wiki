# Vista de Concurrencia

### Modelo

El modelo presentado solo representa la vista de concurrencia y los elementos necesarios para entender las tacticas y los tradeoff seleccionados para los [ASR escogidos](ASR_S4y5), los modelos mas generales se encuentran en la seccion de [Vision de Arquitectura](VisionArq)

#### Escenario de Concurrencia

![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/27ae7bcc-b811-49c3-bdc0-27fc80422d84)



#### Vista General del Proceso

![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/afb3c86d-c70d-4265-83eb-c31c1c7298ea)


[Enlace Imagen Ampliada](https://uniandes-my.sharepoint.com/:i:/g/personal/s_salazarc_uniandes_edu_co/Efxm3IqnEhhIk-IPHMXVPtUBoqs4AW7WKPfb8b0rjNBV7Q?e=M1Kl4F)

#### Vista de Concurrencia

![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/8f2a29f6-2a6a-4d15-ab7f-1468536ed2b7)



[Enlace Imagen Ampliada](https://uniandes-my.sharepoint.com/:i:/g/personal/s_salazarc_uniandes_edu_co/EdBDtmk3HC9DkYpVLWfbvq4BXmkIgjerbfnOSZvEkD7Mpw?e=DqV4YV)

### Tácticas y patrones Utilizados

* Táctica de Introducir concurrencia que permita ejecutar varios procesos en paralelo lo que permita mantener estable la plataforma ante aumento de trafico temporal.
* Táctica de Incrementar recursos  permitiedo el escalamiento horizontal para crear nuecos recursos que pueda favorecer ejecutar varios procesos en paralelo mejorando el (Desempeño).
* Patron equilibrador de carga que permitira  realizar una división de las peticiones entre los diferentes recursos o instancias disponibles  para cada servicio  envian la peticion a un unico nodo de ejecucion, adicional tambien permite abstraer al usuario de errores. Tambien permite que en caso de ser necesario incluir mayor capacidad o nodos de ejeución esto sea imperceptible para el usuario.
* Bajo Acoplamiento dado que se se utilizan componentes intermediarios en el caso de las colas Pub/Sub que permite asbtraer el funcionamiento de las notificaciones.
* Alta Cohesion  y principio de responsabilidad unica ya que cada componete esta pensando para cumplir una funcion dentro del dominio del negocio agrupando las funcionalidades que estan asociadas a este dominio.


## Razonamiento sobre Principales decisiones de Diseño

| Decision de Diseño | Razonamiento |
|--------------------|--------------|
| Balanceo de Carga |  Esta desicion de diseño favorece el manejo de redundancia activa maneteneniendo varios nodos disponibles para atender el incremento de peticiones de los usuarios.|
| Incrementar Recursos |  Esta desicion de diseño permite que el sistema automaticamente escale ante un incremento de peticioes o usuarios cocurrentes, esto puede ser programado o automatico manteniendo un minimo ó maximo segun lo identificado en estadisticas o experimentos.|