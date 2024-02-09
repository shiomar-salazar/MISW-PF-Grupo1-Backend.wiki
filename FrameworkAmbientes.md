# Frameworks y Ambientes

### Framework para pruebas

### Framework para el componente web, alineado con test e internacionalización

### Framework para el componente móvil, alineado con test e internacionalización

Para el proyecto final se realizara la paltaforma Movil como una aplicacion Nativa en Android escrita en `Kotlin`, esto nos permitira hacer mejor uso de los perifericos del dispositivo, asi como aplicar de mejor manera los conocimientos de las materias anteriormente cursadas.

<img src="https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/111320185/32cf2f4a-e1da-4fcd-9c36-8f2b5dba95ca" alt="Kotlin"  width="250"/>

Si bien no es un framework como tal haremos uso de los paquetes de `AndroidJetPack` y `AndroidX`, las cuales son librerias que nos ayudaran a construir las aplicaciones un poco mas rapida, siguiente los estandares que se utilizan en el mercado.

Tambein aunque no es un Framworks, estaremos utilizando `Android Material Design`, que corresponde a la guia de sieño visual y componentes graficos oficial de Android.

Para el Framework de Pruebas, estaremos haciendo uso de `Android Espresso`, el cual nos permire hacer peubas E2E y pruebas Unitarias ya que esta basado en el Framework de Automatizacion de Pruebas `JUnit` con el cual podres hacer tanto pruebas unitarias de las componentes movil, como pruebas de Navegacion

<img src="https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/111320185/0a5ab4a2-48c2-4405-9564-d125aa0ecdfb" alt="Espresso"  width="250"/>

Para las pruebas de internacionalizacion se utilizara el Software `ITDroid`, que es un software para decteccion de errores de internacionalizacion (i18n).

Por ultimo utilizaremos `Firebase Test Lab`, el cual nos permitira realizar algunas pruebas de reconocimiento, la cual nos permitira tener un benchmark del progreso de la aplicacion en temas como:
- Analisis de Accesibilidad
- Rendimiento
- Grafica de Rastreo
- Estadistica en general

### Ambiente cloud para backend, herramientas para test
El backend del proyecto se desarrollará en Google Cloud Platform que ofrece un conjunto de servicios modulares en la nube tales como computo, almacenamiento de datos, análisis de datos, aprendizaje automático, entre otros, junto con un conjunto de herramientas de gestión.
![GCP](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/111403006/886894dd-9767-4130-8b8f-2df6ad578c27)

Los principales servicios que se van a utilizar para el desarrollo del backend son los siguientes:

- **Computo:**
1. Compute Engine: Infraestructura como servicio para ejecutar máquinas virtuales Microsoft Windows y Linux.
1. Google Kubernetes Engine: entorno administrado para implementar aplicaciones con contenedores.
1. Cloud Run: plataforma de procesamiento administrada que permite ejecutar contenedores.
1. Cloud Functions: permite ejecutar código en respuesta a eventos sin tener que aprovisionar o administrar servidores.
- **Redes:**
1. VPC: nube privada virtual para gestionar la red de recursos de la nube definida por software.
1. Cloud Load Balancing: servicio gestionado y definido por software para equilibrar la carga del tráfico.
- **Almacenamiento y bases de datos:**
1. Cloud SQL: Servicio de base de datos relacional totalmente gestionado.
- **Analítica:**
1. Pub/Sub: servicio de mensajería asíncrono y escalable que desacopla los servicios que producen mensajes de los servicios que los procesan.
- **CI/CD:**
1. Cloud Source:  control de versiones Git para respaldar el desarrollo colaborativo de cualquier aplicación o servicio.
1. Cloud Build: plataforma de integración, entrega e implementación continua totalmente administrada que permite ejecutar compilaciones automatizadas rápidas, consistentes y confiables.
1. Cloud Deploy: Servicio gestionado que automatiza la entrega de aplicaciones a una serie de entornos de destino en una secuencia de promoción definida.
1. Container Registry: repositorio (o colección de repositorios) que se utiliza para almacenar y acceder a imágenes de contenedores.