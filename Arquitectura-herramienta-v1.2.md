# Versión 1.2 (Sprint.Iteración)

A continuación se muestra el nuevo acercamiento a la arquitectura de la herramienta de pruebas a realizar, la cual se integrara con cada una de las tecnologías que se verán en el curso, para así analizar las aplicaciones ya seleccionadas.

![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/Arquitectura%20AutoTesting_v1.2.png?raw=true)

## Web App
Aplicación web seleccionada para realizar las pruebas, LimeSurvey. Fue desplegada en un instalación t2.micro del servicio AWS EC2.

## Movil App
Aplicaciones móviles seleccionadas para realizar las pruebas, Onni Notes y Glucosio. Aún no están desplegadas en un ambiente de pruebas.

## Testing Tool
Componente CORE de la herramienta de automatización de pruebas. Esta destinado a orquestar la ejecución de diferentes tipos de pruebas, mediante la integración de herramientas de terceros que ejecutan los diferentes tipos de pruebas en los escenarios parametrizados y toman evidencias. El proceso de orquestación se garantiza a través del componente **_TestingWorker_** que está enlazado con el servicio de mensajería (**_Queue Service_**) para atender las solicitudes de manera asincrónica.

Por el momento, solo se incluyó el componente **_E2E Testing Tool_**, para el cual tenemos como herramienta candidata **_Cypress_** y está destinado a la ejecución de _e2e testing_. Para representar las herramientas que se incluirán en el futuro para cubrir nuevos tipos de pruebas, se incluyó el componente **_XYZ Testing Tool_**.

Las evidencias de las pruebas ejecutadas serán gestionadas por el componente **_Evidence Repository_**.

## Queue Service
Servicio de mensajería responsable de la garantizar las solicitudes de ejecución de pruebas.

## Task Scheduler
Componente responsable gestionar la planificación y ejecución de pruebas. Las planificación la realiza el usuario final desde el **_Portal Web_** y al cumplir las condiciones definidas se lanzan mediante la interacción con el servicio de mensajería **_Queue Service_**. 

## Reporting Worker
Componente responsable de construir los informes con los resultados de las pruebas ejecutadas. Está enlazado con el servicio de mensajería (**_Queue Service_**) para atender las solicitudes de manera asincrónica. Los reportes de las pruebas ejecutadas serán gestionados por el componente **_Evidence Repository_**.

## Evidence Repository
Servicio responsable de gestionar la información producida: resultados de las pruebas y los informes. La información se dispone para consulta del componente **__Portal Web_**.

## Portal Web
Componente responsable de garantizar la consulta de los informes resultantes de la ejecución de las pruebas y gestionar (CRUD) las tareas programadas.

