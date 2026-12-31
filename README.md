# Mercadillos y Mercados de Abastos de España — Dataset Abierto (2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25837916.svg)](https://doi.org/10.5281/zenodo.25837916)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Directorio interactivo](https://img.shields.io/badge/Mapa_en_vivo-mercadillohoy.com-1b4332)](https://mercadillohoy.com/)

Dataset abierto, geocodificado y auditado de **4.800 mercadillos semanales, mercados municipales de abastos, ferias temporales y rastros de España**, cubriendo las **19 comunidades y ciudades autónomas** y las **52 provincias**, compilado a partir de portales oficiales de datos abiertos municipales y autonómicos.

- **Mapa interactivo y buscador:** [https://mercadillohoy.com/](https://mercadillohoy.com/)
- **Explorar España por CCAA y provincia:** [https://mercadillohoy.com/espana/](https://mercadillohoy.com/espana/)
- **Abiertos hoy en España:** [https://mercadillohoy.com/espana/hoy/](https://mercadillohoy.com/espana/hoy/)
- **Mercados municipales de abastos:** [https://mercadillohoy.com/espana/mercados-municipales/](https://mercadillohoy.com/espana/mercados-municipales/)
- **Guía de Madrid (datos abiertos Ayuntamiento de Madrid):** [https://mercadillohoy.com/guia-madrid/](https://mercadillohoy.com/guia-madrid/)
- **Zenodo Archival DOI:** [https://doi.org/10.5281/zenodo.25837916](https://doi.org/10.5281/zenodo.25837916)
- **Kaggle Dataset:** [https://www.kaggle.com/datasets/nexoshape/spain-street-and-municipal-markets-2026](https://www.kaggle.com/datasets/nexoshape/spain-street-and-municipal-markets-2026)
- **Hugging Face Dataset:** [https://huggingface.co/datasets/film3dmaker/espana-mercadillos-open-data](https://huggingface.co/datasets/film3dmaker/espana-mercadillos-open-data)

> **English summary:** Open, geocoded dataset of **4,800 street markets, municipal food markets, seasonal fairs, and flea markets across Spain** (all 19 autonomous communities & 52 provinces), compiled from official regional and municipal open-data portals under CC BY 4.0. Live directory: [mercadillohoy.com](https://mercadillohoy.com/).

---

## Cifras del corte (`v2026.12.29`)

| Métrica | Valor |
|---|---:|
| Registros publicables geocodificados | **4.800** |
| Comunidades y ciudades autónomas | **19 / 19** |
| Provincias | **52 / 52** |
| Mercadillos callejeros (`mercadillo_callejero`) | **3.089** |
| Mercados municipales de abastos (`mercado_municipal`) | **931** |
| Ferias temporales (`feria_temporal`) | **756** |
| Rastros de segunda mano (`rastro_segunda_mano`) | **24** |
| Registros con horario semanal estructurado | **1.677** |

---

## Archivos incluidos

| Archivo | Formato | Descripción |
|---|---|---|
| `data/espana-mercadillos.csv` | CSV (UTF-8) | Tabla plana con los 4.800 mercados/mercadillos, coordenadas WGS84, provincia, CCAA, días, horario, fuente oficial y enlace al directorio. |
| `data/espana-mercadillos.geojson` | GeoJSON (RFC 7946) | `FeatureCollection` de puntos listo para QGIS, MapLibre GL, Leaflet, PostGIS o GeoPandas. |
| `data/resumen.json` | JSON | Totales por CCAA y categoría más hashes SHA-256 de verificación. |
| `datapackage.json` | Frictionless Data | Descriptor estándar compatible con Zenodo, CKAN, `datos.gob.es` y Kaggle. |
| `CITATION.cff` | CFF 1.2.0 | Metadatos de citación estándar. |

---

## Esquema (`espana-mercadillos.csv`)

| Columna | Tipo | Descripción |
|---|---|---|
| `id`, `slug` | string | Identificador y slug canónico en `mercadillohoy.com`. |
| `nombre_oficial` | string | Denominación oficial o más reconocida del mercado/mercadillo. |
| `categoria` | enum | `mercadillo_callejero`, `mercado_municipal`, `feria_temporal`, `rastro_segunda_mano`. |
| `tipo`, `tags_producto` | string | Etiquetas temáticas y de producto separadas por `;`. |
| `municipio`, `provincia`, `ccaa`, `calle_plaza`, `cp` | string | Ubicación administrativa y dirección postal. |
| `lat`, `lng`, `coord_precision` | number/string | Coordenadas WGS84 y nivel de precisión espacial. |
| `estado`, `confianza`, `confianza_fecha` | string | Estado operativo, grado de verificación y fecha de corte. |
| `puestos_aprox`, `techado` | int/bool | Número aproximado de puestos y si es recinto cubierto. |
| `dias`, `horario_resumen`, `horario_regla`, `periodicidad` | string | Días de apertura, resumen legible y regla/periodicidad declarada. |
| `fuente_nombre`, `fuente_url`, `fuente_tipo` | string | Procedencia oficial por registro (portales autonómicos y municipales). |
| `url_directorio` | string | Enlace a la ficha pública en `mercadillohoy.com`. |

---

## Ejemplos rápidos

### DuckDB (SQL sobre CSV)
```sql
SELECT ccaa,
       COUNT(*) AS total,
       SUM(CASE WHEN categoria = 'mercado_municipal' THEN 1 ELSE 0 END) AS abastos
FROM read_csv_auto('data/espana-mercadillos.csv')
GROUP BY ccaa
ORDER BY total DESC;
```

### Python (`pandas`)
```python
import pandas as pd

df = pd.read_csv("data/espana-mercadillos.csv")
madrid = df[df["provincia"] == "Madrid"]
print(f"Registros en Madrid: {len(madrid)}")
print(madrid[["nombre_oficial", "municipio", "dias", "url_directorio"]].head(10))
```

---

## Fuentes oficiales reutilizadas

Cada registro preserva su origen exacto en `fuente_nombre` y `fuente_url`, incluyendo conjuntos de datos públicos de:
- **Ayuntamiento de Madrid — Portal de Datos Abiertos** (`datos.madrid.es`, licencia CC BY 4.0)
- **Generalitat de Catalunya — Dades Obertes** (`analisi.transparenciacatalunya.cat`)
- **Junta de Andalucía, Comunidad Valenciana, Galicia, Castilla y León, Aragón, Navarra, Euskadi, Canarias, Baleares, La Rioja, Extremadura, Asturias, Cantabria, Murcia, Castilla-La Mancha, Ceuta y Melilla** (censos y portales oficiales citados ficha a ficha).

---

## Licencia y atribución

Compilación publicada bajo **Creative Commons Atribución 4.0 Internacional (CC BY 4.0)**. Ver [LICENSE](LICENSE).

- **Reutilización de datos públicos (Ley 37/2007 — RISP):** cada registro preserva la fuente oficial en `fuente_nombre` y `fuente_url`. Las modificaciones de NexoShape se limitan a normalización de esquema, validación de coordenadas y estandarización de horarios, sin desnaturalizar el sentido de la información original.
- **Aislamiento ODbL y no respaldo:** este dataset no contiene registros de OpenStreetMap (`ODbL`) ni implica respaldo, patrocinio o afiliación con ninguna administración pública citada.

Si reutilizas este dataset en investigación, periodismo de datos o aplicaciones cívicas, cita:

> NexoShape (2026). *MercadilloHoy — Dataset abierto de mercadillos y mercados de abastos de España (v1.0.0)*. Zenodo. https://doi.org/10.5281/zenodo.25837916 · Directorio interactivo: https://mercadillohoy.com/

Correcciones o altas de mercados: [https://mercadillohoy.com/contacto/](https://mercadillohoy.com/contacto/).
