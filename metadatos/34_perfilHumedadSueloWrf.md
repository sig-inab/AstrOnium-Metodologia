# 34 · Perfil de Humedad del Suelo (Profundidad 40–100 cm vs. Superficie) (`perfilHumedadSueloWrf`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Perfil de Humedad del Suelo (Profundidad 40–100 cm vs. Superficie) |
| **Categoría** | Susceptibilidad Quincenal (WRF Oficial) |
| **Módulo / Visor** | Susceptibilidad Climática Forestal (ArcGIS Experience Builder · Portal SIG-INAB) |
| **Unidad** | 4 clases diagnósticas (Déficit profundo, Solo superficie húmeda, Reserva radicular adecuada, Suelo saturado) |
| **Fuentes de datos** | INSIVUMEH WRF (soilw40_100cm, soilw100_200cm, pp72h) |
| **Sensor / Reanálisis** | Modelo numérico WRF INSIVUMEH 4 km (esquema de superficie Noah LSM) |
| **Resolución nativa** | WRF 4 km |
| **Resolución de despliegue** | 250 m/pix (GeoTIFF en GTM oficial IGN · Despliegue web en Web-Mercator EPSG:3857) |
| **Temporalidad** | Quincenal (estado al cierre de la quincena y variación de 15 días) |
| **Período de referencia** | Cierre de quincena oficial WRF |
| **Sistema de referencia espacial** | GTM (Guatemala Transverse Mercator, oficial IGN) · Despliegue web en Web-Mercator (EPSG:3857) |
| **Método de referencia espacial** | Ráster / Malla regular (Grid — MD_GridSpatialRepresentation, 1840 × 1840 celdas) |
| **Tipo de geometría** | Celdas regulares (píxel cuadrado continuo de 250 m × 250 m) |
| **Escala y unidad mínima de mapeo** | Escala de referencia 1:500,000 (análisis nacional/regional; no parcelario) · UMM: 6.25 ha (1 píxel = 250 m × 250 m) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Banda 1 (Byte/Float32, GTM): clase diagnóstica entera del perfil edáfico (1 = Déficit profundo, 2 = Solo superficie húmeda, 3 = Reserva radicular adecuada, 4 = Suelo saturado; NoData = 0 / −9999.0). |

## Descripción

Diagnóstico climático del perfil edáfico diseñado para diferenciar zonas donde las primeras lluvias únicamente humedecieron la superficie frente a territorios con reserva efectiva de humedad en profundidad (zona radicular).

## Fórmula / Expresión matemática

1: soilw40<28% y pp72h<8mm (Déficit profundo); 2: soilw40<28% y pp72h≥8mm (Solo superficie húmeda); 3: 28%≤soilw40<42% (Reserva radicular adecuada); 4: soilw40≥42% (Suelo saturado)

## Variables de la fórmula

soilw40: humedad volumétrica WRF 40–100 cm (%); pp72h: precipitación acumulada reciente de 72 horas (mm).

## Metodología de procesamiento

1) Ingesta de las capas de humedad volumétrica profunda (40–100 cm y 100–200 cm) del esquema de superficie Noah LSM dentro del WRF oficial de INSIVUMEH y de la precipitación acumulada de 72 horas (pp72h). 2) Remuestreo bilineal a 250 m (1840×1840 px) y clasificación en 4 estados diagnósticos: Déficit profundo (soilw40 <28% y pp72h <8 mm), Solo superficie húmeda (soilw40 <28% y pp72h ≥8 mm), Reserva radicular adecuada (28% ≤ soilw40 < 42%) y Suelo saturado (≥42%). 3) Para la Perspectiva a 15 días se proyecta la evolución del perfil mediante balance hídrico acoplado (humedad inicial WRF + lluvia pronosticada − ET₀).

## Uso forestal y umbrales

Indicador climático clave para el seguimiento de ventanas de humedad en plantaciones forestales y boletines de temporada.

## Limitaciones técnicas

Indicador regional de humedad modelada; debe complementarse en campo verificando textura, profundidad efectiva y drenaje del sitio.

## Cita sugerida

> Instituto Nacional de Bosques (INAB) & INSIVUMEH. (2026). Perfil de Humedad del Suelo 40–100 cm vs. Superficie — WRF (250 m/pix) [Conjunto de datos geoespaciales]. Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala. Fuentes primarias: modelo numérico mesoescala WRF INSIVUMEH (esquema Noah LSM: soilw40_100cm, soilw100_200cm y pp72h) y malla maestra DEM 20 m (IGN).
