# Proyecto de Evaluación de Modelos - Clasificación de Síndrome Antifosfolípido (SAF)

Este proyecto implementa un pipeline de inferencia utilizando la biblioteca Transformers de Hugging Face para evaluar y comparar el rendimiento de tres arquitecturas de Modelos de Lenguaje (LLMs) en la clasificación de notas médicas relacionadas con el Síndrome Antifosfolípido.

## Estructura del Repositorio
* `tarea.ipynb`: Cuaderno de Google Colab con la ejecución y experimentación en GPU.
* `tarea.py`: Script ejecutable de Python con el pipeline de inferencia.
* `requirements.txt`: Archivo de dependencias del proyecto.
* `README.md`: Documentación técnica y justificación del prototipo.

## Modelos Evaluados
1. **DistilBERT**: `distilbert-base-uncased-finetuned-sst-2-english`
2. **BERT**: `textattack/bert-base-uncased-SST-2`
3. **RoBERTa**: `roberta-base-openai-detector`

## Justificación Técnica del Prototipo Seleccionado
Tras evaluar los modelos en un entorno acelerado por GPU (Tesla T4), **DistilBERT** fue seleccionado como el prototipo más adecuado. Obtuvo un **Accuracy del 60.0%** y una **Precision del 100.0%**, demostrando ser el único modelo capaz de identificar correctamente métricas de riesgo (como anticuerpos anticardiolipina) sin presentar el sesgo de clasificación total hacia falsos negativos que mostraron BERT y RoBERTa en sus estados base.