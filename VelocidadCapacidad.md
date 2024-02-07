# Calculos de Capacidad y Velocidad del Equipo

### Tabla de Clasificacion

Para poder estimar las historias de usuarios de la mejor manera se utilizara esta matriz para poder categorizar las actividades

| **Puntos de Historia** | **Esfuerzo** | **Tiempo** | **Complejidad** | **Riesgo** |
|--------------------|----------|--------|-------------|--------|
| 1 | Minimo  | menos de dos horas |Baja | Ninguno |
| 2 | Poco   | entre 2 y 4 horas | Baja | Bajo |
| 3 | Medio  | entre 4 y 6 horas | Media | Bajo |
| 5 | Avanzado | entre 6 y 8 horas | Media | Medio |
| 8 | Avanzado  | entre 8 y 10 horas | Media | Medio |
| 13 | Maximo | mas de 10 horas | Alta | Alto |

### Historia de Usuario Base.

Para el ejercicio de calculo de Velocidad se realizo con la [HU-M-01](HU-M-01).

HU-M-01 fue seleccionada de 5 puntos que equivalen a 13 horas de trabajo aproximadamente.

#### Calculo de Velocidad Semanal
| Numero de Horas por Semana | Numero de Desarrolladores |
|----------------------------|---------------------------|
| horas * eficiencia = horas reales de trabajo | Todos los miembros del equipo |
| = 10 * 80% = 8 | 4 |

**Actividades Transfersales**
- Scrum Semanal = 1 horas
- Refinamiento de Siguiente Sprint = 1 hora

Total de Horas efectivas por semana = Total de horas efectivas de la semana * Numero de desarrolladores - Horas de actividades transversales

``Total de Horas efectivas por semana = (8 * 4) - 2 = 30``

Velocidad Semanal = Total de Horas efectivas por semana / Horas de la HU Base / Puntos de la HU Base

``Velocidad Semanal = 30 / ( 13 / 5 ) = 13``

### Aproximacion de Puntos de Historia por Sprint de Desarrollo

``El total de Puntos de Historia para el proyecto son 91 puntos`` repatidos de la siguiente forma:

#### Sprint 1
- Duracion: 2 Semanas
- Puntos de Historia a Realizar: 26

#### Sprint 2
- Duracion: 2 Semanas
- Puntos de Historia a Realizar: 26

#### Sprint 3
- Duracion: 3 Semanas
- Puntos de Historia a Realizar: 39

### Capacidad del Proyecto Final

| Codigo      | Nombre de Hu | Puntos Asignados |
|-------------|--------------|------------------|
| [HU-M-01]() | Inicio de Sesion Movil | 3 |
| [HU-W-01]() | Inicio de Sesion Web| 3 |
| [HU-B-01]() | Inicio de Sesion Backend | 2 |
| [HU-W-02]() | Registro de Usuario Web | 3 |
| [HU-B-02]() | Registro de Usuario Backend | 2 |
| [HU-W-03]() | Registro de Servicio Web | 3 |
| [HU-B-03]() | Registro de Servicio Backend | 2 |
|  |  |  |
| [HU-D-01]() | Pipeline de CI/CD Movil | 5 |
| [HU-D-02]() | Pipeline de CI/CD Web | 5 |
| | Total |  |