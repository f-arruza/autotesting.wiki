# Versión 2.3 (Sprint.Iteración)

Cabe mencionar que para esta iteración se sigue conservando la definición de arquitectura propuesta anteriormente, y es especificada en los siguientes links:

[Arquitectura herramienta v1.1](Arquitectura-AutoTesting)

[Arquitectura herramienta v1.2](Arquitectura-herramienta-v1.2)

[Arquitectura herramienta v1.3](Arquitectura-herramienta-v1.3)

[Arquitectura herramienta v2.1](Arquitectura-herramienta-v2.1)

[Arquitectura herramienta v2.2](Arquitectura-herramienta-v2.2)

## Nuevos aportes
Se trabajó en la definición de nuevos contenedores Docker de herramientas que forman parte de la arquitectura de la solución:
* Herramienta para la realización de Random Testing sobre aplicaciones Web, Gremlins.JS + WebdriveoIO.
* Herramienta para la realización de Behavior-Driven Testing sobre aplicaciones Web, Cucumber + WebdriveoIO.
* Herramienta para la realización de Random Testing sobre aplicaciones Móviles, Appium.

A continuación, la vista despliegue de herramientas de pruebas para Aplicaciones Web
![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/containers_2.3.png)

Se trabajó en la configuración en contenedores Docker que permitan contar con Emuladores Android con varias versiones del Sistema Operativo y Dispositivos:
* Android 5.1.1 para Nexus 5.
* Android 7.1.1 para Samsung Galaxy S6.
* Android 8.1 para Samsung Galaxy S6.

Esta emulación se logro únicamente en un equipo con Linux - Ubuntu instalado físicamente ya que no fue posible las emulaciones con linux virtualizado en otros sistemas operativos. El esfuerzo radicó en la implementación de emuladores **Android** en los dispositivos mencionados anteriormente haciendo uso de contenedores docker.  

* **Instalación de APK en emulador Android**

![](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/Proceso%20de%20instalaci%C3%B3n.png)
![](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/APK%20instalada.png)

* **Prueba Random Testing en Emulador**

[Video Prueba Random Testing en Emulador Android](https://drive.google.com/file/d/1xv659oerhLDQwdnb8p0QljA6q_zZjCeS/view)

Despliegue herramientas de pruebas para aplicaciones moviles:
![](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/Diagrama_Despliegue_Test_Movil.png)