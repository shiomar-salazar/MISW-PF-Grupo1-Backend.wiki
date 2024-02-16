# Vista de Despliegue

## Modelo
El modelo presentado solo representa la vista y los elementos necesarios para entender las tacticas y los tradeoff seleccionados para los [ASR escogidos](ASR_S4y5), los modelos mas generales se encuentran en la seccion de [Vision de Arquitectura](VisionArq)

![Despliegue_S4](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/111320185/c632445d-fa28-48f1-9c33-dc334a0fb0d4)

[Enlace para Imagen ampliada](https://uniandes-my.sharepoint.com/:i:/g/personal/s_salazarc_uniandes_edu_co/EQbFLx9oFZlMi8Csr6M8L0EBuYm6PxoYvh8H8cUwvNFk9A?e=BXVKAO)


### Tácticas Utilizadas
* Uso de diferentes Zonas de disponibilidad para la prevencias de fallas de hardware y favorecer la **Disponibilidad**.
* Táctica de Ping-Echo para de la deteccion de fallas y favorecer la **Disponibilidad**.
* Táctica de Retiro de la Operacion para el manejo de fallas y favorecer la **Disponibilidad**.
* Táctica de Manejo de Excepciones para el Enmascaramiento de errores y favorecer la **Disponibilidad**.
* Táctica de Escalamiento Horizontal para manejar los recursos y favorecer la **Latencia** (Desempeño).
* Táctica de Limitar Tiempo de Ejecucion para controlar el acceso a los recursos y favorecer la **Latencia** (Desempeño).


## Razonamiento sobre Principales decisiones de Diseño

| Decision de Diseño | Razonamiento |
|--------------------|--------------|
| Uso de diferentes zonas de disponibilidad en una misma region | Esta decision de diseño se basa en el uso de un cluster de Kubernetes por zona de disponibilidad pero considerando varias zonas dentro de la misma region para evitar que los riesgos de indisponibilidad de hardware afecten al sistema como un unico punto de falla, cada cluster tendra la capacidad de escalar diferentes Pods segun las demandas que se tengan en el sistema. |
| Ping-Echo | Esta táctica nos permitira detectar fallas antes de que el sistema se vea afectado, lo que habilita la capacidad de tomar acciones preventivas y evitar que los usuarios fianles sientan los efectos de las fallas. |
| Manejo de Excepciones | Usaremos esta tactica para que tanto el load balancer de GCP como los Ingress load balancer de cada cluster en cada zona del despliegue detecten cualquier tipo de error se puedan tomar acciones correctivas como diriguir el trafico a otra instancia u otro pod disponible. |
| Escalamiento Horizontal | Esta táctica va de la mano con las anteriores ya que se quiere configurar el escalamiento Horizontal de los Pods mas significativos (Como el Gestor de Monitoreo, el Gestor de Usuarios o el Gestor de Entrenamientos) para que se puedan atender los picos de trafico que presente el sistema, pero tambien usar el escalamiento Horizontal como metodo de recuperacion de fallas, mediante el aprovisionamiento de nuevos Pods en caso de fallos en los Pods actuales. |
| Retiro de la Operacion | Con esta táctica esperamos poder retirar de la operacion los Pods que se encuentren incapacitados para responder y poder proceder a su reinicio o restauracion para luego re-integrarlos a la operacion de forma que puedan procesar eventos nuevamente. |
| Limitar tiempo de Ejecucion | Con estas táctica se espera limitar el uso de recursos y desechar peticiones que esten consumiendo muchos recursos para evitar saturar el sistema, las peticiones desechadas afectaran a un numero muy pequeño de usuarios finales que tendran que volver a enviar la peticion previamente descartada. |
