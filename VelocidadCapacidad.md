# Calculos de Capacidad y Velocidad del Equipo

### Tabla de Clasificacion

Para poder estimar las historias de usuarios de la mejor manera se utilizara esta matriz para poder categorizar las actividades

| **Puntos de Historia** | **Esfuerzo** | **Tiempo** | **Complejidad** | **Riesgo** |
|--------------------|----------|--------|-------------|--------|
| 1 | Minimo  | menos de dos horas |Baja | Ninguno |
| 2 | Poco   | entre 2 y 5 horas | Baja | Bajo |
| 3 | Medio  | entre 5 y 8 horas | Media | Bajo |
| 5 | Avanzado | entre 8 y 10 horas | Media | Medio |
| 8 | Avanzado  | entre 10 y 12 horas | Media | Medio |
| 13 | Maximo | mas de 12 horas | Alta | Alto |

### Historia de Usuario Base.

Para el ejercicio de calculo de Velocidad se realizo con la [HU-M-01](HU-M-01).

HU-M-01 fue seleccionada de 3 puntos que equivalen a 8 horas de trabajo aproximadamente.

## Calculo de Velocidad Semanal
| Numero de Horas por Semana | Numero de Desarrolladores |
|----------------------------|---------------------------|
| horas * eficiencia = horas reales de trabajo | Todos los miembros del equipo |
| = 10 * 85% = 8.5 | 4 |

**Actividades Transfersales**
- Scrum Semanal = 1 horas
- Refinamiento de Siguiente Sprint = 1 hora

Total de Horas efectivas por semana = Total de horas efectivas de la semana * Numero de desarrolladores - Horas de actividades transversales

``Total de Horas efectivas por semana = (8.5 * 4) - 2 = 32``

Velocidad Semanal = Total de Horas efectivas por semana / (Horas de la HU Base / Puntos de la HU Base)

``Velocidad Semanal = 32 / ( 8 / 3 ) = 12``

### Aproximacion de Puntos de Historia por Sprint de Desarrollo

``El total de Puntos de Historia para el proyecto son 84 puntos`` repatidos de la siguiente forma:

| Sprint | Semanas | Puntos de HU a realizar |
|--------|---------|-------------------------|
| 1 | 2 | 24 |
| 2 | 2 | 24 |
| 3 | 3 | 36 |

## Capacidad del Proyecto Final

| Codigo      | Nombre de HU | Puntos Asignados |
|-------------|--------------|------------------|
| [HU-M-01](HU-M-01) | Inicio de Sesion Movil              | 3 |
| [HU-M-02](HU-M-02) | Crear Plan de Entrenamiento Movil   | 3 |
| [HU-M-03](HU-M-03) | Homepage (Calendario) Movil         | 3 |
| [HU-M-04](HU-M-04) | Registro de Sesion Deportiva Movil  | 3 |
| [HU-M-05](HU-M-05) | Agendar Servicio Movil              | 3 |
| [HU-M-06](HU-M-06) | Alerta Accidente Movil              | 5 |
| [HU-M-07](HU-M-07) | Resultados de Entrenamiento Movil   | 3 |
| [HU-M-08](HU-M-08) | Listado de Sugerencias Movil        | 2 |
| [HU-M-09](HU-M-09) | Crear Plan de Alimentacion Movil    | 3 |
| [HU-W-01](HU-W-01) | Inicio de Sesion Web                | 3 |
| [HU-W-02](HU-W-02) | Registro de Usuario Web             | 3 |
| [HU-W-03](HU-W-03) | Registro de Servicio Web            | 3 |
| [HU-W-04](HU-W-04) | Crear Plan de Entrenamiento Web     | 3 |
| [HU-W-05](HU-W-05) | Homepage (Calendario) Web           | 3 |
| [HU-W-06](HU-W-06) | Agendar Servicio Web                | 3 |
| [HU-W-07](HU-W-07) | Alerta Accidente Web                | 3 |
| [HU-W-08](HU-W-08) | Resultados de Entrenamiento Web     | 3 |
| [HU-W-09](HU-W-09) | Listado de Sugerencias Web          | 2 |
| [HU-W-10](HU-W-10) | Crear Plan de Alimentacion Web      | 3 |
| [HU-B-01](HU-B-01) | Inicio de Sesion Backend            | 2 |
| [HU-B-02](HU-B-02) | Registro de Usuario Backend         | 2 |
| [HU-B-03](HU-B-03) | Registro de Servicio Backend        | 2 |
| [HU-B-04](HU-B-04) | Crear Plan de Entrenamiento Backend | 2 |
| [HU-B-05](HU-B-05) | Registro de Sesion Deportiva Backend| 2 |
| [HU-B-06](HU-B-06) | Agendar Servicio Backend            | 2 |
| [HU-B-07](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/wiki/HU%E2%80%90B%E2%80%9007) | Alerta Accidente Backend            | 3 |
| [HU-B-08](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/wiki/HU%E2%80%90B%E2%80%9008) | Resultados de Entrenamiento Backend | 2 |
| [HU-B-09](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/wiki/HU%E2%80%90B%E2%80%9009) | Listado de Sugerencias Backend      | 2 |
| [HU-B-10](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/wiki/HU%E2%80%90B%E2%80%9010) | Crear Plan de Alimentacion Backend  | 2 |
| [HU-D-01](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/wiki/HU%E2%80%90D%E2%80%9001) | Pipeline de CI/CD Movil             | 5 |
| [HU-D-02](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/wiki/HU%E2%80%90D%E2%80%9002) | Pipeline de CI/CD Web               | 5 |
| | **Total** | **88** |