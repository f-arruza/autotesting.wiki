# Versión 3.1 (Sprint.Iteración)

Cabe mencionar que para esta iteración se sigue conservando la definición de arquitectura propuesta anteriormente, y es especificada en los siguientes links:

[Arquitectura herramienta v1.1](Arquitectura-AutoTesting)

[Arquitectura herramienta v1.2](Arquitectura-herramienta-v1.2)

[Arquitectura herramienta v1.3](Arquitectura-herramienta-v1.3)

[Arquitectura herramienta v2.1](Arquitectura-herramienta-v2.1)

[Arquitectura herramienta v2.2](Arquitectura-herramienta-v2.2)

[Arquitectura herramienta v2.3](Arquitectura-herramienta-v2.3)

## Nuevos aportes
Se trabajó en la definición de nuevos contenedores Docker de herramientas que forman parte de la arquitectura de la solución:
* Servicio Web para la consulta en reportes de resultados en línea (Nginx).
* Herramienta para la generación de datos de entrada en la ejecución de los escenarios de prueba.
* Herramienta para el monitoreo de recursos de los contenedores (Grafana).

A continuación, la vista despliegue de herramientas de pruebas para Aplicaciones Web:

![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/containers_3.1.png?raw=true)

**Webserver - Nginx:** servicio que permite la consulta Web de los reportes de los resultados de las pruebas generados por Mochawesome (ReportBuilder).

**Mockaroo:** servicio externo que permite la generación de datos aleatorios pero realistas que serán utilizados en como entrada en la ejecución de los escenarios de pruebas. Los datos son solicitados al API REST en tiempo de ejecución.

Vista de reporte publicado por **Nginx**:

![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/consulta_web_reporte.png?raw=true)