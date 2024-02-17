# Vista de Concurrencia

### Modelo

El modelo presentado solo representa la vista de concurrencia y los elementos necesarios para entender las tacticas y los tradeoff seleccionados para los [ASR escogidos](ASR_S4y5), los modelos mas generales se encuentran en la seccion de [Vision de Arquitectura](VisionArq)


![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/431c1815-2149-44f9-84ee-1ea301276f63)


![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/fb045a67-c440-4fde-81a5-52bdb81a40c2)


![image](https://github.com/shiomar-salazar/MISW4501-2024-Grupo1/assets/65821560/442ec334-c58a-402e-9ac4-08bab741ae85)



### Tácticas Utilizadas

* Táctica de Introducir concurrencia que permita ejecutar varios procesos en paralelo lo que permita mantener estable la plataforma ante aumento de trafico temporal.
* Táctica de Incrementar recursos  permitiedo el escalamiento horizontal para crear nuecos recursos que pueda favorecer ejecutar varios procesos en paralelo mejorando el (Desempeño).


## Razonamiento sobre Principales decisiones de Diseño

| Decision de Diseño | Razonamiento |
|--------------------|--------------|
|  |  Esta desicion de diseño favorece el manejo de procesdos de forma asincrona, donde mediante una cola  se reciba la información para poer distribuir la carcas de tiempo de un proceso sincrono.|