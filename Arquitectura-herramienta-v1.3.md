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

**TestingTool** fue desplegado totalmente sobre contenedores de Docker, a través de una red descripta en un archivo de despliegue (docker-compose).

La arquitectura incluye cinco (5) servicios dispuestos en igual número de contenedores:

**Nginx**: servidor Web que actua como proxy reverso de peticiones hacia la aplicación Web/API y balanceador de carga en caso de que se requiera colocar más de una instancia de la aplicación Web/API.

**Django**: aplicación Web/API responsable de soportar las tareas de configuración de proyectos de pruebas y todo lo que esto conlleva. Expone cada funcionalidades a través de un API Rest habilitando la capacidad de inter-operar con software de terceros.

**PostgreSQL**: manejador de base de datos relacionales. Responsable del almacenamiento de las configuraciones realizadas, **no incluye los resultados de la ejecución de las pruebas**.

**Celery**: administrador de tarea asincrónicas y programadas. Responsable de lanzar tareas como: aprovisionamiento de ambiente de pruebas y ejecución de pruebas.

**Redis**: broker de mensajes, responsable de soportar la ejecución de tareas asincrónicas.

![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/DespliegueTestingTool.png?raw=true)

## Vistas de TestingTool
### Administración de Proyectos
![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/autotesting01.png?raw=true)
### Administración de Aplicaciones
![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/autotesting02.png?raw=true)
### Administración de Planes de Pruebas
![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/autotesting03.png?raw=true)
### Configuración de un Actividad
![Screenshot](https://github.com/f-arruza/autotesting/blob/master/images/auto_testing_tool/autotesting04.png?raw=true)