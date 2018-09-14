# Estrategia de pruebas

A continuación se detalla la estrategia de pruebas seguida para la implementación Número 1 del Sprint 2, haciendo uso de la herramienta web bajo pruebas: **[LimeSurvey](https://github.com/LimeSurvey/LimeSurvey)**, y las applicaciones móviles: **[OmiNotes](https://github.com/federicoiosue/Omni-Notes)** y **[Glucosio](https://github.com/Glucosio/glucosio-android)**.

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
|**Subtotal** | 48 | $ 65.000 | $ 3.120.000,00 |
		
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

El objetivo es utilizar el tipo de pruebas **Random Testing** haciendo uso de la herramienta Gremlins para la aplicación Web y Monkey-Android para las aplicaciones móviles, para hacer la validación correspondiente a cada una de las funcionalidades escogidas.

## Funcionalidades a probar:

En las pruebas de software, las pruebas de mono (Monkey testing) son una técnica en la que el usuario prueba la aplicación o el sistema al proporcionar entradas aleatorias y verificar el comportamiento, o ver si la aplicación o el sistema fallarán.

Por lo anterior no se tienen funcionalidades a probar, ya que depende de las herramientas las pruebas que estas lancen.

[Ver pruebas Random](https://github.com/f-arruza/autotesting/wiki/Random-testing)

## Tipos y niveles de pruebas a realizar, de acuerdo con los elementos anteriores descritos en la estrategia:

~~Unidad~~ | ~~Integración~~ | **Sistema** | ~~Aceptación~~

* **Manual:** N/A
* **Funcional:** Probando las funcionalidades seleccionadas.
* **Automática:** Se ejecutarán los procesos automatizados para validar las funcionalidades soportadas con la herramientas que proveen **Random Testing**, tanto para web como para móviles.