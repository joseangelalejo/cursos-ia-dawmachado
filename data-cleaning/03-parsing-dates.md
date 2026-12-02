# Data Cleaning · Parsing Dates (02/12/2026)

- **Curso**: Kaggle Learn · Data Cleaning (asignatura de IA)
- **Lección**: 3 de 5 · Parsing Dates
- **Profesora**: Alexis Cook
- **Fuente**: <https://www.kaggle.com/code/alexisbcook/parsing-dates>
- **Fecha**: 2026-12-02

## 1. De qué va

- Hacer que Python reconozca las fechas como compuestas de día, mes y año.
- El tutorial usa un dataset de deslizamientos de tierra (2007-2016, `landslides`); el ejercicio, uno de terremotos de todo el mundo.

## 2. Desarrollo

### 2.1 Entorno

```python
import pandas as pd
import numpy as np
import seaborn as sns
import datetime

landslides = pd.read_csv("../input/landslide-events/catalog.csv")
np.random.seed(0)
```

### 2.2 Comprobar el tipo de la columna de fechas

```python
print(landslides['date'].head())    # 3/2/07, 3/22/07, 4/6/07 ...
landslides['date'].dtype            # dtype('O')
```

- Aunque un humano vea que son fechas, la columna tiene dtype `object`, no `datetime64`: Python no sabe que son fechas.
- Pandas usa el dtype `object` para guardar varios tipos de datos, pero casi siempre contiene cadenas de texto.
- `'O'` es el código de numpy para "object", así que `.dtype` y `head()` dan la misma información.

### 2.3 Convertir a datetime

Se llama "parsing dates" porque se toma una cadena y se identifican sus partes. Para describir el formato se usan las **strftime directives**: hay que indicar qué parte de la fecha va dónde y qué puntuación hay entre ellas.

| Código | Significado           |
| ------ | --------------------- |
| `%d`   | día                   |
| `%m`   | mes                   |
| `%y`   | año de dos dígitos    |
| `%Y`   | año de cuatro dígitos |

| Fecha       | Formato    |
| ----------- | ---------- |
| `1/17/07`   | `%m/%d/%y` |
| `17-1-2007` | `%d-%m-%Y` |

```python
# columna nueva con las fechas ya parseadas
landslides['date_parsed'] = pd.to_datetime(landslides['date'], format="%m/%d/%y")

landslides['date_parsed'].head()    # 2007-03-02, 2007-03-22 ... dtype: datetime64[ns]
```

Las fechas quedan reordenadas al orden por defecto de los objetos datetime (año-mes-día).

> **Regla:** si hay varios formatos de fecha en una misma columna y da error, pandas puede intentar adivinar el formato con `infer_datetime_format=True`:
>
> ```python
> landslides['date_parsed'] = pd.to_datetime(landslides['Date'], infer_datetime_format=True)
> ```

¿Por qué no usarlo siempre? Hay dos razones:

1. No siempre acierta con el formato, sobre todo si alguien se ha puesto creativo al introducir los datos.
2. Es mucho más lento que indicar el formato exacto.

### 2.4 Seleccionar el día del mes

```python
day_of_month_landslides = landslides['date_parsed'].dt.day
day_of_month_landslides.head()      # 2.0, 22.0, 6.0, 14.0, 15.0  (float64)
```

Con la columna original (dtype `object`) saldría `AttributeError: Can only use .dt accessor with datetimelike values`. Hay que parsear primero.

### 2.5 Dibujar el día del mes para comprobar el parseo

Uno de los mayores peligros al parsear fechas es **confundir meses y días**. `to_datetime()` da mensajes de error muy útiles, pero no está de más comprobarlo.

Se espera un histograma con valores entre 1 y 31, bastante uniforme (con una caída en el 31 porque no todos los meses tienen 31 días).

```python
# quitar los NaN
day_of_month_landslides = day_of_month_landslides.dropna()

# dibujar el día del mes
sns.distplot(day_of_month_landslides, kde=False, bins=31)
```

En el tutorial `distplot` sale con un aviso: está obsoleta y se quitará en seaborn v0.14.0; recomienda `displot` o `histplot`.

## 3. Resumen rápido

- `dtype` `object` = texto; para trabajar con fechas hace falta `datetime64`.
- `pd.to_datetime(columna, format="...")` con las directivas `%d`, `%m`, `%y`, `%Y`.
- `infer_datetime_format=True` si hay varios formatos, pero es más lento y puede fallar.
- `.dt.day` solo funciona sobre columnas ya parseadas.
- Comprobar con un histograma del día del mes.

## 4. Mis ejercicios

Ejercicio "Parsing Dates" (terremotos), comprobado con `check()`:

```python
# Tipo de la columna de fechas
earthquakes['Date'].dtype

# Las filas con fecha de 24 caracteres tienen otro formato: se pasan a mm/dd/aaaa
mask = earthquakes['Date'].str.len() == 24
earthquakes.loc[mask, 'Date'] = pd.to_datetime(earthquakes.loc[mask, 'Date']).dt.strftime('%m/%d/%Y')

# Columna con las fechas parseadas
earthquakes['date_parsed'] = pd.to_datetime(earthquakes['Date'], format='%m/%d/%Y')

# Día del mes
day_of_month_earthquakes = earthquakes['date_parsed'].dt.day

# Histograma (histplot en vez de distplot, que está obsoleta)
sns.histplot(day_of_month_earthquakes, kde=False, bins=31)
```

## 5. Dudas

- En el ejercicio usé `histplot` en lugar de `distplot`, que es lo que recomienda el propio aviso del tutorial.
