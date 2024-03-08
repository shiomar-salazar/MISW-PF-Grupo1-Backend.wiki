> El Experimento sufrio una pequeña modificacion, segun los comentarios del tutor, se puede ver la version mas actualizada del experimento [aqui](DisenoExperi2) 

## Experimento #2: Reduccion de Latencia en el Registro de Usuarios Simultaneos

### Hipotesis de Diseño:
Con el experimento se espera poder comprobar los siguientes comportamientos:

* El establecimiento de parametros base en temas de instancias de Escalamiento Horizontal que nos sirvan como punto de partida al momento del desarrollo del proyecto final nos ayude reducir el riesgo, la incertidumbre y el consumo de recursos .
* Determinar si es necesaria la aplicacion de nuevas tacticas dado el efecto negativo de la Táctica de Retiro de la Operacion ante la indisponibilidad del servico de registro de usuarios.

### Puntos de Sensibilidad: 
Garantizar que el sistema puedo procesar las peticiones de registro de usuario de al menos **1000 nuevos usuarios concurrentes** con un tiempo de respuesta menor a **3 segundos** por cada peticion.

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
docker build -t us-central1-docker.pkg.dev/proyecto1-experimentos/experimentos-misw4501-g1-exp2/gusuarios:1.0 --target prod .
```
```bash
docker build -t us-central1-docker.pkg.dev/proyecto1-experimentos/experimentos-misw4501-g1-exp2/gentrenamientos:1.0 --target prod .
```
```bash
docker build -t us-central1-docker.pkg.dev/proyecto1-experimentos/experimentos-misw4501-g1-exp2/gplannutricional:1.0 --target prod .
```
Procedemos a subir las imagenes creadas al Artifact Registry.
```bash
docker push us-central1-docker.pkg.dev/proyecto1-experimentos/experimentos-misw4501-g1-exp2/gusuarios:1.0
```
```bash
docker push us-central1-docker.pkg.dev/proyecto1-experimentos/experimentos-misw4501-g1-exp2/gentrenamientos:1.0
```
```bash
docker push us-central1-docker.pkg.dev/proyecto1-experimentos/experimentos-misw4501-g1-exp2/gplannutricional:1.0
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

| Usuarios |  Ramp-up | Tiempo de la prueba (minutos) |
|----------|------------|------------|
| 50 |  1 | 2 |

| Servicios |No. de instancias|
|----------|------------|
| Microservicio de Gestor de Entrenamientos |  Minimas 1, Maxima 1 |
| Microservicio de Gestor de Plan Nutricional |  Minimas 1, Maxima 1 |
| Microservicio de Gestor de Usuarios| Minimas 1, Maxima 1 |

#### Evidencias:

##### Estadistica Resultados JMeter

![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/110913673/98429584-d65f-4645-9d35-67cc4f909e7f)

![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/110913673/d0bfe445-f1b1-40cd-bf23-d4eba7a31395)

##### Estadisticas GCP

![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/110913673/61174f0a-9e71-46e5-a8e4-c1d43bf07fc3)

***
#### Caso 2:

| Usuarios |  Ramp-up (Segundos) |
|----------|------------|
| 1000 |  5 |

| Servicios |No. de instancias|
|----------|------------|
| Microservicio de Gestor de Entrenamientos |  6 |
| Microservicio de Gestor de Plan Nutricional|  6 |
| Microservicio de Gestor de Usuarios| 12 |

#### Asignacion de recursos a los pods:

![asignacion recursos](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/111403006/a75c87a0-04b9-4a4f-a804-cf1dc631a249)

#### Evidencias:

##### Estadistica Resultados JMeter
![summary report](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/111403006/f5b1c277-344d-4da7-b005-a41ddc2f4d05)

![results](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/111403006/37487526-80cf-4097-9962-677650bbb941)

![graph](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/111403006/3c3775e8-b248-4193-86dd-d3588aa963ad)

##### Estadisticas GCP

***

### Resultados Obtenidos:

#### Video de la Ejecucion del Experimento:
> Se mostrara en el video de la Semana 7
