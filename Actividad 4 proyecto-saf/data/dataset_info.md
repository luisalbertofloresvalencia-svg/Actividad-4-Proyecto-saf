# DOCUMENTACIÓN DEL DATASET: REGISTROS CLÍNICOS SINTÉTICOS PARA EL SÍNDROME ANTIFOSFOLÍPIDO (SAF)

## 1. Origen y Justificación del Dataset
Para la evaluación de este prototipo de Procesamiento de Lenguaje Natural (NLP), se diseñó y estructuró un conjunto de datos clínico sintético local. Esta decisión se tomó debido a las restricciones de privacidad asociadas con los datos de salud reales (regulaciones HIPAA/GDPR) y para garantizar un entorno controlado e inmune a fallos de conectividad de red con repositorios externos durante la fase de pruebas. 

El dataset simula notas médicas de evolución y reportes de laboratorio enfocados críticamente en los criterios diagnósticos internacionales del Síndrome Antifosfolípido (SAF).

## 2. Estructura del Dataset y Descripción de Campos
El conjunto de datos se compone de un objeto `Dataset` estructurado mediante la librería `datasets` de Hugging Face, el cual cuenta con las siguientes características:

*   **Número de filas:** 5 muestras de validación cualitativa.
*   **Campos disponibles:**
    *   `text` (String): Nota médica o reporte de laboratorio en texto plano que detalla el estado actual del paciente, sintomatología, antecedentes de eventos vasculares o hallazgos inmunológicos.
    *   `label` (Integer): Variable objetivo binaria que define la clasificación de riesgo.
        *   `1`: Indica sospecha alta o caso confirmado de riesgo por SAF (Presencia de anticuerpos específicos o eventos trombóticos recurrentes).
        *   `0`: Indica paciente control, sano o con sintomatología general no relacionada con afecciones autoinmunes ni SAF.

### Diccionario de Datos de las Muestras

| ID | Texto Completo (`text`) | Etiqueta Real (`label`) | Justificación Clínica del Caso |
| :--- | :--- | :---: | :--- |
| 1 | Patient shows high levels of anticardiolipin antibodies and recurrent thrombosis. | 1 | Riesgo Alto: Cumple simultáneamente con un criterio clínico (trombosis) y uno de laboratorio (anticardiolipin). |
| 2 | Routine checkup. Blood pressure normal, no history of blood clots or autoimmune markers. | 0 | Control/Sano: Ausencia explícita de marcadores o antecedentes de riesgo. |
| 3 | Laboratory results confirm positive anti-beta2-glycoprotein I antibodies with livedo reticularis. | 1 | Riesgo Alto: Confirmación de anticuerpo específico y manifestación cutánea asociada. |
| 4 | The patient complains of mild headaches, normal platelet count, no signs of antiphospholipid syndrome. | 0 | Control/Sano: Síntomas inespecíficos con descarte explícito de la condición por el médico. |
| 5 | Pregnancy complications associated with persistent lupus anticoagulant presence. | 1 | Riesgo Alto: Cumple con el criterio de morbilidad gestacional y la persistencia de anticoagulante lúpico. |

## 3. Procedimiento Reproducible de Generación
Para replicar de forma exacta este conjunto de datos en cualquier entorno de Python y Hugging Face sin depender de archivos CSV externos, se ejecuta el siguiente procedimiento de código:

```python
from datasets import Dataset

datos_medicos = {
    "text": [
        "Patient shows high levels of anticardiolipin antibodies and recurrent thrombosis.",
        "Routine checkup. Blood pressure normal, no history of blood clots or autoimmune markers.",
        "Laboratory results confirm positive anti-beta2-glycoprotein I antibodies with livedo reticularis.",
        "The patient complains of mild headaches, normal platelet count, no signs of antiphospholipid syndrome.",
        "Pregnancy complications associated with persistent lupus anticoagulant presence."
    ],
    "label": [1, 0, 1, 0, 1]
}

dataset = Dataset.from_dict(datos_medicos)
print(dataset)