# Diseño y funcionalidades herramienta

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

## Diseño:

A continuación se muestra una imagen que resume el ciclo planteada hasta ahora de pruebas y la propuesta de automatización de las mismas.

![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/FlujoDePruebas.png?raw=true)

1. Partiendo de que el **usuario ingresa al portal web** definido, este contará con la opción de digitar la URL de la aplicación Web corriendo o del Repositorio de la aplicación Móvil a probar, adicional carga los set de pruebas y define una matriz de pruebas, teniendo en cuenta caracteristicas de dispositivos, navegadores y versiones.
1. Una vez se lanza el proceso de ejecución de pruebas, la **herramienta de pruebas inicia a trabajar** y determinara los tipos de pruebas a realizar y herramientas externas a emplear.
1. Dado el caso de los tipos de pruebas se **levantan contenedores con especificaciones** pre establecidas en el servidor para llevar a cabo las pruebas.
1. Una vez se haya terminado la ejecución de las pruebas se **genera un reporte con el resultado de las pruebas**, haciendo uso de una herramienta externa (en la imagen se mencionan varias, pero aún se esta validando su elección).

### Consideraciones técnicas:

Por el momento se considera el uso de las siguientes herramientas Open-Source a usar en el desarrollo de la herramienta de automatización de pruebas propuesta (aún se están validando con el equipo).

| Herramienta | Descripción | Repositorio |
| ----- | ----- | ----- |
| Cypress | Herramienta para pruebas E2E para aplicaciones web | https://github.com/cypress-io/cypress |
| Cypress Docker Images | Imagenes Docker con dependencias y navegadores | https://github.com/cypress-io/cypress-docker-images |
| Detox _**(En análisis)**_ | Pruebas de caja gris E2E y Framework de automatización para aplicaciones móviles | https://github.com/wix/detox |
| Docker Detox _**(En análisis)**_ | Imagenes Docker para correr conjunto de pruebas Detox | https://github.com/MetaGenScope/docker-detox |
| Mochawesome _**(En análisis)**_ | Herramienta para la generación de reportes de frameworks de pruebas Javascript  | https://adamgruber.github.io/mochawesome/ |


