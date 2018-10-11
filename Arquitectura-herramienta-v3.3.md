# Versión 3.3 (Sprint.Iteración)

Cabe mencionar que para esta iteración se sigue conservando la definición de arquitectura propuesta anteriormente, y es especificada en los siguientes links:

[Arquitectura herramienta v1.1](Arquitectura-AutoTesting)

[Arquitectura herramienta v1.2](Arquitectura-herramienta-v1.2)

[Arquitectura herramienta v1.3](Arquitectura-herramienta-v1.3)

[Arquitectura herramienta v2.1](Arquitectura-herramienta-v2.1)

[Arquitectura herramienta v2.2](Arquitectura-herramienta-v2.2)

[Arquitectura herramienta v2.3](Arquitectura-herramienta-v2.3)

[Arquitectura herramienta v3.1](Arquitectura-herramienta-v3.1)

[Arquitectura herramienta v3.2](Arquitectura-herramienta-v3.2)

## Nuevos aportes
Se trabajó en la definición de nuevos contenedores Docker de herramientas que forman parte de la arquitectura de la solución:
* Herramienta para la realización de Mutation Testing sobre aplicaciones Web implementadas con Angular, **Stryker for Angular**.
* Herramienta para la realización de Mutation Testing sobre aplicaciones móviles implementadas con Android, **MDroid+**.
* Herramienta para la compilación de código Android y construcción del instalador APK, **Gradle + SDK 26 (Android 8.0)**.

### A continuación, la vista despliegue de herramientas de pruebas para Aplicaciones Web:

![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/containers_3.3_1.png?raw=true)

**Stryker for Angular:** herramienta para realizar **Mutation Testing** a través de modificaciones que generan el el código fuente de aplicaciones Web implementadas con Angular, que se espera que sean controladas durante la ejecución de pruebas unitarias. En la ejecución del contenedor se está presentando con inconveniente al definir como WORKDIR la carpeta del sandbox, ver siguiente imagen. 

![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/ejecucion_stryker.png?raw=true)

### A continuación, la vista despliegue de herramientas de pruebas para Aplicaciones Móviles:

Vista de despliegue de GRID de contenedores de emuladores presentada en [Arquitectura herramienta v2.3](Arquitectura-herramienta-v2.3):
![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/Diagrama_Despliegue_Test_Movil.png?raw=true)

#### Evidencia de ejecución del GRID de contenedores:
##### Selenium Hub
![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/grid_selenium_hub.png?raw=true)

##### Emulador Samsung S6 con Android 7.1.1
![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/grid_emulador_samsungS6.png?raw=true)

##### Emulador Nexus 5 con Android 5.1.1
![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/grid_emulador_nexus5.png?raw=true)

#### Vista de despliegue de herramientas para pruebas y complementarios propuestas en esta iteración:
![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/containers_3.3_2.png?raw=true)

**MDroid+:** herramienta para realizar **Mutation Testing** a través de modificaciones que generan el el código fuente de aplicaciones Móviles implementadas con Android, que se espera que sean controladas durante la ejecución de pruebas unitarias.

**Gradle + SDK 26 (Android 8.0):** herramienta que recibe el código fuente de una aplicación implementada con Android, lo compila y genera el instalador APK.