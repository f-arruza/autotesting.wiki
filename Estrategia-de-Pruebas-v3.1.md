# Estrategia de pruebas

A continuación se detalla la estrategia de pruebas seguida para la implementación Número 1 del Sprint 3, haciendo uso de la herramienta web bajo pruebas: **[LimeSurvey](https://github.com/LimeSurvey/LimeSurvey)**, y las applicaciones móviles: **[OmiNotes](https://github.com/federicoiosue/Omni-Notes)** y **[Glucosio](https://github.com/Glucosio/glucosio-android)**.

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
| Equipo 1 (CPU 4 cores, RAM 8GB, HDD 40GB, SO Ubuntu 16.04) | 40 | $ 139,2 | $ 5.568,00 |
| Equipo 2 (CPU 4 cores, RAM 8GB, HDD 40GB, SO Ubuntu 16.04) | 40 | $ 139,2 | $ 5.568,00 |
| **Subtotal** | 80 | $ 139,2 | $ 11.136,00 |

| Presupuesto | Valor (COP) |
| ----- | ---- |
| **Total** | $ 3.131.136,00 |

## Objetivos del proceso de pruebas:

El objetivo es utilizar mecanismos para la **Generación de Datos** y utilizarlos como entrada en la ejecución de pruebas. Esto haciendo uso de herramientas como [Mockaroo](https://mockaroo.com) y [Podam](https://mtedone.github.io/podam/) tanto para pruebas sobre aplicaciones Web como sobre aplicaciones móviles.

Se implementará un mecanismo que permita integrar las herramientas antes mencionadas en la ejecución de escenarios de pruebas previamente implementados.

## Funcionalidades a probar:

En esta iteración no se construyeron nuevos _TestCases_, ya que los esfuerzos estuvieron orientados a aumentar el número de herramientas de pruebas integradas con **Autotesting**, esto con el objetivo de soportar los tipos de pruebas vistos en el curso tanto para aplicaciones Web como Móviles.

## Tipos y niveles de pruebas a realizar, de acuerdo con los elementos anteriores descritos en la estrategia:

**Unidad** | ~~Integración~~ | ~~Sistema~~ | ~~Aceptación~~

* **Manual:** Pruebas exploratorias manuales de las funcionalidades.
* **Funcional:** Probando las funcionalidades seleccionadas.
* **Automática:** integración de herramienta para la generación de datos.