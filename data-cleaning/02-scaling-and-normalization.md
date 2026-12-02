# Data Cleaning · Scaling and Normalization (02/12/2026)

- **Curso**: Kaggle Learn · Data Cleaning (asignatura de IA)
- **Lección**: 2 de 5 · Scaling and Normalization
- **Profesora**: Alexis Cook
- **Fuente**: <https://www.kaggle.com/code/alexisbcook/scaling-and-normalization>
- **Fecha**: 2026-12-02

## 1. De qué va

- Transformar los valores de variables numéricas para que tengan propiedades útiles.
- Los términos se confunden porque se usan a veces como sinónimos y son muy parecidos.

## 2. Desarrollo

### 2.1 Entorno

```python
import pandas as pd
import numpy as np

# para la transformación Box-Cox
from scipy import stats

# para el escalado min-max
from mlxtend.preprocessing import minmax_scaling

# para dibujar
import seaborn as sns
import matplotlib.pyplot as plt

np.random.seed(0)
```

### 2.2 Escalar vs. normalizar

| Técnica       | Qué cambia                      |
| ------------- | ------------------------------- |
| Scaling       | el **rango** de los datos       |
| Normalization | la **forma de la distribución** |

### 2.3 Scaling (escalado)

- Se transforman los datos para que quepan en una escala concreta, como 0-100 o 0-1.
- Conviene escalar con métodos basados en la distancia entre puntos, como las máquinas de vectores de soporte (SVM) o los k vecinos más cercanos (KNN): un cambio de 1 en cualquier variable numérica tiene la misma importancia.
- Ejemplo del tutorial: precios en yenes y en dólares. Un dólar son unos 100 yenes, pero sin escalar SVM o KNN tratarían 1 yen y 1 dólar como la misma diferencia.
- Escalar permite comparar variables distintas en igualdad de condiciones.

```python
# 1000 puntos de una distribución exponencial
original_data = np.random.exponential(size=1000)

# escalado min-max entre 0 y 1
scaled_data = minmax_scaling(original_data, columns=[0])

# dibujar ambos para comparar
fig, ax = plt.subplots(1, 2, figsize=(15, 3))
sns.histplot(original_data, ax=ax[0], kde=True, legend=False)
ax[0].set_title("Original Data")
sns.histplot(scaled_data, ax=ax[1], kde=True, legend=False)
ax[1].set_title("Scaled data")
plt.show()
```

> **Regla:** al escalar, la **forma** de los datos no cambia; pasan de ir de 0 a ~8 a ir de 0 a 1.

### 2.4 Normalization (normalización)

- Escalar solo cambia el rango; normalizar es una transformación más radical.
- Su objetivo es que las observaciones puedan describirse como una **distribución normal**.
- Distribución normal (campana de Gauss): más o menos las mismas observaciones por encima y por debajo de la media, la media y la mediana coinciden, y hay más observaciones cerca de la media.
- Se normaliza si se va a usar una técnica de aprendizaje automático o estadística que **asume datos con distribución normal**, como el análisis discriminante lineal (LDA) o Gaussian naive Bayes. Truco del tutorial: cualquier método con "Gaussian" en el nombre probablemente asume normalidad.
- El método del tutorial es la **transformación Box-Cox**.

```python
# normalizar los datos exponenciales con boxcox
normalized_data = stats.boxcox(original_data)

fig, ax = plt.subplots(1, 2, figsize=(15, 3))
sns.histplot(original_data, ax=ax[0], kde=True, legend=False)
ax[0].set_title("Original Data")
sns.histplot(normalized_data[0], ax=ax[1], kde=True, legend=False)
ax[1].set_title("Normalized data")
plt.show()
```

> **Regla:** al normalizar, la **forma** sí cambia: antes era casi una "L" y después se parece al contorno de una campana.

## 3. Resumen rápido

| Qué quiero                         | Qué hago   | Función del tutorial  |
| ---------------------------------- | ---------- | --------------------- |
| Cambiar el rango (p. ej. de 0 a 1) | Escalar    | `minmax_scaling(...)` |
| Que parezca una campana de Gauss   | Normalizar | `stats.boxcox(...)`   |

## 4. Mis ejercicios

Ejercicio "Scaling and Normalization" (proyectos de Kickstarter), comprobado con `check()`:

```python
# Escalar la columna 'goal' entre 0 y 1
scaled_goal_data = minmax_scaling(original_goal_data, columns=['goal'])

# Normalizar 'pledged' (solo con valores positivos)
positive_pledged = kickstarters_2017.pledged.loc[kickstarters_2017.pledged > 0]
normalized_pledged = pd.Series(stats.boxcox(positive_pledged)[0],
                               name='pledged', index=positive_pledged.index)
```

## 5. Dudas

- Ninguna por ahora.
