# 26 · Anomalía Térmica Superficial del Mar (SSTA NOAA) (`ensoGlobal`)

## Identificación ISO 19115

| Campo | Descripción |
|---|---|
| **Nombre del recurso** | Anomalía Térmica Superficial del Mar (SSTA NOAA) |
| **Categoría** | Climatología Forestal |
| **Módulo / Visor** | Climatología Forestal |
| **Unidad** | °C (anomalía oceánica) |
| **Fuentes de datos** | NASA JPL / NOAA — GHRSST Level 4 MUR SST Anomalies (vía NASA GIBS WMTS) |
| **Sensor / Reanálisis** | Fusión multi-sensor satelital (VIIRS, AMSR2, Sentinel-3 SLSTR y boyas in-situ) |
| **Resolución nativa** | 1 km (0.01°, cobertura oceánica global) |
| **Resolución de despliegue** | 1 km nativo (teselas WMTS directas sin reprocesamiento local) |
| **Temporalidad** | Diaria · Operativo continuo multi-sensor |
| **Período de referencia** | Anomalía diaria respecto a climatología oceánica de referencia MUR |
| **Sistema de referencia espacial** | Web-Mercator (EPSG:3857) · Cobertura oceánica global WMTS |
| **Método de referencia espacial** | Ráster teselado en línea (WMTS · Grid oceánico 0.01°) |
| **Tipo de geometría** | Celdas regulares en pirámide de teselas ráster (WMTS) |
| **Escala y unidad mínima de mapeo** | Escala sinóptica oceánica global · UMM: ~100 ha (1 píxel ≈ 1 km × 1 km) |
| **Idioma del recurso** | Español (es / spa) · Codificación UTF-8 |
| **Estándar del metadato** | ISO 19115-1:2014 / ISO 19115-2:2019 (Perfil Institucional SIG-INAB · Compatible con ArcGIS Enterprise) |
| **Entidad y atributos** | Servicio WMTS (teselas PNG RGBA Web-Mercator): anomalía de temperatura superficial del mar SSTA (°C) sobre océanos globales (sin dato sobre continentes). |

## Descripción

Mapa global en alta resolución (1 km) de anomalías de temperatura superficial del mar para vigilancia directa de El Niño / La Niña (ENSO) en el Pacífico Ecuatorial y el calentamiento del Mar Caribe.

## Fórmula / Expresión matemática

SSTA(x,y,t) = SST_obs(x,y,t) − SST_clim(x,y,doy)

## Variables de la fórmula

SST_obs: temperatura superficial del mar observada multi-sensor (°C); SST_clim: climatología histórica para ese día del año (°C).

## Metodología de procesamiento

1) Consumo en línea del servicio oficial de teselas WMTS de NASA GIBS correspondiente al producto GHRSST Level 4 MUR Global Sea Surface Temperature Anomalies (fusión satelital multi-sensor VIIRS, AMSR2, Sentinel-3 SLSTR y boyas in situ). 2) Despliegue directo en proyección Web-Mercator (EPSG:3857) preservando su resolución oceánica nativa de 1 km (0.01°) sin remuestreo ni recorte continental. 3) Integración en el visor de Climatología Forestal como capa de contexto sinóptico global para seguimiento de fases El Niño / La Niña (región Niño 3.4) y anomalías del Mar Caribe.

## Uso forestal y umbrales

Anomalías sostenidas ≥ +0.5 °C en el Pacífico Ecuatorial (región Niño 3.4) se asocian a condiciones El Niño (tendencia a canículas severas y mayor riesgo de incendios en Guatemala); ≤ −0.5 °C a La Niña (mayor lluvia y riesgo de deslizamientos).

## Limitaciones técnicas

Capa exclusivamente oceánica (sin valores sobre continente); es un servicio de visualización WMTS, no un GeoTIFF recortado a Guatemala.

## Cita sugerida

> JPL MUR MEaSUREs Project / NOAA GHRSST. (2026). GHRSST Level 4 MUR Global Foundation Sea Surface Temperature Anomalies [Servicio WMTS 1 km, vía NASA GIBS]. Visualizado en la Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala, Instituto Nacional de Bosques (INAB).
