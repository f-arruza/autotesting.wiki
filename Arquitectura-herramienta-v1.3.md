# Versión 1.3 (Sprint.Iteración)

A continuación se muestra el nuevo acercamiento a la arquitectura de la herramienta de pruebas a realizar, la cual se integrara con cada una de las tecnologías que se verán en el curso, para así analizar las aplicaciones ya seleccionadas.

## Modelo de Dominio
Contiene las entidades identificadas y sus relaciones acorde a la propuesta de valor descrita en el punto anterior. El origen del modelo o entidad raíz es **Project**, que hace referencia al contexto o necesidad que da lugar a todas las tareas que se estarán realizando. A continuación, una breve descripción de cada entidad:

**Application**: aplicación objeto de prueba e incluye elementos como: tipo de aplicación (Web/Móvil), URL de repositorio de código fuente y URL de instalador APK para el caso de aplicaciones móviles.

**TestPlan**: plan de pruebas relacionado a cada aplicación objetivo e incluyen elementos como: cronograma de las actividades a realizar y referencia a los  interesados que recibirán la información resultante de la ejecución de las pruebas.

**Activity**: tarea a realizar que puede ser de dos (2) tipos: generación de set de pruebas o ejecución de pruebas. La primera queda pendiente de definición en futuras iteraciones. Cada actividad debe incluir elementos como: fecha de ejecución, entorno de ejecución Web o Móvil, herramienta a utilizar, insumo (set de pruebas) y depósito de resultados.

**WebEnvironment**: definición de entorno de ejecución de pruebas para aplicaciones Web e incluye elementos como: navegador a utilizar con su respectiva versión y resolución de la pantalla.

**MovilEnvironment**: definición de entorno de aplicaciones móviles e incluye elementos como: sistema operativo, referencia del dispositivo móvil (marca y modelo) y nombre de la imagen del contenedor Docker donde está disponible el emulador. En el momento de ejecutar las pruebas, se debe instalar la aplicación móvil en este entorno.

Otros parámetros: **Browser** con su respectiva versión (Chrome 67, Electron 57, etc.), **TestType** (e2e, headless, etc.), **OperatingSystem** con su respectiva versión (Android Lollipop, Android Marshmallow, etc.) y **Device** (Samsung S8, Huawei Mate 10, etc.).

![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/ModeloDatos.png?raw=true)

## Vista de Despliegue de TestingTool
![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/DespliegueTestingTool.png?raw=true)