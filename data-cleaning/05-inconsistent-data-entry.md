# Data Cleaning · Inconsistent Data Entry (02/12/2026)

- **Curso**: Kaggle Learn · Data Cleaning (asignatura de IA)
- **Lección**: 5 de 5 · Inconsistent Data Entry
- **Profesora**: Alexis Cook
- **Fuente**: <https://www.kaggle.com/code/alexisbcook/inconsistent-data-entry>
- **Fecha**: 2026-12-02

## 1. De qué va

- Limpiar entradas de texto inconsistentes.
- El tutorial trabaja con un dataset de profesores de Pakistán (`professors`) y la columna `Country`.

## 2. Desarrollo

### 2.1 Entorno

```python
import pandas as pd
import numpy as np

# módulos de ayuda
import fuzzywuzzy
from fuzzywuzzy import process
import charset_normalizer

professors = pd.read_csv("../input/pakistan-intellectual-capital/pakistan_intellectual_capital.csv")
np.random.seed(0)
```

### 2.2 Preprocesado de texto

Se quiere limpiar la columna `Country` para que no haya inconsistencias de entrada de datos. Se podría revisar fila a fila a mano, pero hay una forma más eficiente.

```python
# todos los valores únicos de 'Country'
countries = professors['Country'].unique()

# ordenarlos alfabéticamente para mirarlos de cerca
countries.sort()
countries
```

En la salida se ven problemas como `' Germany'` y `'germany'`, o `' New Zealand'` y `'New Zealand'`.

> **Regla:** lo primero es pasar todo a minúsculas (se puede volver atrás al final) y quitar los espacios al principio y al final de las celdas. Las inconsistencias de mayúsculas y de espacios son muy comunes en texto y con esto se arregla **un buen 80 %** de las inconsistencias de entrada de datos.

```python
# pasar a minúsculas
professors['Country'] = professors['Country'].str.lower()
# quitar espacios al principio y al final
professors['Country'] = professors['Country'].str.strip()
```

### 2.3 Fuzzy matching para corregir lo que queda

Tras esa limpieza se vuelven a mirar los valores únicos de `Country` y se ve otra inconsistencia: `'southkorea'` y `'south korea'` deberían ser lo mismo.

Se usa el paquete **fuzzywuzzy** para identificar qué cadenas están más cerca entre sí. El dataset es lo bastante pequeño como para corregirlo a mano, pero eso no escala (¿mil errores a mano? ¿diez mil?): automatizar cuanto antes suele ser buena idea.

> **Fuzzy matching:** proceso de encontrar automáticamente cadenas de texto muy parecidas a la cadena objetivo. En general, una cadena está "más cerca" de otra cuantos menos caracteres haya que cambiar para convertir una en otra. Así, "apple" y "snapple" están a dos cambios (añadir "s" y "n"), mientras que "in" y "on" están a un cambio (sustituir "i" por "o"). No siempre se puede confiar al 100 % en él, pero normalmente ahorra al menos un poco de tiempo.

Fuzzywuzzy devuelve una **razón** (ratio) dadas dos cadenas: cuanto más cerca de 100, menor es la distancia de edición entre ellas.

```python
# las 10 cadenas más cercanas a "south korea"
matches = fuzzywuzzy.process.extract("south korea", countries, limit=10,
                                     scorer=fuzzywuzzy.fuzz.token_sort_ratio)
matches
```

| Cadena         | Ratio |
| -------------- | ----- |
| `south korea`  | 100   |
| `southkorea`   | 48    |
| `saudi arabia` | 43    |
| `norway`       | 35    |
| `austria`      | 33    |

Hay dos cadenas muy cercanas a "south korea": "south korea" y "southkorea". Se sustituyen todas las filas de `Country` con un ratio > 47 por "south korea".

> **Consejo del tutorial:** conviene escribir una función de propósito general y reutilizable si es posible que haya que repetir una tarea más de una o dos veces: evita copiar y pegar código y ayuda a prevenir errores.

```python
# función que reemplaza las filas de la columna dada que coincidan por encima
# del ratio dado con la cadena dada
def replace_matches_in_column(df, column, string_to_match, min_ratio = 47):
    # lista de cadenas únicas
    strings = df[column].unique()

    # las 10 coincidencias más cercanas a la cadena de entrada
    matches = fuzzywuzzy.process.extract(string_to_match, strings,
                                         limit=10, scorer=fuzzywuzzy.fuzz.token_sort_ratio)

    # solo las coincidencias con ratio >= min_ratio
    close_matches = [matches[0] for matches in matches if matches[1] >= min_ratio]

    # filas del dataframe con esas coincidencias cercanas
    rows_with_matches = df[column].isin(close_matches)

    # reemplazar esas filas por la cadena de entrada
    df.loc[rows_with_matches, column] = string_to_match

    # avisar de que ha terminado
    print("All done!")

# probar la función con "south korea"
replace_matches_in_column(df=professors, column='Country', string_to_match="south korea")
```

Al volver a mirar los valores únicos de `Country`, solo queda `'south korea'` y no hubo que cambiar nada a mano.

## 3. Resumen rápido

- Primero: minúsculas (`str.lower()`) y sin espacios en los extremos (`str.strip()`).
- Después: `fuzzywuzzy.process.extract(...)` para encontrar cadenas parecidas.
- Se reemplazan las que superen un ratio mínimo, con una función reutilizable.
- Ratio cercano a 100 = distancia de edición pequeña.

## 4. Mis ejercicios

Ejercicio "Inconsistent Data Entry" (profesores de Pakistán), comprobado con `check()`:

```python
# Ver los valores únicos de "Graduated from" para localizar inconsistencias
professors['Graduated from'].unique()
```

Respuesta de `check()` a la primera pregunta: hay inconsistencias que se arreglan quitando espacios al principio y al final de las celdas; por ejemplo, "University of Central Florida" y " University of Central Florida" aparecen ambas en la columna.

```python
# Quitar espacios al principio y al final de cada entrada de "Graduated from"
professors['Graduated from'] = professors['Graduated from'].str.strip()

# Corregir "Country": 'usofa' pasa a 'usa'
# (con la versión más reciente del DataFrame, la de los espacios ya quitados)
professors['Country'] = professors['Country'].replace('usofa', 'usa')
```

## 5. Dudas

- Al hacer el ejercicio primero escribí `professors['Country'].replace('usofa', 'usa', inplace=True)`; Kaggle mostró un `FutureWarning` y lo cambié por la asignación directa (`professors['Country'] = ...`), que dio Correct.
