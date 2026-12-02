# Pandas · Summary Functions and Maps (02/12/2026)

- **Curso**: Kaggle Learn · Pandas (asignatura de IA)
- **Lección**: 3 de 6 · Summary Functions and Maps
- **Fuente**: <https://www.kaggle.com/code/residentmario/summary-functions-and-maps>
- **Fecha**: 2026-12-02

## 1. De qué va

- Cómo extraer información útil de los datos: **funciones de resumen** y **maps**.
- El tutorial usa el dataset _Wine Magazine_ (`reviews`, 129971 filas × 13 columnas).

## 2. Desarrollo

### 2.1 Funciones de resumen

Pandas ofrece muchas "funciones de resumen" sencillas (el tutorial aclara que no es un nombre oficial) que reestructuran los datos de forma útil. Por ejemplo, `describe()`:

```python
reviews.points.describe()
```

Genera un resumen de alto nivel de los atributos de la columna: `count` (129971), `mean` (88.447138), ..., `75%` (91.0), `max` (100.0).

- `describe()` es **sensible al tipo** (_type-aware_): su salida cambia según el tipo de dato de la entrada. La salida anterior solo tiene sentido con datos numéricos. Con cadenas devuelve otra cosa:

```python
reviews.taster_name.describe()
# count    103727
# unique       19
# top      Roger Voss
# freq      25514
```

Para obtener un estadístico simple concreto de una columna (de un `DataFrame` o de una `Series`) suele haber una función de pandas que lo hace:

```python
reviews.points.mean()              # 88.44713820775404
reviews.taster_name.unique()       # lista de valores únicos
reviews.taster_name.value_counts() # valores únicos y cuántas veces aparece cada uno
```

- `mean()` da la media de los puntos concedidos (cómo le va a un vino de valoración media).
- `unique()` devuelve los valores distintos (19 catadores, más un `nan`).
- `value_counts()` devuelve los valores únicos **y** su frecuencia en el dataset (Roger Voss 25514, Michael Schachner 15134, ..., Christina Pickard 6).

### 2.2 Maps

Un **map** es un término, tomado de las matemáticas, para una función que toma un conjunto de valores y los "mapea" a otro conjunto de valores. En ciencia de datos hace falta a menudo crear nuevas representaciones a partir de datos existentes, o transformar los datos del formato actual al que se quiere después. Los maps se encargan de eso.

Hay dos métodos de mapeo que se usan a menudo.

#### `map()`

Es el primero y el algo más simple. Ejemplo: reajustar las puntuaciones de los vinos para que la media sea 0.

```python
review_points_mean = reviews.points.mean()
reviews.points.map(lambda p: p - review_points_mean)
```

- La función que se pasa a `map()` debe esperar **un único valor de la `Series`** (un valor de `points` en el ejemplo) y devolver una versión transformada de ese valor.
- `map()` devuelve una **`Series` nueva** con todos los valores transformados por la función.

#### `apply()`

`apply()` es el método equivalente si se quiere transformar **un `DataFrame` entero** llamando a un método propio en cada fila.

```python
def remean_points(row):
    row.points = row.points - review_points_mean
    return row

reviews.apply(remean_points, axis='columns')
```

- Si se llamara a `reviews.apply()` con `axis='index'`, en vez de pasar una función que transforme cada fila habría que dar una función que transforme cada **columna**.
- `map()` y `apply()` devuelven una `Series` y un `DataFrame` **nuevos**, respectivamente. **No modifican** los datos originales sobre los que se llaman. Con `reviews.head(1)` se ve que la primera fila conserva su valor original de `points` (87).

> **Regla:** `map()` y `apply()` devuelven objetos nuevos y no modifican el original.

#### Operaciones incorporadas

Pandas trae muchas operaciones de mapeo habituales ya incorporadas. Por ejemplo, una forma más rápida de reajustar la columna `points`:

```python
review_points_mean = reviews.points.mean()
reviews.points - review_points_mean
```

- Aquí se opera entre muchos valores a la izquierda (toda la `Series`) y un único valor a la derecha (la media). Pandas entiende que hay que restar esa media a cada valor del dataset.
- Pandas también sabe qué hacer entre `Series` de **igual longitud**. Una forma fácil de combinar la información de país y región:

```python
reviews.country + " - " + reviews.region_1
# 0    Italy - Etna
# 1             NaN
# ...
```

- Estos operadores son **más rápidos** que `map()` o `apply()` porque usan optimizaciones incorporadas en pandas. Todos los operadores estándar de Python (`>`, `<`, `==`, etc.) funcionan así.
- Pero **no son tan flexibles** como `map()` o `apply()`, que pueden hacer cosas más avanzadas, como aplicar lógica condicional, que no se puede hacer solo con sumas y restas.

## 3. Resumen rápido

| Quiero...                              | Uso                                                                    |
| -------------------------------------- | ---------------------------------------------------------------------- |
| Resumen de una columna                 | `reviews.points.describe()`                                            |
| Resumen de una columna de texto        | `reviews.taster_name.describe()` (`count`, `unique`, `top`, `freq`)    |
| La media                               | `reviews.points.mean()`                                                |
| Valores distintos                      | `reviews.taster_name.unique()`                                         |
| Valores distintos con su frecuencia    | `reviews.taster_name.value_counts()`                                   |
| Transformar cada valor de una `Series` | `serie.map(función)`                                                   |
| Transformar un `DataFrame` fila a fila | `df.apply(función, axis='columns')`                                    |
| Operar columna con valor o con columna | `reviews.points - media`, `reviews.country + " - " + reviews.region_1` |

## 4. Mis ejercicios

- Ejercicio "Summary Functions and Maps" hecho y comprobado con `check()`.

## 5. Dudas

- Ninguna por ahora.
