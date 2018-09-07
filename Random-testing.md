En esta iteración se realizaron pruebas utilizando dos(2) herramientas. 

* Para las aplicaciones móviles (Glucosio y Omni-Notes) se utilizó la herramienta **"monkey"** disponible con Android Studio. 
* Para la aplicación web (Limesurvey) se utilizó la herramienta **"gremlins.js"**. 

## Glucosio App
> ./adb shell monkey -p org.glucosio.android -v 10000

El inicio demora unos segundos mientras termina de cargar el archivo.

![alt text](https://github.com/f-arruza/autotesting/blob/master/images/glucosio/monkey_glucosio.gif)

## Omni-Notes App

> ./adb shell monkey -p it.feio.android.omninotes -v 10000

![Screenshot](https://github.com/julianpicon/MISO-AT-Workshop4/blob/master/MonkeyEnAndroid/screenshots/MonkeyTestinOmniNotes.gif)

## Limesurvey