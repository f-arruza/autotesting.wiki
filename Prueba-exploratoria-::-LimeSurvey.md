## Descripción:

LimeSurvey (anteriormente PHPSurveyor) es una aplicación open source para la aplicación de encuestas en línea, escrita en PHP y que utiliza bases de datos MySQL, PostgreSQL o MSSQL.

**A quién va dirigida:** estudiantes, profesores, investigadores, encuestadores o público en general.

* URL Repo: https://github.com/LimeSurvey/LimeSurvey
* Página oficial: https://limesurvey.org

## Diagrama de Arquitectura:

Tecnologías: PHP y MySQL.

![](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/Arq_LimeSurvey.jpg?raw=true)

## Contexto de ejecución del proceso de pruebas:

| Concepto | Valor |
| ----- | ---- |
| Presupuesto de pruebas​ | 1 tester: $ 3.000.000 - Máquinas: $ 2.000.000 |
| Tiempo disponible para pruebas​ | 12 hrs. |
| Cobertura | Funcionalidades preseleccionadas a probar |
| Funcional / No Funcional​ | Funcional |
| Contexto de uso​ | Pruebas automatizadas |

## Objetivos del proceso de pruebas:

El objetivo que se tiene es el de aplicar métodos para validar y verificar las características funcionales de la aplicación y detectar los posibles fallos existentes.

## Funcionalidades a probar:

Las siguientes funcionalidades son las contempladas a probar, debido al impacto y la importancia de estas:

1. Crear una encuesta, ver [imagen 1](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/pruebas_exploratorias/2.png?raw=true).
1. Listar encuestas.
1. Crear grupo de preguntas, ver [imagen 2](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/pruebas_exploratorias/4.png?raw=true).
1. Crear preguntas, ver [imagen 3](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/pruebas_exploratorias/5.png?raw=true).
1. Editar preguntas.
1. Previsualizar encuesta, ver [imagen 4](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/pruebas_exploratorias/3.png?raw=true).

## Tipos y niveles de pruebas a realizar, de acuerdo con los elementos anteriores descritos en la estrategia:

~~Unidad~~ | ~~Integración~~ | **Sistema** | ~~Aceptación~~

* **Manual:** En la fase exploratoria
* **Funcional:** Probando las funcionalidades seleccionados.
* **Automática:** Se ejecutarán procesos automatizados para validar las funcionalidades soportados sobre la herramienta desarrollada durante el curso.

## Screenshots pruebas exploratorias:

[Ver pruebas exploratorias](https://github.com/f-arruza/autotesting/blob/master/images/limesurvey/pruebas_exploratorias/)