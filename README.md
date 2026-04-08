# ⚙️ Pipeline Automático de Procesamiento Satelital

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Google Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-4285F4?style=flat&logo=google&logoColor=white)
![Folium](https://img.shields.io/badge/Folium-77B829?style=flat&logo=python&logoColor=white)

## 📋 Descripción
Pipeline automático que descarga, procesa y genera reportes de 
imágenes satelitales Sentinel-2 para cualquier región del mundo, 
sin intervención manual.

## ⚡ ¿Qué hace?
1. Descarga imágenes Sentinel-2 filtradas por nubosidad
2. Calcula NDVI, NDWI y NBR automáticamente
3. Genera mapas PNG de cada índice
4. Produce un dashboard estadístico completo
5. Genera reporte HTML profesional listo para presentar

## 🎯 Resultados — Huila, Colombia (Ene–Jun 2024)
| Índice | Valor | Interpretación |
|---|---|---|
| NDVI | ~0.55 | Vegetación moderada-densa |
| NDWI | ~-0.15 | Humedad moderada |
| NBR  | ~0.40  | Sin áreas quemadas |

## 🔧 Uso — Solo cambia CONFIG
```python
CONFIG = {
    'nombre_region'  : 'Tu Región',
    'coordenadas'    : [lon_min, lat_min, lon_max, lat_max],
    'fecha_inicio'   : '2024-01-01',
    'fecha_fin'      : '2024-06-30',
    'max_nubes'      : 15,
}
ejecutar_pipeline(CONFIG)
```

## 🛠️ Herramientas
- Python 3.10
- Google Earth Engine
- Geemap · Folium · Matplotlib · Pandas

## 📊 Salidas generadas
