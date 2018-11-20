| Nro. | Herramienta | Tipo de Prueba | Comando de Ejecución | Descripción |
| ----- | ----- | ----- | ----- | ----- |
| 1 | Cypress 3.1.0 | Headless Testing | docker-compose -f docker-compose.web.yml run --rm cypress-[chrome/electron]  | Google Chrome v68 y Electron v57 |
| 2 | WebdriverIO 4.13.2 | Headless Testing | docker-compose -f docker-compose.web.yml run --rm webdriverio wdio | Selenium Grid Hub v3.14.0, Google Chrome v69 y Mozilla Firefox v61 |
| 3 | WebdriverIO 4.13.2 + Gremlins.js | Random Testing | docker-compose -f docker-compose.web.yml run --rm webdriverio-gremlins wdio | Selenium Grid Hub v3.14.0 y Google Chrome v69 |
| 4 | WebdriverIO 4.13.2 + Cucumber v1.0.2 | Behavior-Driven Testing | docker-compose -f docker-compose.web.yml run --rm webdriverio-cucumber | Selenium Grid Hub v3.14.0 y Google Chrome v69 |
| 5 | Mochawesome v3.0.3 | N/A | docker-compose -f docker-compose.web.yml run --rm report_builder | ReportBuilder. Incluye Nginx para la publicación de los reportes generados. |
| 6 | Resemble.JS v2.10.3 | Visual Regression Testing | docker-compose -f docker-compose.web.yml run --rm resemblejs | Comparación de ScreenShot para determinar porcentaje de similitud. |
| 7 | Monitoring-Tools | N/A | docker-compose -f docker-compose.monitoring.yml up -d | Prometheus + cAdvisor + Grafana + AlertManager |
| 8 | MDroidPlus v1.0.0 | Mutation Testing | docker-compose -f docker-compose.mobile.yml run --rm mdroidplus | Generación de mutantes para aplicaciones móviles Android. |
| 9 | Gradle v4.1 + SDK v26 | N/A | docker-compose -f docker-compose.mobile.yml run --rm android-builder | Compilación y contrucción de instaladores de aplicaciones móviles Android. |
| 10 | Stryker v0.29.2 | Mutation Testing | docker-compose -f docker-compose.web.yml build && docker-compose -f docker-compose.web.yml run --rm stryker | Generación de mutantes para aplicaciones web implementadas en Angular |
| 11 | Mobile Environment | N/A | docker-compose -f docker-compose.mobile.yml up -d | Selenium Hub + Appium + Android Emulators. |
| 12 | MDroidPlus + Android-Builder + Calabash-Android | Mutation Testing | ./run_mdroidplus.sh | Flujo de Trabajo: MDroidPlus + Android-Builder + Calabash-Android. |