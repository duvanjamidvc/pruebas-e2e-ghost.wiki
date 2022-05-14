# Pruebas end to end (E2E)
Se realizaron pruebas E2E con las herramientas Kraken y Cypress para la aplicación Ghost en la versión 4.41.3

# Cypress

## Pros

-   La información y referencias para casos de implementación es amplia, lo que facilita la construcción de cada uno de los escenarios.

-   Permite configurar la ejecución configurando si se ejecuta individualmente, de manera general, headless, head, entre otras configuraciones que facilitan el desarrollo.

-   Permite creación de escenarios con mocks, stubs de peticiones http 

-   Tiene un dashboard de monitoreo para revisar el status de las ejecuciones

## Contras

-   Lanza algunas excepciones fuera de las misma de la página bloqueando flujos de ejecución 

-   No existe una manera para identificar que la página haya cargado totalmente

-   Se dificulta la selección de elementos ya que no se puede identificar cuando la página se ha cargado totalmente.

# Kraken

## Pros

-   Facilita el uso del patrón Give-When-Then en la creación de escenarios.

-   La división por features ayuda a la segmentación de las pruebas.

## Contras

-   Se hace necesario el uso frecuente de timmers para una correcta ejecución.

-   No permite crear varios escenarios en un mismo archivo .feature.

-   Presenta fallas en la ejecución en sistema operativo Windows.

-   A pesar de usar cucumber no tiene todas las funcionalidades del mismo

-   La documentación es escasa y la que existe falta ser complementada

-   Por cada .feature genera un reporte lo cual dificulta el análisis de los resultados de la prueba

-   Cuando se ejecutan los escenarios no permite cambiar el foco a otro programa mientras finalizan.

# Pruebas de regresión visual 

## Resemble JS

### Pros

### Contras