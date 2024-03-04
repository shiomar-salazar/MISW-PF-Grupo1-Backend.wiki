> El Experimento sufrio una pequeña modificacion, segun los comentarios del tutor, se puede ver la version mas actualizada del experimento [aqui](DisenoExperi2) 

## Experimento #2: Reduccion de Latencia en el Registro de Usuarios Simultaneos

### Hipotesis de Diseño:
Con el experimento se espera poder comprobar los siguientes comportamientos:

* El establecimiento de parametros base en temas de instancias de Escalamiento Horizontal que nos sirvan como punto de partida al momento del desarrollo del proyecto final nos ayude reducir el riesgo, la incertidumbre y el consumo de recursos .
* Determinar si es necesaria la aplicacion de nuevas tacticas dado el efecto negativo de la Táctica de Retiro de la Operacion ante la indisponibilidad del servico de registro de usuarios.

### Puntos de Sensibilidad: 
Garantizar que el sistema puedo procesar las peticiones de registro de usuario de al menos **1000 nuevos usuarios concurrentes*** con un tiempo de respuesta menor a **3 segundos** por cada peticion.

### Historia de Arquitectura Asociada
**Como** usuario, **cuando** envíe el formulario para registrarme en la aplicación **dado que** el sistema opera normalmente, **quiero** obtener una notificación de que la operación fue exitosa y también la clasificación en el grupo de riesgo y recomendación de los planes **para** iniciar un entrenamiento adecuado, basado en mis características fisiológicas, historial deportivo y lugar de residencia. **Esto debe suceder** en menos de 3 segundos

### Diagrama de Implementacion del Experimento:
![Diagrama_Experimento2](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/111320185/2db073d1-639c-447f-a645-f9b5729460d3)

### Pasos para el Despliegue:

Debemos autenticarnos a Artifactory Registry con nuestra cuenta de GCP desde una terminal

```bash
gcloud auth configure-docker us-central1-docker.pkg.dev
```
Realizamos la construcción de las imágenes de los microservicios
```bash
docker build -t us-central1-docker.pkg.dev/proyecto1-experimentos/experimentos-misw4501-g1/gentrenamientos:1.0 --target prod .
```
```bash
docker build -t us-central1-docker.pkg.dev/proyecto1-experimentos/experimentos-misw4501-g1/gservicios:1.0 --target prod .
```
Procedemos a subir las imagenes creadas al Artifact Registry.
```bash
docker push us-central1-docker.pkg.dev/proyecto1-experimentos/experimentos-misw4501-g1/gentrenamientos:1.0
```
```bash
docker push us-central1-docker.pkg.dev/proyecto1-experimentos/experimentos-misw4501-g1/gservicios:1.0
```
Creación de la red virtual del proyecto:
```bash
gcloud compute networks create vpn-proyecto1-experimentos --project=proyecto1-experimentos --subnet-mode=custom --mtu=1460 --bgp-routing-mode=regional
```
Creación de la subred correspondiente a los Pods del proyecto:
```bash
gcloud compute networks subnets create red-proyecto1-experimentos --range=192.168.32.0/19 --network=vpn-proyecto1-experimentos --region=us-central1 --project=proyecto1-experimentos
```

Creación de la subred correspondiente a la Base de datos que se utilizará en el proyecto:
```bash
gcloud compute addresses create red-dbs-proyecto1-experimentos --global --purpose=VPC_PEERING --addresses=192.168.0.0 --prefix-length=24 --network=vpn-proyecto1-experimentos --project=proyecto1-experimentos
```

Conceder accesos a la red virtual:
```bash
gcloud services vpc-peerings connect --service=servicenetworking.googleapis.com --ranges=red-dbs-proyecto1-experimentos --network=vpn-proyecto1-experimentos --project=proyecto1-experimentos
```

Adicion de regla de firewall:
```bash
gcloud compute firewall-rules create allow-db-ingress --direction=INGRESS --priority=1000 --network=vpn-proyecto1-experimentos --action=ALLOW --rules=tcp:5432 --source-ranges=192.168.1.0/24 --target-tags=basesdedatos --project=proyecto1-experimentos
```

**Datos de Creacion de la Base de Datos**
```bash
-> Instancia:
	Nombre: postgres
	Contraseña: postgres
	Versión: PostgreSQL 15
	Región: us-central1
	Disponibilidad zonal: Única

-> Maquina y Almacenamiento:
	Tipo de máquina: De núcleo compartido, 1 core y 1.7 GB de RAM
	Almacenamiento 10 GB de HDD
	No habilitar los aumentos automáticos de almacenamiento.

-> Conexiones:
	Asignación de IP de la instancia: privada
	Red: vpn-proyecto1-experimentos
	Rango de IP asignado: red-dbs-proyecto1-experimentos
```

Creacion de Clusters de Kubernetes
```bash
No usar Copilot
Nombre Kubernetes: proyecto1-experimentos
Red: vpn-proyecto1-experimentos
Subred del nodo: red-proyecto1-experimentos
Nodos: 2
Autoescalamiento de Nodos: minimo 1 maximo 3
Resto de configuraciones en default
```

Acceder al cluster de Kubernetes desde la consola
```bash
gcloud container clusters get-credentials proyecto1-experimentos --region us-central1 --project proyecto1-experimentos
```

Implementación de los secrets
```bash
kubectl apply -f secrets-exp2.yml
```

Realizamos el despliegue de los servicios del proyecto
```bash
kubectl apply -f k8s-experimento2.yaml	
```

Realizamos el despliegue del ingress del proyecto
```bash
kubectl apply -f k8s-ingress-deployment2.yaml	
```

### Diseño y Ejecicion de Pruebas:

#### Prueba diseñada:
* Utilizando la Herramienta JMeter se simularan 50 usuarios que se registraran en el sistema de forma concurrente.
* Utilizando la Herramienta JMeter se simularan 1000 usuarios que se registraran en el sistema de forma concurrente.


#### Configuracion de JMeter:

![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/110913673/bdc022ed-a039-4e2d-ae61-a40ef9c22091)

![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/110913673/a78697b7-9ed6-4777-b44b-cfa9d1c76f58)

#### Configuracion de Kubernetes GCP:

![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/110913673/3c8e263a-7ef4-44f1-9890-977e2eb7ad48)

***

#### Caso 1:

| Usuarios | Rampa up | Tiempo de la prueba (minutos) |
|----------|------------|------------|
| Microservicio de Gestor de Entrenamientos |  1 | 2 |

| Servicios |No. de instancias|
|----------|------------|
| Microservicio de Gestor de Entrenamientos |  Minimas 1, Maxima 1 |
| Microservicio de Gestor de Servicios |  Minimas 1, Maxima 1 |
| Microservicio de Gestor de Usuarios| Minimas 1, Maxima 1 |

#### Evidencias:

##### Estadistica Resultados JMeter

![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/110913673/98429584-d65f-4645-9d35-67cc4f909e7f)

![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/110913673/d0bfe445-f1b1-40cd-bf23-d4eba7a31395)

##### Estadisticas GCP

![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/110913673/61174f0a-9e71-46e5-a8e4-c1d43bf07fc3)

***
#### Caso 2:

| Servicio | Instancias | Resultados |
|----------|------------|------------|
| CloudFunction de Notificaciones Masivas | Minimas 0, Maxima 2 | Disponibilidad al 100% |
| CloudFunction de Notificaciones de Alerta | Minimas 0, Maxima 2 | Disponibilidad al 100% |
| Microservicio de Gestor de Entrenamientos |  Minimas 2, Maxima 3 | Disponibilidad al 100% |
| Microservicio de Gestor de Servicios |  Minimas 2, Maxima 3 | Disponibilidad al 100% |
| Total | | Disponibilidad al 100% |


#### Evidencias:

##### Estadistica Resultados JMeter
* Notificación Servicios
<img width="800" alt="unknown" src="https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/58e75d6a-94cc-4105-bf24-475dff3450da">


* Almarmas Entrenamientos
<img width="800" alt="unknown" src="https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/b349f4b9-a6ab-412f-b743-65ff8a690fe5">



##### Estadisticas GCP
* General
<img width="800" alt="unknown" src="https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/1a6326f0-0a73-4cf0-aca4-1f3318c11434">

* Tópico Alarmas
<img width="800" alt="unknown" src="https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/52d541b2-0f62-42d1-9665-9fb5eb721b7f">

<img width="800" alt="unknown" src="https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/43857304-83aa-4cfb-b803-0919ac265579">


* Tópico notificaciones
<img width="800" alt="unknown" src="https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/071c3869-5a16-4a5a-9bb1-e396a19c4ac3">

<img width="800" alt="unknown" src="https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/448337c5-cb7d-46d4-af3e-17a27a2327af">


* Función Alarmas
<img width="800" alt="unknown" src="https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/b55b7c2f-21e9-4da6-a362-e7f13c4c3dc3">

<img width="800" alt="unknown" src="https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/6fe8ba15-b369-4b21-b9b1-b35fdc74ec62">


* Función Notificaciones
<img width="800" alt="unknown" src="https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/9f696cf8-305a-4016-a826-90a1c58e1909">

<img width="800" alt="unknown" src="https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/afa02796-0672-4358-bc3e-dfc6626e722e">



**Se confirma la recepcion de las Notificaciones por Correo teniendo 500 Alertas y 250 Notificaciones Masivas.**

![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/111320185/f20e5dca-a15d-4101-a848-8a8163da915a)

Con estos valores de email recibidos se obtienen los valores de Disponibilidad generados por las funciones cloud function ya que:

`% Disponibilidad = (Email recibidos / Peticiones encoladas por los microservicios) * 100`

Es decir para el CloudFunction de Notificaciones Masivas:

`% Disponibilidad = (250/ 250) * 100 = 100%`

Y el CloudFunction de Notificaciones de Alerta:

`% Disponibilidad = (500 / 500) * 100 = 100%`

***

### Resultados Obtenidos:
#### Priorizacion de Cola de Mensajes Pub/Sub.
| Resultado | Situacion | Solucion Planteada |
|-----------|-----------|--------------------|
| **Fallido** | Dada a limitaciones de la herramienta de Pub/Sub ofrecida por GCP no es posible que la cola priorice mensajes encolados. | Se cambio la arquitectura, para tener dos colas de mensajes y dos GCP CloudFunctions que se encarguen de hacer el envio de los correos correspondientes a la hora de los usuarios hagan uso de las notificaciones. |

#### Envio de Correo de Notificacion usando GCP CloudFunctions con funciones de python.
| Resultado | Situacion | Solucion Planteada |
|-----------|-----------|--------------------|
| **Fallido** | Recientemente han habido cambios en la politicas de acceso SMTP de los principales proveedores de correo electronico imposibilitando el uso de Librerias Basicas de Python para el envio de los correos. | Uso de los servicios de GCP SendGrid Email que nos permite hace runa facil configuracion de servidores SMTP para el envio de hasta 10,000 correos al mes de forma gratuita. |

#### Establecimiento de Intancias minimas para cumplimiento de Requisitos de Calidad de Disponibilidad.
| Resultado | Situacion |
|-----------|-----------|
| **Exitoso** | Como se vio en la seccion anterios usando los numeros de instancias planteados (entre 2 y 3 en los microservicios para el encolamiento de las notificaciones y entre 0 y 2 para los CloudFunctions que lanzan los envios de Emails) se puede cumplir con la disponibilidad de las notificaciones al 99.99% |

### Conclusiones:

Del experimiento podemos concluir lo siguiente:

* Se debe actualizar la arquitectura para el uso de 2 colas de mensajes y 2 cloud functions que se encarguen del envio de las notificaciones.
* Al momento de la implementacion de los Microservicios Finales del proyecto, se debe considerar el uso de 2 instancias minimas por cluster para cumplir con los requisitos minimos de calidad.
* Se debe desechar el uso de Cluster creados con Autopilot para el despliegue final ya que limita la libertad de escalamiento.

#### Video de la Ejecucion del Experimento:
[Video de la Ejecucion del Experimento]()