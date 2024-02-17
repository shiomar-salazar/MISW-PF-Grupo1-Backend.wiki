# Vista Funcional

### Modelo

![Diagrama Funcional_C C drawio](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/111403006/279d60f3-848f-4c5a-bd50-de1936938546)


### Tácticas Utilizadas
* **Alta cohesion (patron GRASP):** Se busca que las operaciones que provee un objeto esten altamente relacionadas entre si. Se favorece la facilidad de mantenimiento del software, su reutilizacion y el bajo acoplamiento. Cada componente tiene una responsabilidad clara, de forma que no depende de otros componentes, aunque envia y recibe mensajes (i.e gestor Eventos, gestor PlanNutricional, gestor PlanEntrenamiento), la  logica de negocio es claramente disyunta entre ellos.

* **Bajo acoplamiento (patron GRASP):** Se busca minimizar la dependencia entre objetos para facilitar el mantenimiento, reuso y eficiencia de los objetos. Por ejemplo los componentes gestor CuentaUsuario, gestor Eventos, gestor PlanNutricional y gestor PlanEntrenamiento se comunican por mensajes, lo que los hace bajamente acoplados y mas facil de reemplazar y modificar sin afectar a otros componentes.

## Razonamiento sobre Principales decisiones de Diseño

| Decision de Diseño | Razonamiento |
|--------------------|--------------|
|  |  |