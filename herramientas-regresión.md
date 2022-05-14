# Pruebas de regresión visual 

## Resemble JS 

### Pros
-   Permite comparar de forma sencilla imágenes, devolviendo una comparativa y un análisis de los mismos.
- Si ya se tienen diseñadas las pruebas en una herramienta que tenga la capacidad de tomar screenshots, con Resemble JS se puede hacer de manera fácil la comparación de las capturas tomadas.

### Contras
-   Las diferencias son marcadas con un solo color, por lo que dificulta el análisis.
-   No cuenta con una implementación para generación de reportes.

## Backstop JS

### Pros
-   Permite generar reportes al realizar la ejecución.
-   Tiene una paleta de colores en las diferencia, permitiendo identificar más fácil las diferencias.
### Contras
- Al contar con su propia generación de reportes, si se necesita realizar una personalización del reporte se debe modificar el código de la librería.
-   Dado que se basa en Puppeteer, permite únicamente automatizar los navegadores de Chrome.
