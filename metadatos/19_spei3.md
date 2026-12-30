# 19 · SPEI-3 (Sequía de Corto Plazo, 3 meses) (`spei3`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | SPEI-3 (Sequía de Corto Plazo, 3 meses) |
| **Categoría** | Climatología Forestal |
| **Módulo / Visor** | Climatología Forestal |
| **Unidad** | índice z estandarizado (OMM) |
| **Fuentes de datos** | Copernicus ERA5-Land / CHIRPS v3.0 · Estándar OMM-N° 1173 |
| **Sensor / Reanálisis** | Serie histórica 1981–presente (ERA5-Land + CHIRPS v3.0) |
| **Resolución nativa** | ~5 km (ajuste probabilístico nativo) |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Escala móvil de 3 meses · Actualización quincenal |
| **Período de referencia** | Calibrado sobre serie histórica 1981–presente (Normal OMM 1991–2020) |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de SPEI-3 (Sequía de Corto Plazo, 3 meses) expresado en índice z estandarizado (OMM); píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Índice Estandarizado de Precipitación-Evapotranspiración a 3 meses; captura sequías estacionales y canículas incluyendo el efecto agravante del calor sobre la evaporación.

## Fórmula / Expresión matemática

D_3 = Σ_{i=0}^{2} (P_{t-i} − ET0_{t-i})  →  F_GLO(D_3) Log-Logística Generalizada (L-momentos)  →  SPEI-3 = Φ⁻¹(F_GLO(D_3)) ∈ [−3.09, +3.09]

## Variables de la fórmula

D_3: balance hídrico acumulado en 3 meses; F_GLO(·): distribución Log-Logística Generalizada (Hosking & Wallis, 1997 / Vicente-Serrano et al., 2010); Φ⁻¹: inversa normal estándar.

## Metodología de procesamiento

1) Ensamblaje del balance hídrico climático mensual D = P − ET0 FAO-56 (1981–presente) sobre malla climática nativa de ~5 km integrando ERA5-Land y los últimos 24 meses de precipitación observada CHIRPS v3.0. 2) Acumulación móvil trimestral (D_3) y ajuste probabilístico píxel a píxel mediante la distribución Log-Logística Generalizada (GLO) por L-momentos insesgados usando `climate_indices` (NOAA/NIDIS, validado contra SPEIbase v2.11 y el paquete R `SPEI`), calibrado estrictamente sobre la Normal Estándar OMM 1991–2020 (Hosking & Wallis, 1997; Vicente-Serrano et al., 2010; OMM-N° 1173). 3) Transformación equiprobable normal inversa Φ⁻¹(F_GLO(D_3)) ∈ [−3.09, +3.09], cálculo estadístico nativo a ~5 km y remuestreo bilineal a la malla de exportación nacional de 250 m sin distorsionar los puntajes z.

## Uso forestal y umbrales

OMM: ≥ +1.5 muy húmedo; −0.99 a +0.99 normal; −1.00 a −1.49 sequía moderada; −1.50 a −1.99 sequía severa; ≤ −2.00 sequía extrema (alto impacto en plantaciones recién establecidas y pastizales/sotobosque).

## Limitaciones técnicas

Al tener ventana corta (3 meses), oscila con rapidez frente a un solo mes muy lluvioso o seco.

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Índice Estandarizado de Precipitación-Evapotranspiración SPEI-3 (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Módulo de Climatología Forestal de Guatemala. Fuentes primarias: CHIRPS v3.0 (UCSB) y reanálisis Copernicus C3S ERA5-Land (1981–2026); metodología OMM-N° 1173 / Vicente-Serrano et al. (2010) calibrada sobre Normal OMM 1991–2020.
