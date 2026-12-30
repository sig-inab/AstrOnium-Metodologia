# 33 · Susceptibilidad a Heladas Forestales (WRF + DEM 20 m + ANACAFE / ICC) (`suscHeladasWrf`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Susceptibilidad a Heladas Forestales (WRF + DEM 20 m + ANACAFE / ICC) |
| **Categoría** | Susceptibilidad Quincenal (WRF Oficial) |
| **Módulo / Visor** | Susceptibilidad Climática Forestal (ArcGIS Experience Builder · Portal SIG-INAB) |
| **Unidad** | índice 0–100 (Sin riesgo >10 °C a Helada severa ≤0.5 °C) |
| **Fuentes de datos** | INSIVUMEH WRF (t_tmin, s_frio) + DEM 20 m (IGN) + Red ANACAFE + Red Privada REDMET ICC (~189 estaciones, QC OMM-488) |
| **Sensor / Reanálisis** | WRF INSIVUMEH 4 km reescalado por gradiente adiabático (-0.0065 °C/m) y calibrado con estaciones limpias ANACAFE + ICC (QC OMM-488) |
| **Resolución nativa** | WRF 4 km + DEM 20 m |
| **Resolución de despliegue** | 250 m/pix (GeoTIFF en GTM oficial IGN · Despliegue web en Web-Mercator EPSG:3857) |
| **Temporalidad** | Quincenal (mínimo absoluto registrado en 15 días + perspectiva 15 días) |
| **Período de referencia** | Mínimo térmico absoluto de la quincena (preserva eventos nocturnos agudos) |
| **Sistema de referencia espacial** | GTM (Guatemala Transverse Mercator, oficial IGN) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Float32, DEFLATE, GTM): índice continuo de Susceptibilidad a Heladas WRF-DEM [0–100] mapeado desde T_ef (>10 °C Muy Baja hasta ≤0.5 °C Muy Alta; NoData = −9999.0). |

## Descripción

Identifica exposición de viveros, plantaciones y bosques de altura (> 1,500 m s. n. m.) a temperaturas mínimas críticas y sensación térmica fría, preservando el mínimo absoluto quincenal por subregiones, regiones INAB, municipios y departamentos.

## Fórmula / Expresión matemática

T_ef = 0.75·min(Tmin_calibrada) + 0.25·min(s_frio_DEM)  →  >10°C (Muy Baja), 6–10°C (Baja), 3–6°C (Moderada), 0.5–3°C (Alta), ≤0.5°C (Muy Alta)

## Variables de la fórmula

Tmin_calibrada: mínimo absoluto diario WRF + DEM (-0.0065 °C/m) + corrección residual ANACAFE + ICC (QC OMM-488); s_frio_DEM: sensación fría WRF ajustada por altitud.

## Metodología de procesamiento

1) Descarga diaria de temperatura mínima (t_tmin1.tif / tmin1..15) y sensación térmica fría (s_frio1.tif / s_frio1..15) del WRF INSIVUMEH (4 km) para los 15 días de Diagnóstico y los 15 días de Perspectiva. 2) Desagregación altitudinal a 250 m con el gradiente adiabático (−0.0065 °C/m) sobre el DEM 20 m (IGN) y calibración diaria por residuales en Diagnóstico con las estaciones OMM-488 (ANACAFE + ICC). 3) Consolidación por mínimo absoluto quincenal (evitando promedios que oculten eventos nocturnos agudos), cálculo de la temperatura fría efectiva T_ef = 0.75·Tmin_abs + 0.25·min(s_frio_abs, Tmin_abs) y mapeo continuo a la escala 0–100 según umbrales forestales (>10 °C, 6–10 °C, 3–6 °C, 0.5–3 °C y ≤0.5 °C).

## Uso forestal y umbrales

Alta (0.5–3.0 °C): riesgo de helada radiativa en valles y viveros; Muy Alta (≤ 0.5 °C): congelamiento foliar severo.

## Limitaciones técnicas

Inversiones térmicas micro-locales en fondos de hondonadas muy estrechas (< 250 m) pueden registrar valores 1–2 °C más fríos que el píxel.

## Cita sugerida

> Instituto Nacional de Bosques (INAB) & INSIVUMEH. (2026). Susceptibilidad a Heladas Forestales WRF-DEM (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — INAB. Fuentes primarias: WRF INSIVUMEH y DEM 20 m (IGN); calibración in situ con registros de la Asociación Nacional del Café (ANACAFE) y del Instituto Privado de Investigación sobre Cambio Climático (ICC).
