# Headless testing

En la iteración anterior, se tomo la decisión de trabajar con la herramienta Cypress para la realización de las pruebas End to End sobre la aplicación web seleccionada (`LimeSurvey`). A continuación se evidencian los resultados de ejecutarlas de manera Headless:

## Screenshots:

En la siguiente URL se pueden evidencias los screenshots de las pruebas realizadas en modo normal y headless de la aplicación bajo pruebas LimeSurvey con Cypress.

Estan separados por directorios según el set de pruebas para el modo normal y otro que implemente Headless:

Adicionalmente, se evidencia el consumo de memoria, los tiempos de respuesta, y otra información.

https://github.com/f-arruza/autotesting/tree/master/images/limesurvey/Headless-limesurvey

## Video auto generado por Cypress

https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/Headless-limesurvey/limesurvey.js.mp4

## Análisis resultados

Aplicación bajo pruebas: **LimeSurvey**
Herramienta de pruebas End2End: **Cypress**

| # Test | End2End | End2End con Headless |
| ----- | ----- | ----- | 
| 1 | 98.81 seg [Ver](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/Headless-limesurvey/Normal/Test1-Result.PNG?raw=true) | 70.8 seg [Ver](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/Headless-limesurvey/Headless-screenshots/Test1-Headless-Result.PNG?raw=true)| 
| 2 | 88.24 seg [Ver](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/Headless-limesurvey/Normal/Test2-Result.PNG?raw=true) | 69.6 seg [Ver](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/Headless-limesurvey/Headless-screenshots/Test2-Headless-Result.PNG?raw=true)|
| 3 | 87.36 seg [Ver](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/Headless-limesurvey/Normal/Test3-Result.PNG?raw=true) | 69 seg [Ver](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/Headless-limesurvey/Headless-screenshots/Test3-Headless-Result.PNG?raw=true)|
| 4 | 87.81 seg [Ver](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/Headless-limesurvey/Normal/Test4-Result.PNG?raw=true) | 72 seg [Ver](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/Headless-limesurvey/Headless-screenshots/Test4-Headless-Result.PNG?raw=true)|
| 5 | 88.51 seg [Ver](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/Headless-limesurvey/Normal/Test5-Result.PNG?raw=true)| 69 seg [Ver](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/Headless-limesurvey/Headless-screenshots/Test5-Headless-Result.PNG?raw=true)|

## Tabulación datos

https://docs.google.com/spreadsheets/d/1vUisMuMZYNESkVeBvBvamf3257Jg14YdFgYixhy5CVk/edit?usp=sharing

## Gráfica End2End sin y con Headless

A continuación se muestra la gráfica generada con los resultados de las pruebas realizadas al ejecutar Cypress en modo normal y activando Headless. En la cual se evidencia que para la mayoría de las pruebas en el segundo caso, es decir a modo Headless se reduce el tiempo de ejecución de las pruebas.

![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/Headless-limesurvey/GraficaHeadless-LimeSurvey.png?raw=true)

## Beneficios y Limitaciones

### Beneficios:

- La automatización de pruebas en modo cloud, y motores de integración continua que corren sin interfaz gráfica.
- Reduce el consumo de recursos - evitando invocar componentes gráficos

### Limitaciones:

- En pruebas de desempeño los resultados pueden ser diferentes a los de un entorno real.


