# Bitácora - Iteración 2.3

| Fecha | Responsable | Descripción de la actividad |
| ---- | ---- | ---- |
| 16/09/2018 | Todos | Inicio del Taller 6: Visual Regression Testing, con el objetivo de adquirir habilidades en la configuración y ejecución de este tipo de pruebas. |
| 16/09/2018 | Fernando Arruza | Búsqueda de alternativas para dockerizar la herramienta Gremlins. |
| 17/09/2018 | Fabián Triana | Prueba de despliegue de Emuladores Android dockerizados sobre ambiente virtualizado sobre VirtualBox con Ubuntu 16.04. Los contenedores iniciar pero no se logra que identifique los dispositivos. Al parecer de trata de que la configuración actual no soporta paravirtualización. |
| 17/09/2018 | Fabián Triana | Búsqueda de información en foros y demás canales disponibles en Internet relacionados con la propuesta de Emuladores Android dockerizados de Budi Utomo, con el fin de identificar posibles soluciones al inconveniente que se nos ha presentado. |
| 17/09/2018 | Fernando Arruza | Construcción de contenedor Docker para empaquetar la herramienta Gremlins. Se realizar una implementación sobre WebdriverIO con Selenium Hub y utilizando en navegador Google Chrome |
| 17/09/2018 | Fernando Arruza | Construcción de contenedor Docker para empaquetar la herramienta Cucumber. Se realizar una implementación sobre WebdriverIO con Selenium Hub y utilizando en navegador Google Chrome |
| 17/09/2018 | Fernando Arruza | Los contenedores Docker con Gremlins y Cucumber se configuraron para que generen los resultados de las pruebas con **"mochawesome"**. |
| 17/09/2018 | Julian Picon | Ajustes herramienta generación de reportes |
| 18/09/2018 | Todos | Continuación del Taller 6: Visual Regression Testing, con el objetivo de adquirir habilidades en la configuración y ejecución de este tipo de pruebas. |
| 18/09/2018 | Fabián Triana | En la búsqueda realizada se encuentra que el inconveniente de paravitualización de la propuesta de Emuladores Android dockerizados ha sido reportado en varias ocasiones y aún no tiene una solución concreta. Por tal motivo, se decide realizar una instalación de Ubuntu en una máquina física. |
| 18/09/2018 | Fernando Arruza | Se realizan pruebas de despliegue en una máquina virtual de IsCloud (Uniandes) de contenedores Docker con emuladores Android (v7.1.1 y v8.1) y no se obtienen resultados satisfactorios. Se logra iniciar los contenedores pero no reconoce los dispositivos móviles (Nexus 5 y Samsung Galaxy S6) y según parece el inconveniente se presenta debido a que se requiere aceleración de video y la máquina virtual no soporta esa capacidad. |
| 18/09/2018 | Julian Picon | Generación de datos de pruebas BDT Cucumber - LimeSurvey. |
| 19/09/2018 | Julian Picon | Revisión de herramientas móviles para generación de pruebas BDT. |
| 19/09/2018 | Fabián Triana | Despliegue de Emuladores Android dockerizados en entorno físico, se logra que reconozca los dispositivos (Samsung Galaxy S6 7 Nexus 5) y se hacen pruebas de tipo Random utilizando Monkey. |
| 20/09/2018 | Fernando Arruza | Elaboración de Reporte de resultados del Sprint #2. |
| 20/09/2018 | Fernando Arruza | Demo en video de la ejecución de los tipos de pruebas soportados para aplicaciones Web. |
| 20/09/2018 | Fabián Triana | Revisión de la herramienta Appium y su integración con WebdriverIO para la ejecución de pruebas de tipo Headless y BDT sobre aplicaciones móviles. |
| 20/09/2018 | Julián Picón | Implementación y ejecución de pruebas tipo BDT Calabash-Android sobre Glucosio y Omni_Notes. |
| 21/09/2018 | Fabián Triana / Julián Picón | Demo en video de la ejecución de los tipos de pruebas soportados para aplicaciones Móviles. |