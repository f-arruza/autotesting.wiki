# Versión 4.2 (Sprint.Iteración)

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

## Nuevos aportes
Se trabajó en la definición de nuevos contenedores Docker de herramientas que forman parte de la arquitectura de la solución:
* Herramienta para la realización de Behavior Driven Testing (BDT) sobre aplicaciones Móviles implementadas con Android, **Calabash**.
* Herramienta para la ejecución integrada de **MDroid** (generación de mutantes) y **Android-Builder** (generación de APK).

### A continuación, la vista despliegue de herramientas de pruebas para Aplicaciones Móviles:

![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/DespliegueTools_Movil_v2.png?raw=true)

**Calabash:** herramienta para realizar **Behavior Driven Testing (BDT)** sobre aplicaciones Móviles implementadas con Android, incluye SDK de Android 26 (8.0).

**Batch:** permite la ejecución integradas de dos (2) herramientas permitiendo realizar un flujo de trabajo que inicia con la generación de **Mutantes** de aplicaciones implementadas con Android utilizando **MDroidPlus** y por el momento finaliza con la generación del APK (compilado) de cada uno de los códigos de los mutantes, esto utilizando la herramienta **Android-Builder**. El código fuente original de la aplicación móvil se debe colocar el la carpeta **/app_src**, los mutantes se generan en la carpeta **/mutators** y finalmente los archivos APK se colocan en la carpeta **/apks**.
