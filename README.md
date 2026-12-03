# Respuesta ecohidrológica simulada del río Liucura

Proyecto final del curso Visualización de Datos Medioambientales, AGP3141.

**Autora:** Josefina Ovando León  
**Institución:** Pontificia Universidad Católica de Chile

## Objetivo

Comparar los caudales simulados mediante el software SWAT+ al utilizar tres productos de
cobertura del suelo distintas — Catastro de Vegetación de CONAF, MapBiomas y CLDynamic- y contrastarlos con
observaciones de la estación Río Liucura en Liucura, disponibles en CAMELS-CL.

Se realizó un análisis de desempeño con las métricas: RMSE, NSE, PBIAS y KGE. Posteriormente, para la cobertura con el mejor desempeño se examinó su compórtamiento para los meses de caudal bajo, intermedio y alto. Por último, se
describe la estacionalidad de sedimentos observados en el río Trancura y
nitrato observado en el río Pucón en Balseadero Quelhue, a modo de análisis exploratorio de esos datos.

## Organización carpetas

- `datos/`: archivos de entrada.
     |`observados/` : registros de caudales, sedimentos y nitratos
     |`swat_simulados/`: archivos de salida para cada cobertura evaluada. 
     |`procesados/`
- `scripts/`: lectura de datos, cálculos y figuras.
- `output/`: tablas generadas.
- `figuras/`: gráficos exportados.
- `analisis.qmd`: informe reproducible.
- `index.qmd`: portada del sitio.
- `informe/`: documentación de datos y métodos.
- `docs/`: sitio web generado por Quarto.

## Reproducir el informe

1. Instalar R y Quarto.
2. Abrir `swat-liucura.Rproj` en RStudio.
3. Ejecutar `renv::restore()` en la consola de R.
4. Ejecutar `quarto render --to html` en la terminal.
5. Abrir `docs/index.html`.

Los scripts se ejecutan automáticamente al generar el informe. La primera
descarga de CAMELS-CL requiere internet si falta el CSV local.


## Fuentes

- [CAMELS-CL](https://www.cr2.cl/camels-cl/)
- [Dirección General de Aguas](https://dga.mop.gob.cl/)
- [Documentación de SWAT+](https://swatplus.gitbook.io/io-docs/)