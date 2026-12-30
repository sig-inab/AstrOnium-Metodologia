# 20 · SPEI-6 (Sequía Forestal de Mediano Plazo, 6 meses) (`spei6`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | SPEI-6 (Sequía Forestal de Mediano Plazo, 6 meses) |
| **Categoría** | Climatología Forestal |
| **Módulo / Visor** | Climatología Forestal |
| **Unidad** | índice z estandarizado (OMM) |
| **Fuentes de datos** | Copernicus ERA5-Land / CHIRPS v3.0 · Estándar OMM-N° 1173 |
| **Sensor / Reanálisis** | Serie histórica 1981–presente (ERA5-Land + CHIRPS v3.0) |
| **Resolución nativa** | ~5 km (ajuste probabilístico nativo) |
| **Resolución de despliegue** | 250 m/pix (malla nacional INAB) |
| **Temporalidad** | Escala móvil de 6 meses · Actualización quincenal |
| **Período de referencia** | Calibrado sobre serie histórica 1981–presente (Normal OMM 1991–2020) |
| **Sistema de referencia espacial** | WGS 84 (EPSG:4326) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, compresión DEFLATE): valor continuo de SPEI-6 (Sequía Forestal de Mediano Plazo, 6 meses) expresado en índice z estandarizado (OMM); píxeles fuera del territorio nacional enmascarados con NoData = −9999.0. |

## Descripción

Indicador clave de sequía forestal de mediano plazo (6 meses), altamente correlacionado con anomalías de humedad profunda, estrés fisiológico del bosque y vulnerabilidad a plagas forestales.

## Fórmula / Expresión matemática

D_6 = Σ_{i=0}^{5} (P_{t-i} − ET0_{t-i})  →  F_GLO(D_6) Log-Logística Generalizada (L-momentos)  →  SPEI-6 = Φ⁻¹(F_GLO(D_6)) ∈ [−3.09, +3.09]

## Variables de la fórmula

D_6: balance hídrico acumulado de 6 meses; F_GLO(·): distribución Log-Logística Generalizada (Hosking & Wallis, 1997); Φ⁻¹: transformación normal estándar.

## Metodología de procesamiento

1) Ensamblaje de la serie mensual de balance hídrico climático D = P − ET0 FAO-56 (1981–presente) sobre malla nativa de ~5 km (Copernicus ERA5-Land + últimos 24 meses CHIRPS v3.0). 2) Acumulación móvil semestral (D_6) y ajuste probabilístico Log-Logístico Generalizado (GLO) por L-momentos mediante `climate_indices` (NOAA/NIDIS, validado contra SPEIbase v2.11 y R `SPEI`), calibrado sobre el período de referencia OMM 1991–2020 para capturar sequías forestales de mediano plazo vinculadas a estrés fisiológico del bosque y predisposición a descortezadores. 3) Conversión a índice normalizado z ∈ [−3.09, +3.09], cálculo estadístico nativo a ~5 km y remuestreo bilineal limpio para exportación a 250 m (1840×1840 px) para publicación en GeoTIFF Float32 y visor web.

## Uso forestal y umbrales

−1.0 a −1.49: sequía forestal moderada; −1.5 a −1.99: severa (alerta en bosques de coníferas por predisposición a descortezadores); ≤ −2.0: sequía forestal extrema.

## Limitaciones técnicas

Compara siempre contra la distribución histórica local de cada píxel (una sequía de −1.5 en Petén implica distinto volumen en mm que en Zacapa, pero igual rareza estadística).

## Cita sugerida

> Instituto Nacional de Bosques (INAB). (2026). Índice Estandarizado de Precipitación-Evapotranspiración SPEI-6 Forestal (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Módulo de Climatología Forestal de Guatemala. Fuentes primarias: CHIRPS v3.0 (UCSB) y reanálisis Copernicus C3S ERA5-Land (1981–2026); metodología OMM-N° 1173 / Vicente-Serrano et al. (2010) calibrada sobre Normal OMM 1991–2020.
