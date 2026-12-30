# AstrOnium — Metodología Científica, Procesamiento y Metadatos (SIG-INAB)

Repositorio público de referencia metodológica de la **Plataforma AstrOnium — Sistema de Monitoreo Climático Forestal de Guatemala**, desarrollado por la **Coordinación de Sistemas de Información Geográfica (SIG-INAB)** del Instituto Nacional de Bosques (INAB).

> **Nota de alcance y seguridad:** Este repositorio publica únicamente los scripts científicos de procesamiento, calibración y validación, junto con las **34 fichas de metadatos ISO 19115 en Markdown** y métricas agregadas de validación. No incluye credenciales, flujos internos de infraestructura, información personal (PII) ni registros privados de estaciones meteorológicas de terceros. Las direcciones institucionales internas se reemplazaron por marcadores genéricos (`<ARCGIS_ENTERPRISE_HOST>`).

## Estructura del repositorio

```
AstrOnium-Metodologia/
├── scripts/
│   ├── update_daily_monitoring.py            # Monitoreo diario (ECMWF IFS, CHIRPS v3.0, ERA5-Land, CAMS, DEM)
│   ├── update_monthly_climatology.py         # Climatología mensual OMM-1203, FAO-56, BHC, Gaussen, De Martonne, SPI/SPEI
│   ├── update_insivumeh_susceptibilidad.py   # Susceptibilidad quincenal WRF INSIVUMEH 250 m (incendios, sequía, heladas, deslizamientos)
│   └── validate_layers_accuracy.py           # Validación estadística espacial (R², RMSE, MAE, PBIAS, NSE)
├── metadatos/
│   ├── README.md                             # Índice de las 34 capas
│   ├── layer_docs.json                       # Catálogo estructurado ISO 19115 (JSON)
│   └── 01_*.md ... 34_*.md                   # Fichas técnicas individuales en Markdown
├── validacion/
│   ├── validacion_monitoreo_diario.json      # Métricas agregadas de precisión (diario)
│   └── resumen_climatologia_omm.json         # Resumen climatológico OMM
├── requirements.txt
├── LICENSE
└── README.md
```

## Instalación rápida

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Variables de entorno opcionales

Los scripts leen credenciales únicamente desde variables de entorno (nunca están escritas en el código):

- `CDSAPI_KEY`: acceso opcional a Copernicus CDS (ERA5-Land).
- `CDSE_ACCESS_KEY` / `CDSE_SECRET_KEY`: acceso opcional a Copernicus Data Space (Sentinel-3 OLCI).
- `OWNCLOUD_CONFIG` / `OWNCLOUD_CLIMA_CONFIG`: sincronización institucional opcional.
- `ARCGIS_PORTAL_USER` / `ARCGIS_PORTAL_PASSWORD`: actualización opcional sobre `https://<ARCGIS_ENTERPRISE_HOST>/portal`.

## Cita sugerida

> Instituto Nacional de Bosques (INAB) — Coordinación de Sistemas de Información Geográfica (SIG-INAB). (2026). *AstrOnium — Metodología científica, scripts de calibración climática y catálogo ISO 19115 para el monitoreo climático forestal de Guatemala*. GitHub: https://github.com/sig-inab/AstrOnium-Metodologia
