# Calidad de vida por país y predicción de temperatura

Proyecto del curso Data Science de Coderhouse, en dos partes.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/seba88arg/ProyectoDS2/blob/main/calidad_de_vida_paises.ipynb)

## 1. Calidad de vida

Análisis de las variables que hacen a la calidad de vida (costo de vida, poder adquisitivo, seguridad, salud, contaminación, precio de la vivienda) para ver cuáles se relacionan entre sí e identificar los países con mejor equilibrio.

- Limpieza: los 0 del dataset son datos faltantes y se tratan como tales, para que no distorsionen correlaciones ni promedios.
- Análisis bivariado entre seguridad y sistema de salud, las variables más correlacionadas (0.56).
- Rankings por seguridad, atención médica, costo de vida, contaminación y relación entre precio de vivienda y salario.
- Selección de 22 países o territorios con muy alto poder adquisitivo y seguridad y salud por encima de la media, y un ranking combinado por percentiles.

## 2. Predicción de temperatura

Predice la temperatura media de **mañana** en Buenos Aires con los datos de hoy. Base para un selector por ciudad en Power BI o Tableau.

- Separación temporal: entrena con 1950–2014 y evalúa con 2015–2025.
- Comparación contra dos predicciones ingenuas (mañana igual que hoy, y el promedio histórico del día).
- Regresión lineal, Random Forest y Gradient Boosting, con búsqueda de hiperparámetros y validación cruzada temporal.

**Resultado:** el mejor modelo erra en promedio **1,3 °C** (R² 0,91), un 26 % menos que suponer que mañana hace lo mismo que hoy.

## Datos

Datasets públicos de Kaggle, incluidos en `data/` (el clima, solo Buenos Aires) para que el cuaderno corra sin cuenta de Kaggle:
[Quality of Life for each country](https://www.kaggle.com/datasets/ahmedmohamed2003/quality-of-life-for-each-country) y
[Capital cities of the world weather data](https://www.kaggle.com/datasets/bwandowando/capital-cities-of-the-world-weather-data).

## Cómo correrlo

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy pyarrow
jupyter notebook calidad_de_vida_paises.ipynb
```

Corre de punta a punta en un par de minutos.

**Stack:** Python · pandas · Matplotlib · Seaborn · scikit-learn
