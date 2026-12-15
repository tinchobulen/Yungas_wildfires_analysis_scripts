# Yungas_wildfires_analysis_scripts
Scripts for analyzing wildfire impacts using soundscape data and spectral indices.

Combining remote sensing analytical tools to assess the impact of wildfires on the Yungas piedmont forest, NW Argentina

# Combining remote sensing analytical tools to assess the impact of wildfires on the Yungas piedmont forest, NW Argentina

Versión en R Markdown de todos los análisis hechos después del rechazo (diciembre 2026). Cada `.Rmd` tiene su `.html`
renderizado con los resultados. Abrir la carpeta como proyecto de RStudio (o fijar el directorio de trabajo en esta
carpeta) y renderizar con `rmarkdown::render("02_acustica_momento_del_dia.Rmd")`, etc.

| Documento | Contenido | Figuras del manuscrito |
|---|---|---|
| `01_gee_extraccion_rgee.Rmd` | Earth Engine con `rgee`: partes A a F, MapBiomas Fuego, muestra de paisaje (G1, G2), controles de piedemonte (G1b, G2b), requemado (G3). **No se ejecuta al renderizar** (requiere credenciales); las tablas que produce ya están en `datos/`. Traducción no probada en `rgee`. | |
| `02_acustica_momento_del_dia.Rmd` | Índices acústicos por grabación, hora y momento del día, GAMM por momento, FDR. | Fig. 5 |
| `03_satelital_linea_base_BACI.Rmd` | Comparabilidad previa (TOST), contrafactual armónico por sitio, BACI, recuperación (RR80), anomalías trimestrales. | Fig. 3, Fig. 7 |
| `04_mapbiomas_historia_y_amplitud.Rmd` | Historia de fuego 1999 a 2025 por sitio (MapBiomas Fuego C1), amplitud estacional y DiD. | Fig. 2 |
| `05_paisaje_severidad_requemado.Rmd` | Emparejamiento por Mahalanobis, efecto por severidad y año, requemado 2023 a 2025, sensibilidad sin requemados. | Fig. 8 |

`R/comunes.R`: rutas, sitios, colores, tema de ggplot y armónicos, cargado por todos los documentos.

## Datos (`datos/`)

* `acustica/raw/<id de Drive>.csv`: 78 archivos `indices_alfa.csv` (scikit-maad) de la carpeta de Martín.
* `acustica/promedios_diarios_indices_alfa.csv`: asignación archivo, sitio y fecha (procesamiento de octubre).
* `satelital/`: tablas de las partes B a F de Earth Engine (`E_serie_sitios_2017_2026.csv`, `D2_FIRMS_1km.csv`, etc.).
* `mapbiomas/`: fracción quemada por sitio (125 m y 500 m).
* `paisaje/`: G1, G1b, G2, G2b y G3.

## Salidas (`salidas/`)

Tablas por módulo (`acustica/`, `satelital/`, `mapbiomas/`, `paisaje/`) y `figuras/` con las figuras 2, 3, 5, 7 y 8 del
manuscrito (PNG, 183 mm de ancho, 400 dpi).

`referencia_python/` guarda las tablas de la corrida anterior (Python y Rscript) para comparar.

## Paquetes

R >= 4.3 con `mgcv`, `nlme`, `dplyr`, `tidyr`, `readr`, `ggplot2`, `patchwork`, `knitr`, `rmarkdown`. Para el documento 01,
además `rgee` y una cuenta de Earth Engine.

## Supuestos pendientes de confirmar con Martín

* Hora de cada grabación asignada por orden en los días con 144 grabaciones; relojes en hora local (UTC-3).
* Bandas de frecuencia del NDSI, ganancia, rotación de grabadores, correspondencia de códigos de sitio, BN03 y BN05.
