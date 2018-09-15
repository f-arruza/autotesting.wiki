# Versión 2.2 (Sprint.Iteración)

Cabe mencionar que para esta iteración se sigue conservando la definición de arquitectura propuesta anteriormente, y es especificada en los siguientes links:

[Arquitectura herramienta v1.1](Arquitectura-AutoTesting)

[Arquitectura herramienta v1.2](Arquitectura-herramienta-v1.2)

[Arquitectura herramienta v1.3](Arquitectura-herramienta-v1.3)

[Arquitectura herramienta v2.1](Arquitectura-herramienta-v2.1)

## Nuevos aportes
En esta iteración se ajustó el modelo de datos (entidades y atributos) para que contemplara todos parámetros de configuración necesarios para generar de manera automática los siguientes artefactos:
* Descriptor de despliegue de contenedores "docker-compose.yml".
* Comprimido con la estructura de directorios que contienen los **TestCases** a ejecutar y los directorios donde se colocarán las evidencias de las pruebas ejecutadas.
* Script de auto-aprovisionamiento para entorno LINUX "deployment.sh".

Adicional a esto se trabajó en la definición de nuevos contenedores Docker de herramientas que forman parte de la arquitectura de la solución:
* Herramienta para la recolección de las evidencias de las pruebas ejecutadas y generación de reporte de resultados.
* Emulador Android.

A continuación, la vista del modelo de datos v2.
![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/ModeloDatos_v2.png)

En color azul se señalan las nuevas entidades incluidas en el modelo:
* **Release**: que garantiza el registro de varias versiones del paquete (comprimido) que incluye los **TestCases** a ejecutar y los directorios donde se colocarán las evidencias de las pruebas ejecutadas. Estos paquetes corresponde a un **TestPlan** específico y deben estar versionados utilizan fecha/hora.
* **Deployment**: configuración del nodo donde se realizará el aprovisionamiento del entorno de pruebas y la ejecución de las mismas.


# Herramienta para la generación de Reportes
![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/AutoTesting%20-%20Report%20generation%20tool.png?raw=true) 

# Contenedor Emulador Android
![](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/ContainerAndroidEmulator.png)

Se agrega el contenedor para la emulación de aplicaciones en Android, se están ejecutando pruebas y comprobando si es posible la emulación en IOS