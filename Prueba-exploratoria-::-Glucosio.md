# Prueba exploratoria :: Glucosio

> Descripción de Omni Notes:

**Glucosio** es un proyecto de código abierto y gratuito, creado en 2015 por un grupo de desarrolladores de código abierto para desarrollar aplicaciones de Android, iOS y Firefox OS para la gestión e investigación de la diabetes. (Fuente: [Wikipedia](https://en.wikipedia.org/wiki/Glucosio)).

**Glucosio** es la palabra italiana para glucosa (azúcar) que proviene de la palabra griega γλευκος (vino dulce). Escogimos Glucosio porque la glucosa es una parte importante del seguimiento y control de la diabetes y una de las métricas más importantes que utilizamos en las aplicaciones del proyecto.

**A quién va dirigida:** diabéticos e investigadores.

Actualmente, la diabetes afecta a más de 370 millones de personas en todo el mundo, por lo que es uno de los problemas de salud más frecuentes en el mundo. La diabetes es un grupo de enfermedades metabólicas en las cuales hay niveles altos de azúcar en la sangre durante un período prolongado de tiempo. Cientos de instituciones en todo el mundo están investigando diversos aspectos de la diabetes y buscando mejores formas de administración, nuevos medicamentos o una cura.

* URL Repo: https://github.com/Glucosio/glucosio-android
* Página oficial: https://www.glucosio.org/

> Diagrama de Arquitectura:**

![](https://github.com/f-arruza/autotesting/blob/master/images/glucosio/arq_glucosio.jpeg?raw=true)

> Contexto de ejecución del proceso de pruebas

| Concepto | Valor |
| ----- | ---- |
| Presupuesto de pruebas​ | 1 tester: $ 3.000.000 - Dispositivos: $ 3.000.000 |
| Tiempo disponible para pruebas​ | 12 hrs. |
| Cobertura | Funcionalidades preseleccionadas a probar |
| Funcional / No Funcional​ | Funcional |
| Contexto de uso​ | Pruebas automatizadas |

> Objetivos del proceso de pruebas. 

El objetivo que se tiene es el de aplicar métodos para validar y verificar las características funcionales de la aplicación y detectar los posibles fallos existentes.

>Funcionalidades a probar

1. Registrar lectura de parámetros incluyendo marca de tiempo, ver [imagen 1](https://github.com/f-arruza/autotesting/blob/master/images/glucosio/imagen01.png) e [imagen 2](https://github.com/f-arruza/autotesting/blob/master/images/glucosio/imagen02.png).
* Nivel de glucemia.
* HbA1c.
* Peso corporal.
* Presión arterial.
* Cetonas.
* Nivel de colesterol.
2. Consultar resumen de registro de parámetros por rango de tiempo (día, semana y mes), ver [imagen 3](https://github.com/f-arruza/autotesting/blob/master/images/glucosio/imagen03.png).
3. Consultar historial de registro de parámetros, ver [imagen 4](https://github.com/f-arruza/autotesting/blob/master/images/glucosio/imagen04.png).
4. Calcular el A1C.
5. Registrar un recordatorio, ver [imagen 5](https://github.com/f-arruza/autotesting/blob/master/images/glucosio/imagen05.png).
6. Enviar notificación.
7. Respaldar y exportar los datos, ver [imagen 6](https://github.com/f-arruza/autotesting/blob/master/images/glucosio/imagen06.png) e [imagen 7](https://github.com/f-arruza/autotesting/blob/master/images/glucosio/imagen07.png).
8. Registrar parámetros de configuración.
9. Ir al foro de la comunidad, ver [imagen 8](https://github.com/f-arruza/autotesting/blob/master/images/glucosio/imagen08.png).
10. Ir a página para Donar al proyecto.
11. Enviar invitaciones a un amigo.

> Tipos y niveles de pruebas a realizar, de acuerdo con los elementos anteriores descritos en la estrategia.

~~Unidad~~ | ~~Integración~~ | **Sistema** | ~~Aceptación~~

* **Manual:** En la fase exploratoria
* **Funcional:** Probando las funcionalidades seleccionados.
* **Automática:** Se ejecutarán procesos automatizados para validar las funcionalidades soportados sobre la herramienta desarrollada durante el curso.

> Screenshots pruebas exploratorias:

[Ver pruebas exploratorias ](https://github.com/f-arruza/autotesting/blob/master/images/glucosio/)


 
