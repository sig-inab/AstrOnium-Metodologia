<p align="center">
  <img src="./assets/banner.jpg" alt="AstrOnium — Monitoreo Climático Forestal - INAB" width="100%">
</p>

<h1 align="center">AstrOnium · Sistema de Monitoreo Climático Forestal</h1>

<p align="center">
  <strong>Coordinación de Sistemas de Información Geográfica (SIG-INAB)</strong><br>
  <em>Instituto Nacional de Bosques de Guatemala · Metodología Científica, Procesamiento y Metadatos</em>
</p>

<p align="center">
  <a href="https://inab.gob.gt/" target="_blank">
    <img src="https://img.shields.io/badge/Portal_Oficial-INAB_Guatemala-15803d?style=for-the-badge&logo=tree&logoColor=white" alt="Portal Oficial INAB">
  </a>
  <a href="https://sig.inab.gob.gt/" target="_blank">
    <img src="https://img.shields.io/badge/Geoportal_SIG-sig.inab.gob.gt-059669?style=for-the-badge&logo=esri&logoColor=white" alt="Geoportal SIG INAB">
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/Licencia-MIT_%2B_CC--BY_4.0-f59e0b?style=for-the-badge" alt="Licencia">
  </a>
</p>

<p align="center">
  <a href="https://www.python.org/" target="_blank"><img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"></a>
  <a href="https://maplibre.org/" target="_blank"><img src="https://img.shields.io/badge/MapLibre_GL_JS-5_WebGL-396CB2?style=flat-square" alt="MapLibre GL JS"></a>
  <a href="https://protomaps.com/docs/pmtiles" target="_blank"><img src="https://img.shields.io/badge/PMTiles-Vectores_Cloud--Native-0284C7?style=flat-square" alt="PMTiles"></a>
  <a href="https://www.cogeo.org/" target="_blank"><img src="https://img.shields.io/badge/COG-GeoTIFF_250m_GTM-15803d?style=flat-square" alt="Cloud-Optimized GeoTIFF"></a>
  <a href="https://developers.cloudflare.com/r2/" target="_blank"><img src="https://img.shields.io/badge/Cloudflare-R2_%26_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare R2 & Workers"></a>
  <a href="https://rasterio.readthedocs.io/" target="_blank"><img src="https://img.shields.io/badge/Rasterio_%26_SciPy-Geoespacial-48762B?style=flat-square" alt="Rasterio y SciPy"></a>
  <a href="./metadatos/README.md"><img src="https://img.shields.io/badge/Metadatos-ISO_19115_(34_Capas)-6366f1?style=flat-square" alt="ISO 19115"></a>
</p>

---

## Red de Cooperación y Proveedores de Datos

El sistema consolida observaciones meteorológicas terrestres en tiempo real, modelos climáticos regionales y globales, y sensores remotos orbitales, integrando las siguientes instituciones y fuentes científicas (100% *open source*, sin cuotas de Google Earth Engine):

### 🇬🇹 Instituciones Estatales y Redes Nacionales
<table align="center" width="100%">
  <tr>
    <td align="center" width="33%" valign="top">
      <a href="https://inab.gob.gt/" target="_blank">
        <img src="./assets/logos/inab.png" height="65" alt="Instituto Nacional de Bosques (INAB)"><br><br>
        <strong>Instituto Nacional de Bosques (INAB)</strong><br>
        <sub>Portal Institucional Oficial y Capas Forestales</sub>
      </a>
    </td>
    <td align="center" width="33%" valign="top">
      <a href="https://insivumeh.gob.gt/" target="_blank">
        <img src="./assets/logos/insivumeh.png" height="65" alt="INSIVUMEH"><br><br>
        <strong>INSIVUMEH</strong><br>
        <sub>WRF 4 km, Saturación de Suelo ASMU/ASML y Mareas</sub>
      </a>
    </td>
    <td align="center" width="33%" valign="top">
      <a href="https://meteorologia.anacafe.org/" target="_blank">
        <img src="./assets/logos/anacafe.svg" height="65" alt="ANACAFE"><br><br>
        <strong>ANACAFE</strong><br>
        <sub>Red Meteorológica de Alta Densidad Agroclimática</sub>
      </a>
    </td>
  </tr>
</table>

<sub>*En los procesos internos de calibración física y validación estadística (LOOCV) también se integran observaciones depuradas bajo estándar OMM-488 de la red privada REDMET del **Instituto Privado de Investigación sobre Cambio Climático (ICC)**; por políticas de confidencialidad, sus registros individuales no se publican en este repositorio.*</sub>

### 🌐 Proveedores Globales de Datos Satelitales y Modelación Atmosférica
<table align="center" width="100%">
  <tr>
    <td align="center" width="25%" valign="top">
      <a href="https://www.ecmwf.int/" target="_blank">
        <img src="./assets/logos/ecmwf.svg" height="42" alt="ECMWF"><br><br>
        <strong>ECMWF</strong><br>
        <sub>IFS Open Data (0–72 h) y Reanálisis ERA5-Land</sub>
      </a>
    </td>
    <td align="center" width="25%" valign="top">
      <a href="https://www.noaa.gov/" target="_blank">
        <img src="./assets/logos/noaa.png" height="48" alt="NOAA"><br><br>
        <strong>NOAA / NASA</strong><br>
        <sub>GHRSST MUR (SSTA), NASA POWER y Ciclones NHC</sub>
      </a>
    </td>
    <td align="center" width="25%" valign="top">
      <a href="https://www.chc.ucsb.edu/data/chirps" target="_blank">
        <img src="./assets/logos/chirps.png" height="42" alt="CHIRPS UCSB"><br><br>
        <strong>CHIRPS / UCSB</strong><br>
        <sub>Precipitación Diaria y Climatológica v3.0 (~5 km)</sub>
      </a>
    </td>
    <td align="center" width="25%" valign="top">
      <a href="https://sentinels.copernicus.eu/" target="_blank">
        <img src="./assets/logos/copernicus.svg" height="42" alt="Copernicus"><br><br>
        <strong>Copernicus</strong><br>
        <sub>Sentinel-3 OLCI (NDVI) y CAMS (PM2.5)</sub>
      </a>
    </td>
  </tr>
</table>

---

## Acerca del Sistema

**AstrOnium — Sistema de Monitoreo Climático Forestal** es una plataforma desarrollada por la **Coordinación de Sistemas de Información Geográfica (SIG-INAB)** para el seguimiento continuo, calibrado y reproducible de variables meteorológicas, climatológicas y de susceptibilidad forestal sobre la cobertura boscosa de Guatemala, armonizadas en una malla nacional de **250 m** (proyección oficial **GTM IGN**).

Inspirado en estándares internacionales como el [C3S Atlas de Copernicus/ECMWF](https://atlas.climate.copernicus.eu) y las guías de la **OMM (WMO-No. 1203 / 1090 / 488)**, el sistema aplica principios **FAIR** (*Findability, Accessibility, Interoperability, and Reusability*) y alimenta los visores integrados en **ArcGIS Experience Builder** sin sobrecargar la infraestructura institucional:

* **Gestión del Riesgo y Susceptibilidad Quincenal (WRF INSIVUMEH 250 m)**: Evaluación de incendios forestales (adaptación SPPIF CONAFOR), sequía (CDI-WRF + SPEI-3), deslizamientos en zonas forestales, heladas e índice integrado multi-amenaza (IAF).
* **Seguimiento de Incentivos (PINPEP / PROBOSQUE / PINFOR) y Obligaciones de Repoblación**: Análisis territorial de exposición climática en las 343 unidades Municipio × Subregión INAB y regiones REDD+, protegiendo estrictamente datos personales (PII).
* **Climatología Operativa y Monitoreo Diario**: Balance hídrico climático FAO-56 Penman-Monteith, índices de Gaussen, De Martonne, CDD, SPI/SPEI, anomalía térmica terrestre (LST), calidad del aire (PM2.5 calibrado con DEM) y pronóstico puntual a 72 h y 7 días.

> **Nota sobre este repositorio público:** `AstrOnium-Metodologia` publica únicamente los **4 scripts científicos de procesamiento, calibración y validación**, las **34 fichas de metadatos ISO 19115 en Markdown/JSON** y las métricas agregadas de validación. Los flujos internos de infraestructura, credenciales, cosecha privada de estaciones y el frontend desplegado operan desde el repositorio institucional privado `AstrOnium-Core`. Las URLs internas se sustituyen por marcadores genéricos (`<ARCGIS_ENTERPRISE_HOST>`).

---

## Estructura del Repositorio

| Directorio / Archivo | Descripción |
| :------------------- | :---------- |
| [`scripts/`](./scripts) | Scripts científicos de procesamiento, calibración topoclimática y validación estadística:<br>• `update_daily_monitoring.py` — Monitoreo diario (ECMWF IFS, CHIRPS v3.0, ERA5-Land, CAMS, Sentinel-3)<br>• `update_monthly_climatology.py` — Climatología mensual OMM-1203, FAO-56, BHC, Gaussen, De Martonne, CDD y SPI/SPEI<br>• `update_insivumeh_susceptibilidad.py` — Susceptibilidad quincenal WRF INSIVUMEH 250 m (Diagnóstico y Perspectiva 15 días)<br>• `validate_layers_accuracy.py` — Validación estadística espacial (`R²`, `RMSE`, `MAE`, `PBIAS`, `NSE`) |
| [`metadatos/`](./metadatos) | Catálogo completo de **34 fichas técnicas bajo estándar ISO 19115** en formato Markdown liviano (`01_*.md` … `34_*.md`), índice [`README.md`](./metadatos/README.md) y archivo estructurado [`layer_docs.json`](./metadatos/layer_docs.json). |
| [`validacion/`](./validacion) | Métricas agregadas de precisión y resumen climatológico (`validacion_monitoreo_diario.json`, `resumen_climatologia_omm.json`), sin datos individuales de estaciones privadas. |
| [`assets/`](./assets) | Imagen de cabecera (`banner.jpg`) y logotipos institucionales de proveedores públicos (`logos/`). |
| [`requirements.txt`](./requirements.txt) | Dependencias científicas en Python para reproducir los cálculos localmente. |
| [`LICENSE`](./LICENSE) | Licencia MIT para código fuente y CC-BY 4.0 para documentación y fichas de metadatos. |

---

## Flujo de Procesamiento Automatizado

La operación completa del sistema se ejecuta de forma autónoma mediante **GitHub Actions** sobre infraestructura *cloud-native* (el procesamiento, las credenciales y los visores residen en el repositorio privado, y únicamente se publican artefactos optimizados hacia la nube y respaldo institucional):

```mermaid
flowchart LR
    subgraph Fuentes["📡 Fuentes Climáticas y Terrestres"]
        OPEN["ECMWF IFS · CHIRPS v3.0<br/>ERA5-Land · CAMS · Sentinel-3<br/>NASA POWER · GHRSST MUR"]
        WRF["INSIVUMEH WRF 4 km<br/>ASMU / ASML (ownCloud)"]
        EST["Redes de Estaciones<br/>ANACAFE + ICC (QC OMM-488)"]
        ARC["ArcGIS Enterprise<br/>(Capas INAB · 1 vez/mes)"]
    end

    subgraph CI["⚙️ Automatización (GitHub Actions)"]
        H_ANA["Cosecha ANACAFE<br/>(06:15 UTC diario)"]
        H_ICC["Cosecha ICC Privada<br/>(08:30 UTC diario)"]
        DAILY["Monitoreo Diario<br/>(09:00 & 21:00 UTC)"]
        CLIM["Climatología Mensual<br/>(10:30 UTC · días 3 y 18)"]
        SUSC["Susceptibilidad WRF<br/>(11:00 UTC · días 1 y 16)"]
        PMT["Sincronización PMTiles<br/>(08:00 UTC · días 28–31)"]
    end

    subgraph Salida["☁️ Distribución & Respaldo"]
        R2["Cloudflare R2<br/>(COG 250 m · PNG/_u16 · PMTiles · .zip ISO 19115)"]
        OC["ownCloud Institucional<br/>(CSVs · GTM 250 m · Gráficos · PDFs)"]
        WEB["Cloudflare Workers<br/>(MapLibre GL JS 5 · WebGL)"]
        EXB["ArcGIS Experience Builder<br/>(sig.inab.gob.gt · frame-ancestors)"]
    end

    EST --> H_ANA --> DAILY
    EST --> H_ICC --> DAILY
    OPEN --> DAILY --> R2
    OPEN --> CLIM --> R2
    WRF --> SUSC --> R2
    ARC --> PMT --> R2
    DAILY --> OC
    CLIM --> OC
    SUSC --> OC
    R2 --> WEB --> EXB
```

1. **Cosecha y Control de Calidad de Estaciones (diaria)**: Se recopilan observaciones de las redes ANACAFE (`06:15 UTC`) e ICC privado (`08:30 UTC`), depuradas bajo estándar **OMM-488 / OMM-1203** en dos niveles (errores físicos de sensor y consistencia espacial) sin perder eventos extremos reales.
2. **Monitoreo Diario 250 m (`09:00` y `21:00 UTC`)**: `update_daily_monitoring.py` integra ECMWF IFS (`Hoy`, `+24h`, `+48h`, `+72h`), CHIRPS v3.0, ERA5-Land, CAMS (PM2.5) y Sentinel-3 OLCI (NDVI), aplica corrección adiabática/orográfica con el DEM 20 m (IGN) y calibración residual con estaciones.
3. **Climatología Forestal Mensual (`10:30 UTC`, días 3 y 18)**: `update_monthly_climatology.py` calcula normales OMM (1991–2020), ET₀ Penman-Monteith FAO-56, balance hídrico, Gaussen, De Martonne, días secos consecutivos (CDD), SPI/SPEI y anomalía térmica terrestre (LST).
4. **Susceptibilidad Quincenal WRF (`11:00 UTC`, días 1 y 16)**: `update_insivumeh_susceptibilidad.py` procesa las salidas WRF de 15 días de diagnóstico y 15 de perspectiva, calibra lluvia mediante Regresión-Kriging adaptativa y genera los índices de susceptibilidad, tablas estadísticas, gráficos en alta resolución (300 DPI), mapas limpios y boletín/informes PDF en ownCloud.
5. **Distribución Cloud-Native sin carga al servidor institucional**: Los rasters se publican como **Cloud-Optimized GeoTIFF (COG)** y paquetes `.zip` (COG + ficha ISO 19115 en PDF), y las capas vectoriales INAB (sin PII) se empaquetan mensualmente como **PMTiles** en **Cloudflare R2**. Los visores en **MapLibre GL JS 5** se sirven desde **Cloudflare Workers** protegidos con `CSP frame-ancestors` para integrarse únicamente en **ArcGIS Experience Builder**.

---

## Librerías y Tecnologías Utilizadas

| Librería / Tecnología | Descripción |
| :-------------------- | :---------- |
| [**NumPy / SciPy / Shapely**](https://scipy.org/) | Cálculo matricial, interpolación espacial, Regresión-Kriging, disuelto geométrico y estadística climática. |
| [**Rasterio & COG**](https://rasterio.readthedocs.io/) | Lectura/escritura geoespacial, reproyección WGS84 ↔ GTM (IGN) y generación de Cloud-Optimized GeoTIFFs (`512×512` + pirámides). |
| [**climate-indices**](https://climate-indices.readthedocs.io/) | Cálculo estandarizado de índices de sequía **SPI** y **SPEI** (3, 6 y 12 meses) según directrices OMM. |
| [**Requests**](https://requests.readthedocs.io/) | Ingesta HTTP concurrente de datos meteorológicos globales, APIs de estaciones y servicios REST. |
| [**MapLibre GL JS 5**](https://maplibre.org/) | Motor WebGL en GPU para visualización fluida de rasters, vectores PMTiles y controles responsivos en los visores operativos. |
| [**PMTiles**](https://protomaps.com/docs/pmtiles) | Formato único de teselas vectoriales servidas por rangos HTTP desde Cloudflare R2 (cero consultas directas al servidor ArcGIS Enterprise). |
| [**Cloudflare R2 & Workers**](https://developers.cloudflare.com/) | Almacenamiento de objetos compatible con S3 (sin cargos por egreso) y despliegue estático de alta concurrencia desde repositorio privado. |
| [**Playwright & Matplotlib**](https://playwright.dev/python/) | Generación automatizada de fichas ISO 19115 en PDF, boletín quincenal y gráficos científicos de alta resolución (300 DPI). |

---

## Requisitos y Configuración Local

Para explorar o reproducir los scripts científicos de procesamiento en un entorno local:

```bash
# 1. Clonar el repositorio
git clone https://github.com/sig-inab/AstrOnium-Metodologia.git
cd AstrOnium-Metodologia

# 2. Crear y activar entorno virtual
python3 -m venv .venv
source .venv/bin/activate

# 3. Instalar dependencias científicas
pip install -r requirements.txt

# 4. Variables de entorno opcionales (nunca incluidas en el código)
export CDSAPI_KEY="<TU_API_KEY_COPERNICUS_CDS>"
export CDSE_ACCESS_KEY="<TU_ACCESS_KEY_CDSE>"
export CDSE_SECRET_KEY="<TU_SECRET_KEY_CDSE>"
export OWNCLOUD_CONFIG="<JSON_WEBDAV_INSTITUCIONAL>"
export OWNCLOUD_CLIMA_CONFIG="<JSON_WEBDAV_CLIMA>"
export ARCGIS_PORTAL_USER="<USUARIO_PORTAL>"
export ARCGIS_PORTAL_PASSWORD="<CLAVE_PORTAL>"

# 5. Ejecutar los módulos de procesamiento o validación
python scripts/update_daily_monitoring.py
python scripts/update_monthly_climatology.py
python scripts/update_insivumeh_susceptibilidad.py --max-days 15
python scripts/validate_layers_accuracy.py
```

---


## Créditos y Administración Institucional

* **Institución Responsable**: [Instituto Nacional de Bosques (INAB)](https://inab.gob.gt/), Guatemala.
* **Unidad Técnica**: Coordinación de Sistemas de Información Geográfica (SIG-INAB).
* **Geoportal Oficial**: [sig.inab.gob.gt](https://sig.inab.gob.gt/)

## Licencia

Este proyecto se distribuye bajo la licencia **MIT** para código [consulta el archivo [LICENSE](./LICENSE) para más detalles] + CC-BY 4.0 para metadatos y README.md en español con atribución a la Coordinación de Sistemas de Información Geográfica (SIG-INAB). Las capas de datos climáticos provienen de sus respectivas entidades emisoras y se rigen por las políticas de datos abiertos de cada proveedor.


## Cita sugerida

> Instituto Nacional de Bosques (INAB) — Coordinación de Sistemas de Información Geográfica (SIG-INAB). (2026). *AstrOnium — Metodología científica, scripts de calibración climática y catálogo ISO 19115 para el monitoreo climático forestal de Guatemala*. GitHub: https://github.com/sig-inab/AstrOnium-Metodologia
