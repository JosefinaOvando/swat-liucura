# Respuesta ecohidrológica simulada del río Liucura

Proyecto final del curso Visualización de Datos Medioambientales, AGP3141.

**Autora:** Josefina Ovando León  
**Institución:** Pontificia Universidad Católica de Chile

**[Ver el informe y los resultados](https://josefinaovando.github.io/swat-liucura/)**

[Datos y métodos](https://josefinaovando.github.io/swat-liucura/informe/datos.html)

## Objetivo

Comparar los caudales simulados mediante el software SWAT+ al utilizar tres productos de
cobertura del suelo distintas — Catastro de Vegetación de CONAF, MapBiomas y CLDynamic- y contrastarlos con
observaciones de la estación Río Liucura en Liucura, disponibles en CAMELS-CL.

Se realizó un análisis de desempeño con las métricas: RMSE, NSE, PBIAS y KGE. Posteriormente, para la cobertura con el mejor desempeño se examinó su compórtamiento para los meses de caudal bajo, intermedio y alto. Por último, se
describe la estacionalidad de sedimentos observados en el río Trancura y
nitrato observado en el río Pucón en Balseadero Quelhue, a modo de análisis exploratorio de esos datos.

## Organización carpetas

- `datos/`: archivos de entrada.
    -  |`observados/` : registros de caudales, sedimentos y nitratos. 
    -  |`swat_simulados/`: archivos de salida para cada cobertura evaluada. 
    -  |`procesados/`: tablas observadas y simuladas preparadas para el análisis.
- `scripts/`: lectura de datos, cálculos y figuras.
- `output/`: tablas generadas y validación de datos.
- `figuras/`: gráficos exportados.
- `analisis.qmd`: informe reproducible.
- `index.qmd`: portada del sitio.
- `informe/`: documentación de datos y métodos.
- `docs/`: sitio web generado por Quarto.

## Reproducir el informe
## Datos y reproducibilidad

Los archivos originales se conservan separados de los datos
procesados y de los resultados. Los meses de caudal observado
incompletos se documentan y se excluyen de las métrica, no se
reemplazan los faltantes por cero.

El tratamiento de los registros DGA, las unidades y las
limitaciones se explican en
[Datos y métodos](https://josefinaovando.github.io/swat-liucura/informe/datos.html).

La reproducibilidad de esta entrega abarca el postprocesamiento
de las salidas disponibles de SWAT+ y el análisis de las observaciones.
La preparación meteorológica, espacial y la ejecución del modelo
son etapas previas.

1. Instalar R y Quarto.
2. Abrir `swat-liucura.Rproj` en RStudio.
3. Ejecutar `renv::restore()` en la consola de R.
4. Ejecutar `quarto render --to html` en la terminal.
5. Abrir `docs/index.html`.

Los scripts se ejecutan automáticamente al generar el informe.


## Fuentes

- [CAMELS-CL](https://www.cr2.cl/camels-cl/)
- [Dirección General de Aguas](https://dga.mop.gob.cl/)
- [Documentación de SWAT+](https://swatplus.gitbook.io/io-docs/)
