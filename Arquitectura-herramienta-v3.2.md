# Versión 3.2 (Sprint.Iteración)

Cabe mencionar que para esta iteración se sigue conservando la definición de arquitectura propuesta anteriormente, y es especificada en los siguientes links:

[Arquitectura herramienta v1.1](Arquitectura-AutoTesting)

[Arquitectura herramienta v1.2](Arquitectura-herramienta-v1.2)

[Arquitectura herramienta v1.3](Arquitectura-herramienta-v1.3)

[Arquitectura herramienta v2.1](Arquitectura-herramienta-v2.1)

[Arquitectura herramienta v2.2](Arquitectura-herramienta-v2.2)

[Arquitectura herramienta v2.3](Arquitectura-herramienta-v2.3)

[Arquitectura herramienta v3.1](Arquitectura-herramienta-v3.1)

## Nuevos aportes
Se trabajó en la definición de nuevos contenedores Docker de herramientas que forman parte de la arquitectura de la solución:
* Herramienta para el monitoreo de recursos de los contenedores (Grafana).
* Se reemplazó la herramienta de generación de datos por **FakerJS**, por ser una librería de fácil integración, trabaja en modo desconectado, ofrece un alcance similar a Mockaroo, elimina la dependencia con un servicio externo y la latencia que implica su consumo.
* Herramienta para la realización de Visual Regression Testing, **Resemble.js**.

A continuación, la vista despliegue de herramientas de pruebas para Aplicaciones Web:

![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/containers_3.2.png?raw=true)

**Resemble.js:** herramienta para realizar **Visual Regression Testing** a través del análisis de características de las imágenes (screenshot) como: nivel de colores (RGB), alpha, blanco, negro y brillo. Con esta información El se determina el porcentaje (%) de similitud entre imágenes en cuanto al contenido y tamaño.

**FakerJS:** librería que permite la generación de datos aleatorios pero realistas que serán utilizados en como entrada en la ejecución de los escenarios de pruebas.

Vista de herramienta para el monitoreo de recursos **Grafana**, tomada de la [página](https://stackoverflow.com/questions/43999394/prometheus-how-to-monitor-other-docker-containers):

![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/monitoring.png?raw=true)

**Componentes:**

**Prometheus:** herramienta que garantiza la consolidación y almacenamiento de métricas de estado de recursos hardware y software. Expone la información a través de un API REST.

**AlertManager**: herramienta que permite el envío de notificaciones generadas producto del cumplimiento de reglas definidas sobre métricas de estado de recursos hardware y software. Permite envío multi-canal: email, slack, SMS, mensajes push, etc.

**cAdvisor**: herramienta que permite obtener variables de estado de contenedores Docker.

**Grafana**: herramienta para la visualización en tiempo real de métricas de estado de recursos hardware y software. Permite la construcción de Dashboard para el monitoreo de métricas.

**Dashboard construido sobre Grafana:**

![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/dashboard_grafana.png?raw=true)