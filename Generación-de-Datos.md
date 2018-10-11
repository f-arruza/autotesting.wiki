# Generación de Datos de Entrada

Uno de los elementos importantes a tener en cuenta en la construcción de casos de prueba, son los datos de entrada a utilizar para validar diferentes escenarios y flujos planteados en el alcance. Es importante que los datos simulen el entorno productivo, donde participan muchísimos usuarios con patrones diferentes de comportamiento y uso de las aplicaciones, por tanto, puede surgir un volumen infinito de datos con características muy variadas.

Generar los datos de forma manual puede sesgar el alcance de las variantes introducidas en el ejercicio de pruebas, ya que estarán ajustados a los patrones de uso propios de la persona que diseñe los escenarios y no coincidirán con el uso del sistema en el mundo real.

Generar los datos de forma automática utilizando alguna herramienta que los produzca es una alternativa ampliamente utilizada, pero en su inmensa mayoría lo hacen de manera aleatoria, por tanto, carecen de realismo o sentido y esto puede ser un problema ya que tampoco coincidirá con el uso en el mundo real. Otro inconveniente de utilizar datos sin sentido, es que no pueden ser utilizados en pruebas de aceptación ya que carecen de coherencia, por tanto, validar el cumplimiento de las expectativas del usuario y sus requerimientos resulta complejo.

Hoy en día, existen herramientas como [Mocharoo](https://mockaroo.com) que permiten generar datos de manera automática utilizando estrategias que pretenden garantizar un equilibrio entre la generación sin sentido (100% aleatorios) y la generación de datos cercano a lo real.

## Nuestra propuesta:
Hemos creado el mecanismo de integración entre las API de automatización de pruebas: 
* Webdriver.io
* Webdriver.io + Cucumber
* Cypress

Esto nos permite construir escenarios de pruebas que utilicen datos de entrada generados en tiempo de ejecución, por tanto, para una se soportará en información de entrada diferente lo que permite hacerlos más robustos.

Los datos generados tienen tipos de datos relacionados a su contexto de negocio, se generan de forma aleatoria, pero sin dejar de ser realistas.

**Integración con herramientas de pruebas:**

Los elementos incluidos en esta iteración, se les colocó la etiqueta **NUEVO!!!**.
![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/containers_3.1.png?raw=true)