### Comandos útiles:
* `docker system prune -a`
* `docker volume ls`
* `docker volume prune`
* `docker network ls`

### Herramientas:
| Nro. | Herramienta | Tipo de Prueba | Comando de Ejecución | Descripción |
| ----- | ----- | ----- | ----- | ----- |
| 1 | Monitoring-Tools + Nginx + ReportBuilder + ReportsApplication | N/A | docker-compose -f docker-compose.base.yml up -d | Prometheus + cAdvisor + Grafana + AlertManager + Nginx + Mochawesome + Django |
| 2 | Mochawesome v3.0.3 | N/A | docker-compose -f docker-compose.base.yml run --rm report_builder | ReportBuilder. |
| 3 | Cypress 3.1.0 | Headless Testing | docker-compose run --rm cypress-chrome / docker-compose run --rm cypress-electron  | Google Chrome v68 y Electron v57 |
| 4 | WebdriverIO 4.13.2 | Headless Testing | docker-compose run --rm webdriverio wdio | Selenium Grid Hub v3.14.0, Google Chrome v69 y Mozilla Firefox v61 |
| 5 | WebdriverIO 4.13.2 + Gremlins.js | Random Testing | docker-compose run --rm webdriverio-gremlins wdio | Selenium Grid Hub v3.14.0 y Google Chrome v69 |
| 6 | WebdriverIO 4.13.2 + Cucumber v1.0.2 | Behavior-Driven Testing | docker-compose run --rm webdriverio-cucumber | Selenium Grid Hub v3.14.0 y Google Chrome v69 |
| 7 | Resemble.JS v2.10.3 | Visual Regression Testing | docker-compose run --rm resemblejs | Comparación de ScreenShot para determinar porcentaje de similitud. |
| 8 | Stryker v0.29.2 | Mutation Testing | docker-compose run --rm stryker | Generación de mutantes para aplicaciones web implementadas en Angular |
| 9 | VRT Webapp | Visual Regression Testing | docker-compose run --rm -d -p 8083:80 vrtapp | ResembleJS. |
| 10 | MDroidPlus v1.0.0 | Mutation Testing | export MAIN_CLASS="it.feio.android.omninotes" & docker-compose run --rm mdroidplus | Generación de mutantes para aplicaciones móviles Android. |
| 11 | Gradle v4.1 + SDK v26 | N/A | docker-compose run --rm android-builder | Compilación y contrucción de instaladores de aplicaciones móviles Android. |
| 12 | Mobile Environment | N/A | docker-compose -f docker-compose.mobile.yml up -d | Selenium Hub + Appium + Android Emulators. |
| 13 | MDroidPlus + Android-Builder + Calabash-Android | Mutation Testing | ./run_mdroidplus.sh | Flujo de Trabajo: MDroidPlus + Android-Builder + Calabash-Android. |