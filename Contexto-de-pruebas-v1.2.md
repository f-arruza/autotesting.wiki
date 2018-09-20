## LimeSurvey

**A quién va dirigida:** estudiantes, profesores, investigadores, encuestadores o público en general.

* URL Repo: https://github.com/LimeSurvey/LimeSurvey
* Página oficial: https://limesurvey.org


## Contexto de ejecución del proceso de pruebas:

| Concepto | Valor |
| ----- | ---- |
| Tiempo disponible para pruebas​ | 12 hrs x 4 semanas = 48 hrs. |
| Cobertura | Funcionalidades preseleccionadas a probar |
| Funcional / No Funcional​ | Funcional |
| Contexto de uso​ | Pruebas automatizadas |

* Presupuesto proyectado

|Persona | Horas | Valor x Hora (COP) | Presupuesto (COP) |
| ----- | ---- | ---- | ---- |
|Tester 1 | 20 | $ 65.000 | $ 1.300.000,00 |
|Tester 2 | 20 | $ 65.000 | $ 1.300.000,00 |
|Tester 3 | 18 | $ 65.000 | $ 1.170.000,00 |
|**Subtotal** | 58 | $ 65.000 | $ 3.120.000,00 |
		
| Máquina | Horas | Valor x Hora (COP) | Presupuesto (COP) |
| ----- | ---- | ---- | ---- |
| Equipo 1 (t2.medium: cpu 2 cores, ram 4 Gb ) | 40 | $ 139,2 | $ 5.568,00 |
| Equipo 2 (t2.medium: cpu 2 cores, ram 4 Gb ) | 40 | $ 139,2 | $ 5.568,00 |
| **Subtotal** | 80 | $ 139,2 | $ 11.136,00 |

| Presupuesto | Valor (COP) |
| ----- | ---- |
| **Total** | $ 3.131.136,00 |

Se acuerda utilizar AWS como infraestructura para la realización de las pruebas. Se coloca como restricción de presupuesto los 100 dólares por integrante (Bono estudiantil), serían máximo 300 USD para toda la ejecución del proyecto. Aunque también contamos con 2250 hrs mensuales de la capa gratuita del servicio AWS EC2 (750 hrs x 3 cuentas). 

## Objetivos del proceso de pruebas:

El objetivo es utilizar el tipo de pruebas **E2E Testing** haciendo uso de la herramienta Cypress, para hacer la validación correspondiente a cada una de las funcionalidades escogidas.

## Funcionalidades a probar:

Las siguientes funcionalidades son las contempladas a probar, debido al impacto y la importancia de estas:

1. crear encuesta 
1. login
1. eliminar encuesta 
1. buscar encuesta 
1. crear grupo de preguntas 
1. activar encuesta

[Ver pruebas E2E](https://github.com/f-arruza/autotesting/wiki/LimeSurvey-::-E2E-Testing)

## Tipos y niveles de pruebas a realizar, de acuerdo con los elementos anteriores descritos en la estrategia:

~~Unidad~~ | ~~Integración~~ | **Sistema** | ~~Aceptación~~

* **Manual:** E2E Testing
* **Funcional:** Probando las funcionalidades seleccionadas.
* **Automática:** Se ejecutarán los procesos automatizados para validar las funcionalidades soportadas con la herramienta Cypress sobre la aplicación web seleccionada.