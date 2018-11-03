# Versión 4.3 (Sprint.Iteración)

Cabe mencionar que para esta iteración se sigue conservando la definición de arquitectura propuesta anteriormente, y es especificada en los siguientes links:

[Arquitectura herramienta v1.1](Arquitectura-AutoTesting)

[Arquitectura herramienta v1.2](Arquitectura-herramienta-v1.2)

[Arquitectura herramienta v1.3](Arquitectura-herramienta-v1.3)

[Arquitectura herramienta v2.1](Arquitectura-herramienta-v2.1)

[Arquitectura herramienta v2.2](Arquitectura-herramienta-v2.2)

[Arquitectura herramienta v2.3](Arquitectura-herramienta-v2.3)

[Arquitectura herramienta v3.1](Arquitectura-herramienta-v3.1)

[Arquitectura herramienta v3.2](Arquitectura-herramienta-v3.2)

[Arquitectura herramienta v3.3](Arquitectura-herramienta-v3.3)

[Arquitectura herramienta v4.2](Arquitectura-herramienta-v4.2)

## Nuevos aportes
Se trabajó en la definición de nuevos contenedores Docker de herramientas que forman parte de la arquitectura de la solución:
* **Preprocesador de Set de Pruebas BDT con generación de datos**: componente de software que permite generar una versión modificada de archivos .features (BDT con Cucumber) a partir de archivos del mismo tipo pero etiquetados. Las etiquetas son remplazadas por información producida de automáticamente por el generador FakerJS.
* **Generador de Screenshots en BDT con Cucumber**: script implementado en NODE que al finalizar cada paso (step) del set de prueba toma un screenshot. Se reimplementa el método **afterStep(stepResult)**.
* **Aplicación Web para VRT**: aplicación que toma Screenshots tomados en dos momentos los compara utilizando Resemble.JS y muestra los resultados.

### Pre procesador Features Cucumber + Faker.js

![](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/Cucumber+Faker.js%20.png?raw=true)