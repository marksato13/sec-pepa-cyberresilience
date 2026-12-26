# scripts/

Código del pipeline. `setup.sh` y `app.py` copian esta carpeta a `~/bigdata/scripts`, así que los nombres de archivo no se cambian.

| Script | Qué hace |
|---|---|
| [pipeline_linux.py](pipeline_linux.py) | Ingesta de los CSV de `tablas/`, transformación, unión y salida en Parquet |
| [dashboard.py](dashboard.py) | Dashboard Streamlit |
| [event_generator.py](event_generator.py) | Simulador de eventos en vivo para el modo demo |
| [ml_v2.py](ml_v2.py) | Pipeline de aprendizaje automático (RandomForest, DecisionTree y MLP) |
| [parsers/normalizer_template.py](parsers/normalizer_template.py) | Plantilla para convertir logs reales al esquema de eventos en vivo |
