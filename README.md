Wildfire impact on the Yungas piedmont forest (NW Argentina): R code
Code accompanying the manuscript "Combining remote sensing analytical tools to assess the impact of wildfires on the Yungas piedmont forest, NW Argentina".

The study combines Sentinel-2 imagery, MapBiomas Fuego and passive acoustic monitoring to evaluate the impact of the September 2022 wildfire on the piedmont forest of Calilegua National Park (Jujuy, Argentina). It compares burned (BF), semi-burned (SBF) and non-burned (NF) forest sites.

All analyses are written as R Markdown documents (`.Rmd`). Each document explains what it does, reads its inputs from `datos/`, writes tables and figures to `salidas/` (or `resultados/`), and ends with `sessionInfo()`.
---
Contents
File	What it does	Manuscript output
`analisis_incendio_yungas.Rmd`	First post-fire year at the nine recorder sites: selection of non-redundant indices, GAMM trajectories by forest type, spectral–acoustic correlations, cross-correlation lags with maxT permutation, and time to halve the initial BF − NF difference (t50).	Trajectory and lag figures; Tables 1–4
`correr_escenarios.R`	Renders `analisis_incendio_yungas.Rmd` once per sensitivity scenario, plus a run with NBR instead of NDVI.	One HTML report per scenario
`01_gee_extraccion_rgee.Rmd`	Google Earth Engine extraction with `rgee`: Sentinel-2 series 2017–2026, fire date, burn severity (dNBR, RdNBR, RBR), MODIS/FIRMS fire history, covariates, MapBiomas Fuego, landscape sample and piedmont controls. Not executed when rendered (`eval = FALSE`).	Input tables in `datos/`
`02_acustica_momento_del_dia.Rmd`	Acoustic indices per 1-min recording, time of day (night, dawn, day, dusk), GAMM per period of the day, FDR correction.	Fig. 5
`03_satelital_linea_base_BACI.Rmd`	Pre-fire comparability (TOST), harmonic counterfactual per site, BACI fire effect, site recovery (RR80), quarterly NBR anomalies.	Fig. 3, Fig. 7
`04_mapbiomas_historia_y_amplitud.Rmd`	Fire history 1999–2025 per site (MapBiomas Fuego C1); seasonal amplitude and difference-in-differences.	Fig. 2
`05_paisaje_severidad_requemado.Rmd`	Landscape-scale recovery: Mahalanobis matching with piedmont controls, effect by severity class and post-fire year, reburning 2023–2025, sensitivity without reburned points.	Fig. 8
`R/comunes.R`	Shared settings loaded by documents 02–05: paths (`ruta_dato()`, `ruta_salida()`), sites, colours, ggplot theme, harmonic terms, `tabla()` and `guardar_fig()`.	
---
Repository structure
```
.
├── README.md
├── analisis_incendio_yungas.Rmd
├── correr_escenarios.R
├── 01_gee_extraccion_rgee.Rmd
├── 02_acustica_momento_del_dia.Rmd
├── 03_satelital_linea_base_BACI.Rmd
├── 04_mapbiomas_historia_y_amplitud.Rmd
├── 05_paisaje_severidad_requemado.Rmd
├── indices_acusticos_opticos_S2H_v3.csv     # input of analisis_incendio_yungas.Rmd
├── R/
│   └── comunes.R
├── datos/
│   ├── acustica/
│   │   ├── raw/<drive_id>.csv               # 78 indices_alfa.csv files (scikit-maad, one row per 1-min recording)
│   │   └── promedios_diarios_indices_alfa.csv
│   ├── satelital/                           # E_serie_sitios_2017_2026.csv, D2_FIRMS_1km.csv, C1_severidad_sep2022.csv, F_distancias.csv, ...
│   ├── mapbiomas/                           # MB_fraccion_125m.csv, MB_fraccion_500m.csv, MB_mes_500m.csv
│   └── paisaje/                             # G1, G1b, G2, G2b and G3 tables
├── salidas/                                 # created by documents 02–05
└── referencia_python/                       # tables from the previous Python run, for comparison
```
---
Requirements
R ≥ 4.3 and RStudio (recommended).
R packages:
```r
install.packages(c("rmarkdown", "knitr", "readr", "dplyr", "tidyr", "ggplot2",
                   "cowplot", "patchwork", "mgcv", "nlme", "MASS"))
```
Only for `01_gee_extraccion_rgee.Rmd`: the `rgee` package, a Python installation configured with `rgee::ee_install()`, and a Google Earth Engine account with access to the project and the sites asset.
`R/comunes.R` must load `dplyr` with `library()`. The documents use the `%>%` pipe.
---
How to run
1. Open the project
Clone the repository and open the folder as an RStudio project, or set the working directory to the repository root:
```r
setwd("path/to/repository")
```
All paths are relative to the repository root.
2. Earth Engine extraction (optional)
`01_gee_extraccion_rgee.Rmd` documents how every table in `datos/satelital/`, `datos/mapbiomas/` and `datos/paisaje/` was produced. These tables are already included, so you do not need to run it to reproduce the analyses.
To re-extract the data, open the document, run the chunks one by one in RStudio and wait for the Drive exports to finish (section 16 shows their status). Then download the CSV files from the Drive folder `Nina_vol2_post_rechazo` into the matching `datos/` subfolders. Lines marked `# REVISAR` may need adjusting to your `rgee` version.
3. First post-fire year analysis
```r
rmarkdown::render("analisis_incendio_yungas.Rmd")
```
This runs the main scenario with all data. Results are written to:
`seleccion/`: correlation matrices, retained indices and the correlation figure.
`resultados/`: prepared data, GAMM models, Tables 1–2, period differences, lags, autocorrelation, t50 and figures.
Parameters. The document header has three parameters that can be changed when rendering:
Parameter	Values	Default
`escenario`	`principal`, `sin_incompletos` (acoustic data missing for days with < 72 recordings), `sin_no_verificados` (acoustic data missing where raw files could not be verified), `estricto` (both exclusions)	`principal`
`seleccion`	`auto` (indices retained by the screening), `alt_NBR` (NBR instead of NDVI), `todos` (all 17 indices)	`auto`
`n_perm`	number of permutations for the lag test	`499`
```r
rmarkdown::render("analisis_incendio_yungas.Rmd",
                  params = list(escenario = "estricto", seleccion = "auto", n_perm = 499),
                  output_file = "informe_estricto.html")
```
Each scenario writes to its own folder (`resultados_sin_incompletos/`, `resultados_estricto/`, etc.).
To run all four scenarios and the NBR sensitivity run in one go:
```r
source("correr_escenarios.R")
```
Run time. The permutation test (section 5.10) is the slowest step. Each acoustic–spectral pair is saved to `resultados*/rezagos_tmp_v3/` as soon as it finishes. If the run stops, rendering again resumes from the last saved pair. Delete that folder to recompute from scratch.
4. Analyses added after review (documents 02–05)
The four documents are independent and can be rendered in any order:
```r
rmarkdown::render("02_acustica_momento_del_dia.Rmd")
rmarkdown::render("03_satelital_linea_base_BACI.Rmd")
rmarkdown::render("04_mapbiomas_historia_y_amplitud.Rmd")
rmarkdown::render("05_paisaje_severidad_requemado.Rmd")
```
Each one loads `R/comunes.R`, reads from `datos/` and writes to:
`salidas/acustica/`, `salidas/satelital/`, `salidas/mapbiomas/`, `salidas/paisaje/`: result tables.
`salidas/figuras/`: manuscript Figures 2, 3, 5, 7 and 8 (PNG, 183 mm wide, 400 dpi).
`03_satelital_linea_base_BACI.Rmd` runs four baselines (BF and SBF, each with the full pre-fire baseline and with the baseline ending before the 2020 fire). The main results use the pre-2020 baseline; the full baseline is a sensitivity check.
---
Reproducibility
Random seeds are fixed in the code (`set.seed(2026)` for figure bands, permutations, t50 simulations and landscape matching; seeds 2026 and 7 for the Earth Engine samples).
Every rendered report ends with `sessionInfo()`, which records the R and package versions used.
Small differences can appear with other versions of `mgcv`/`nlme`: a model that converges with CAR1 autocorrelation in one version may need to be fitted without it in another. The documents report when this happens (`con_CAR1` column), and `02_acustica_momento_del_dia.Rmd` documents one such case.
---
Assumptions to be aware of
The time of each acoustic recording is assigned by order (00:00 to 23:50, every 10 min) on days with 144 recordings; recorder clocks are assumed to be in local time (UTC−3).
NDSI uses scikit-maad frequency bands (biophony 2–8 kHz, anthropophony 1–2 kHz).
Fire dates: BF, 7–9 September 2022 (MODIS MCD64A1 and FIRMS); SBF, around 5 December 2022 (NBR drop and FIRMS).
---

Contact
Martin Boullhesen, m.boullhesen@conicet.gov.ar
Jose Luis Agüero, chaf.jla@gmail.com
