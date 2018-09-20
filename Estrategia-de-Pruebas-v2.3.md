# Estrategia de pruebas

A continuación se detalla la estrategia de pruebas seguida para la implementación Número 3 del Sprint 2, haciendo uso de la herramienta web bajo pruebas: **[LimeSurvey](https://github.com/LimeSurvey/LimeSurvey)**, y las applicaciones móviles: **[OmiNotes](https://github.com/federicoiosue/Omni-Notes)** y **[Glucosio](https://github.com/Glucosio/glucosio-android)**.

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

## Objetivos del proceso de pruebas:

El objetivo es utilizar el tipo de pruebas **Visual Regression Testing** haciendo uso de la herramienta ResembleJ tanto para la aplicación Web como para las aplicaciones móviles, para hacer la validación correspondiente a cada una de las funcionalidades escogidas.

## Funcionalidades a probar:

En esta iteración no se construyeron nuevos _TestCases_, ya que los esfuerzos estuvieron orientados a aumentar el número de herramientas de pruebas integradas con **Autotesting**, esto con el objetivo de soportar los tipos de pruebas vistos en el curso tanto para aplicaciones Web como Móviles.

## Tipos y niveles de pruebas a realizar, de acuerdo con los elementos anteriores descritos en la estrategia:

~~Unidad~~ | ~~Integración~~ | **Sistema** | ~~Aceptación~~

* **Manual:** Visual Regression Testing.
* **Funcional:** Probando las funcionalidades seleccionadas.
* **Automática:** Se ejecutarán los procesos automatizados para validar las funcionalidades soportadas con la herramienta Cucumber para la aplicación Web y Calabash-Android para las aplicaciones móviles sobre las aplicaciones seleccionadas.