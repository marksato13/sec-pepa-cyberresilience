# tablas/

Los tres CSV que procesa `scripts/pipeline_linux.py`. `setup.sh` y `app.py` los copian a `~/bigdata/tablas`, así que los nombres no se cambian.

| Archivo | Filas | Qué contiene |
|---|---:|---|
| `T1_global_threats.csv` | 3 000 | Amenazas por país, año, tipo de ataque e industria |
| `T2_ai_ml_events.csv` | 20 000 | Eventos con IP de origen y destino, tipo, severidad y respuesta |
| `T3_synthesized.csv` | 100 000 | Ataques sintetizados con sistema objetivo, resultado, duración y mitigación |

PENDIENTE: anotar el origen y la licencia de cada archivo.
