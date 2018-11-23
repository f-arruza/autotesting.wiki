# Versión 5.0 (Final)
### La arquitectura 5 ámbitos (Entorno / Herramienta) que incluye 30 componentes.

| Ámbito | Vista de Despliegue |
| ---- | ---- |
| Herramienta DE Configuración de Entornos de Pruebas. **(5 componentes)** | ![](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/DespliegueTestingTool.png?raw=true) |
| Entorno de Pruebas sobre Aplicaciones Web. **(15 componentes)** | ![](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/containers_5.0.png?raw=true) |
| Entorno de Pruebas sobre Aplicaciones Móviles. **(3 componente)** | ![](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/Diagrama_Despliegue_Test_Movil.png?raw=true) |
| Herramientas Complementarias. **(3 componentes)** | ![](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/DespliegueTools_Movil_v3.png?raw=true) |
| Herramienta de Monitoreo de Contenedores. **(4 componentes)** | ![](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/monitoring.png?raw=true) |

## Herramienta de Configuración de Entornos de Pruebas
1. **Nginx**: servidor Web que actua como proxy reverso de peticiones hacia la aplicación Web/API y balanceador de carga en caso de que se requiera colocar más de una instancia de la aplicación Web/API.

2. **Django**: aplicación Web/API responsable de soportar las tareas de configuración de proyectos de pruebas y todo lo que esto conlleva. Expone cada funcionalidades a través de un API Rest habilitando la capacidad de inter-operar con software de terceros.

3. **PostgreSQL**: manejador de base de datos relacionales. Responsable del almacenamiento de las configuraciones realizadas, **no incluye los resultados de la ejecución de las pruebas**.

4. **Celery**: administrador de tarea asincrónicas y programadas. Responsable de lanzar tareas como: aprovisionamiento de ambiente de pruebas y ejecución de pruebas.

5. **Redis**: broker de mensajes, responsable de soportar la ejecución de tareas asincrónicas.

## Entorno de Pruebas para Aplicaciones Web
1. **Cypress:** herramienta para la realización de E2E Testing sobre aplicaciones Web. Incluye los navegadores: electron y Google Chrome.

2. **WebdriveoIO:** herramienta para la realización de E2E Testing sobre aplicaciones Web.

3. **Selenium Grid Hub:** herramienta que permite armar una red y ejecutar pruebas automatizadas en diferentes navegadores en paralelo.

4. **Google Chrome:** navegador web.

5. **Mozilla Firefox:** navegador web.

6. **Gremlins.JS + WebdriveoIO:** herramienta para la realización de Random Testing sobre aplicaciones Web.

7. **Cucumber + WebdriveoIO:** herramienta para la realización de Behavior-Driven Testing sobre aplicaciones Web.

8. **Mochawesome - ReportBuilder:** herramienta para la recolección de las evidencias de las pruebas ejecutadas y generación de reporte de resultados.

9. **Webserver - Nginx:** servicio que permite la consulta Web de los reportes de los resultados de las pruebas generados por Mochawesome (ReportBuilder).

10. **faker.js:** API de fácil integración que trabaja en modo desconectado y permite la generación de datos aleatorios pero realistas que son utilizados como entrada en la ejecución de los escenarios de pruebas.

11. **Resemble.js:** herramienta para la realización de Visual Regression Testing.

12. **Stryker for Angular:** herramienta para realizar Mutation Testing a través de modificaciones que generan el código fuente de aplicaciones Web implementadas con Angular, que se espera que sean controladas durante la ejecución de pruebas unitarias.

13. **Preprocesador de Set de Pruebas BDT con generación de datos**: componente de software que permite generar una versión modificada de archivos .features (BDT con Cucumber) a partir de archivos del mismo tipo pero etiquetados. Las etiquetas son remplazadas por información producida de automáticamente por el generador FakerJS.

14. **Aplicación Web para VRT**: aplicación que toma Screenshots tomados en dos momentos los compara utilizando Resemble.JS y muestra los resultados.

15. **Aplicación Web para la construcción de Informe de Resultados:** aplicación que toma todas las evidencias generadas durante la ejecución de pruebas automatizadas y construye un informe Web de resultados.

## Entorno de Pruebas para Aplicaciones Móviles
1. **Calabash:** herramienta para realizar **Behavior Driven Testing (BDT)** sobre aplicaciones Móviles implementadas con Android.

2. **Appium:** framework de automatización de prueba de código abierto para uso con aplicaciones web nativas, híbridas y móviles. Controla las aplicaciones de iOS, Android y Windows mediante el protocolo WebDriver.

3. **Emulador Android:** entorno virtual de un dispositivo móvil **determinado** con sistema operativo Android instalado.

## Herramientas Complementarias
1. **MDroid+:** herramienta para realizar Mutation Testing a través de modificaciones que generan el código fuente de aplicaciones Móviles implementadas con Android, que se espera que sean controladas durante la ejecución de pruebas unitarias.

2. **Gradle + SDK 26 (Android 8.0):** herramienta que recibe el código fuente de una aplicación implementada con Android, lo compila y genera el instalador APK.

3. **Batch:** permite la ejecución integradas de TRES (3) herramientas permitiendo realizar un flujo de trabajo que inicia con la generación de **Mutantes** de aplicaciones móviles implementadas con Android utilizando **MDroid+**, continúa con la generación del APK (compilado) de cada uno de los códigos de los mutantes utilizando la herramienta **Android-Builder** y finaliza con el firmado de cada APK y la ejecución de pruebas de tipo BDT utilizando **Android-Calabash**.

## Herramienta de Monitoreo de Contenedores
1. **Prometheus:** herramienta que garantiza la consolidación y almacenamiento de métricas de estado de recursos hardware y software. Expone la información a través de un API REST.

2. **AlertManager:** herramienta que permite el envío de notificaciones generadas producto del cumplimiento de reglas definidas sobre métricas de estado de recursos hardware y software. Permite envío multi-canal: email, slack, SMS, mensajes push, etc.

3. **cAdvisor:** herramienta que permite obtener variables de estado de contenedores Docker.

4. **Grafana:** herramienta para la visualización en tiempo real de métricas de estado de recursos hardware y software. Permite la construcción de Dashboard para el monitoreo de métricas.

## Herramienta para la consolidación de reportes

Herramienta generada con el fin de consolidar los reportes e imágenes generados en el proceso de pruebas realizado. La herramienta consume un servicio rest generado con toda la configuración de las pruebas, aplicaciones, tipos de pruebas, reportes, tal como se evidencia a continuación:

![](https://github.com/f-arruza/autotesting/blob/master/images/reports-webapp/1.reports-webapp.png?raw=true)

![](https://github.com/f-arruza/autotesting/blob/master/images/reports-webapp/2.reports-webapp.png?raw=true)

