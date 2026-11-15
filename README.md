# Calidad de vida por país y predicción de temperatura

Proyecto del curso Data Science de Coderhouse, en dos partes.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/seba88arg/ProyectoDS2/blob/main/calidad_de_vida_paises.ipynb)

## 1. Calidad de vida

Análisis de las variables que hacen a la calidad de vida (costo de vida, poder adquisitivo, seguridad, salud, contaminación, precio de la vivienda) para ver cuáles se relacionan entre sí e identificar los países con mejor equilibrio.

- Limpieza de valores nulos y descarte de columnas con poca cobertura.
- Análisis bivariado entre costo de vida y poder adquisitivo, las variables más correlacionadas.
- Rankings por seguridad, atención médica, costo de vida, contaminación y relación entre precio de vivienda y salario.
- Selección de los 24 países o territorios con mejor balance entre costo de vida, seguridad y sistema de salud.

## 2. Predicción de temperatura

Base de un predictor de temperatura por ciudad, pensado para alimentar un selector en Power BI o Tableau.

- Comparación de regresión lineal, Random Forest y Gradient Boosting.
- Validación cruzada con KFold y búsqueda de hiperparámetros con RandomizedSearchCV.

## Datos

Datasets públicos de Kaggle, descargados en el cuaderno con `kagglehub`.

**Stack:** Python · pandas · Matplotlib · Seaborn · scikit-learn
