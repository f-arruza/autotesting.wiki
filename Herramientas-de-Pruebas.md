| Herramienta | Tipo de Pruebas | Comando de Ejecución | Descripción |
| ----- | ----- | ----- | ----- |
| Cypress 3.1.0 | Headless Testing |docker-compose run --rm cypress-[chrome/electron]  | Google Chrome v68 y Electron v57 |
| WebdriverIO 4.13.2 | Headless Testing | docker-compose run --rm webdriverio wdio | Selenium Grid Hub v3.14.0, Google Chrome v69 y Mozilla Firefox v61 |
| WebdriverIO 4.13.2 + Gremlins.js | Random Testing | docker-compose run --rm webdriverio-gremlins wdio | Selenium Grid Hub v3.14.0 y Google Chrome v69 |
| WebdriverIO 4.13.2 + Cucumber v1.0.2 | Behavior-Driven Testing | docker-compose run --rm webdriverio-cucumber wdio | Selenium Grid Hub v3.14.0 y Google Chrome v69 |
| Mochawesome v3.0.3 | N/A | docker-compose run --rm report_builder | ReportBuilder |
| Resemble.JS v2.10.3 | Visual Regression Testing | docker-compose run --rm resemblejs | Comparación de ScreenShot para determinar porcentaje de similitud |
| MDroid+ v1.0.0 | Mutation Testing | docker-compose run --rm mdroidplus | Generación de mutantes para aplicaciones Android |