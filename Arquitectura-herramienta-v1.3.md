# Versión 1.3 (Sprint.Iteración)

## Propuesta de Valor
1. Definición de Plan de Pruebas Automatizadas, incluyendo: escenarios, matriz de pruebas, tipos de pruebas y herramienta a utilizar.
2. Definición de cronograma de ejecución de pruebas.
3. Generación de descriptor (**_docker-compose_**) de despliegue del ambiente de pruebas sobre contenedores de Docker. Favoreciendo la **PORTABILIDAD**.
4. Auto-aprovisionamiento de ambiente de pruebas según cronograma de ejecución de pruebas.
5. Ejecución de pruebas.
7. Destrucción de de ambiente de pruebas.
6. Construcción de informe de resultado de la ejecución de las pruebas.

## Ideas para trabajos futuros
1. Generación de set de pruebas para varias herramientas basado en modelos.
2. Ejecución distribuida y concurrente de pruebas, ejemplo: hacer uso de infraestructura Cloud para soportar la ejecución.

A continuación se muestra el nuevo acercamiento a la arquitectura de la herramienta de pruebas a realizar, la cual se integrara con cada una de las tecnologías que se verán en el curso, para así analizar las aplicaciones ya seleccionadas.

## Modelo de Dominio
![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/ModeloDatos.png?raw=true)

## Vista de Despliegue de TestingTool
![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/DespliegueTestingTool.png?raw=true)