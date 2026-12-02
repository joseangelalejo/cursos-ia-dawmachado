# Data Cleaning · Handling Missing Values (02/12/2026)

- **Curso**: Kaggle Learn · Data Cleaning (asignatura de IA)
- **Lección**: 1 de 5 · Handling Missing Values
- **Profesora**: Alexis Cook
- **Fuente**: <https://www.kaggle.com/code/alexisbcook/handling-missing-values>
- **Fecha**: 2026-12-02

## 1. De qué va

- Cómo tratar los valores que faltan (`NaN` o `None`): eliminarlos o rellenarlos con un flujo automático.
- El tutorial trabaja con datos de jugadas de la NFL (`nfl_data`, 102 columnas); el ejercicio, con permisos de obra de San Francisco (`sf_permits`).

## 2. Desarrollo

### 2.1 Primer vistazo a los datos

```python
import pandas as pd
import numpy as np

nfl_data = pd.read_csv("../input/nflplaybyplay2009to2016/NFL Play by Play 2009-2017 (v4).csv")
np.random.seed(0)          # semilla para que sea reproducible

nfl_data.head()            # primeras cinco filas: ya se ven NaN
```

### 2.2 ¿Cuántos valores faltan?

```python
missing_values_count = nfl_data.isnull().sum()   # nulos por columna
missing_values_count[0:10]                       # solo las diez primeras columnas

total_cells = np.product(nfl_data.shape)
total_missing = missing_values_count.sum()
percent_missing = (total_missing / total_cells) * 100
print(percent_missing)                           # 24.87214126835169
```

En el tutorial falta casi un cuarto de las celdas (24,87 %).

### 2.3 Averiguar por qué faltan

La profesora lo llama "data intuition": mirar los datos y entender por qué son como son.

> **Regla:** ¿el valor falta porque **no se registró** o porque **no existe**?

| Caso                 | Ejemplo del tutorial                                | Qué hacer                                                       |
| -------------------- | --------------------------------------------------- | --------------------------------------------------------------- |
| No existe            | altura del hijo mayor de alguien que no tiene hijos | No tiene sentido adivinarlo: se deja como `NaN`                 |
| No se registró       | `TimesSec` (segundos que quedaban en la jugada)     | Se puede intentar adivinar por el resto de valores (imputación) |
| No existe (de nuevo) | `PenalizedTeam` si no hubo penalización             | Dejarlo vacío o añadir un tercer valor como "neither"           |

> **Tip del tutorial:** leer la documentación del dataset; si los datos vienen de otra persona, también se le puede preguntar.

Para un análisis muy cuidadoso se mira cada columna por separado. El resto del cuaderno enseña técnicas "quick and dirty" que pueden quitar información útil o añadir ruido.

### 2.4 Eliminar valores que faltan

```python
nfl_data.dropna()                                  # quita las filas con algún nulo
columns_with_na_dropped = nfl_data.dropna(axis=1)  # quita las columnas con algún nulo
columns_with_na_dropped.head()

print("Columns in original dataset: %d \n" % nfl_data.shape[1])
print("Columns with na's dropped: %d" % columns_with_na_dropped.shape[1])
```

| Instrucción               | Resultado en el tutorial                                  |
| ------------------------- | --------------------------------------------------------- |
| `nfl_data.dropna()`       | 0 filas × 102 columnas: todas las filas tenían algún nulo |
| `nfl_data.dropna(axis=1)` | 41 columnas de las 102 originales                         |

La profesora no recomienda este enfoque en proyectos importantes: casi siempre compensa estudiar columna por columna.

### 2.5 Rellenar automáticamente

```python
subset_nfl_data = nfl_data.loc[:, 'EPA':'Season'].head()

subset_nfl_data.fillna(0)                                   # todos los NaN a 0

# valor que viene justo después en la misma columna; los que queden, a 0
subset_nfl_data.fillna(method='bfill', axis=0).fillna(0)
```

El reemplazo por el valor siguiente tiene sentido cuando las observaciones tienen algún orden lógico.

## 3. Resumen rápido

- `isnull().sum()` cuenta los nulos por columna.
- Antes de decidir, preguntarse si el dato **no se registró** o **no existe**.
- `dropna()` por filas dejó el dataset vacío; `dropna(axis=1)` dejó 41 de 102 columnas.
- `fillna(0)` o `fillna(method='bfill', axis=0).fillna(0)` para rellenar.

## 4. Mis ejercicios

Ejercicio "Handling Missing Values" (permisos de San Francisco), comprobado con `check()`:

```python
# Porcentaje de valores nulos del dataset
percent_missing = sf_permits.isnull().sum().sum() / sf_permits.size * 100

# Eliminar columnas con nulos y contar cuántas se perdieron
sf_permits_with_na_dropped = sf_permits.dropna(axis=1)
dropped_columns = sf_permits.shape[1] - sf_permits_with_na_dropped.shape[1]

# Rellenar: valor siguiente de la columna y, si no hay, 0
sf_permits_with_na_imputed = sf_permits.bfill(axis=0).fillna(0)
```

## 5. Dudas

- En el tutorial se rellena con `fillna(method='bfill', axis=0)`; en mi ejercicio usé `.bfill(axis=0)` y `check()` dio Correct.
