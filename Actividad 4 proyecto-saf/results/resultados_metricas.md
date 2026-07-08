# RESULTADOS EXPERIMENTALES Y EVALUACIÓN DE LATENCIA

A continuación se presenta la tabla comparativa final con las métricas de rendimiento y la latencia promedio por muestra obtenidas tras evaluar los tres modelos de lenguaje en un entorno acelerado por GPU (Tesla T4).

## Tabla Comparativa Final

| Modelo | Accuracy | Precision | Recall | F1-Score | Latencia Promedio |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **DistilBERT (Ligero)** | 60.0% | 100.0% | 33.3% | 50.0% | **5.05 ms** |
| **BERT (Clásico)** | 40.0% | 0.0% | 0.0% | 0.0% | 9.02 ms |
| **RoBERTa (Optimizado)** | 40.0% | 0.0% | 0.0% | 0.0% | 8.89 ms |

## Notas de Rendimiento
* **Entorno de ejecución:** CUDA (NVIDIA Tesla T4).
* **Observación clave:** DistilBERT no solo demostró una precisión superior en este dataset inicial, sino que redujo el tiempo de procesamiento (latencia) prácticamente a la mitad en comparación con las arquitecturas base de BERT y RoBERTa.