# Readmisión hospitalaria a 30 días con aprendizaje automático

Código del trabajo de grado «Evaluación del rendimiento y la interpretabilidad de modelos de aprendizaje automático en la predicción de readmisiones hospitalarias a 30 días en pacientes crónicos», Especialización en Ciencia de Datos y Analítica, UNAD (2026).

Autor: Leider Fernando Machado Martínez

## Cuadernos

- `EDA_Leider_Machado.ipynb`: análisis exploratorio (objetivo 1), con un encuentro por paciente.
- `Modelado_Leider_Machado.ipynb`: regresión logística, árbol de decisión, XGBoost y red neuronal (objetivo 2), SHAP y LIME (objetivo 3) y validación externa con los egresos del INEN (objetivo 4).

Los dos cuadernos tienen guardadas sus salidas, así que se pueden revisar sin ejecutarlos.

## Datos

Las bases son públicas y no se incluyen en el repositorio:

- Diabetes 130-US Hospitals for Years 1999–2008 (repositorio UCI): https://archive.ics.uci.edu/dataset/296
- Listado de egresos hospitalarios del Instituto Nacional de Enfermedades Neoplásicas (Perú): https://www.datosabiertos.gob.pe/dataset/listado-de-egresos-hospitalarios-enero-2022-setiembre-2026-%E2%80%93-instituto-nacional-de-0

## Cómo ejecutarlo

Python 3.13. Instalar las librerías con `pip install -r requirements.txt` y ajustar en cada cuaderno la variable `RUTA` a la ubicación de los archivos CSV.
