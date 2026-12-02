# Pandas · Grouping and Sorting (02/12/2026)

- **Curso**: Kaggle Learn · Pandas (asignatura de IA)
- **Lección**: 4 de 6 · Grouping and Sorting
- **Fuente**: <https://www.kaggle.com/code/residentmario/grouping-and-sorting>
- **Fecha**: 2026-12-02

## 1. De qué va

- Análisis **por grupos** (`groupby`), índices múltiples (_multi-indexes_) y **ordenación** (`sort_values`, `sort_index`).
- El tutorial sigue con el dataset de reseñas de vinos (`reviews`).

## 2. Desarrollo

### 2.1 Análisis por grupos (`groupby`)

Una función que se ha usado mucho hasta ahora es `value_counts()`. Se puede replicar lo que hace con:

```python
reviews.groupby('points').points.count()
```

- `groupby()` creó un grupo de reseñas que concedieron los mismos valores de puntos a los vinos. Luego, para cada grupo, se tomó la columna `points` y se contó cuántas veces aparecía.
- `value_counts()` es solo un **atajo** de esta operación `groupby()`.
- Sirve cualquiera de las funciones de resumen vistas antes. Por ejemplo, el vino más barato de cada categoría de puntos:

```python
reviews.groupby('points').price.min()
```

- Cada grupo que se genera se puede ver como una **porción del `DataFrame`** que solo contiene los datos con valores que coinciden. Ese `DataFrame` es accesible directamente con el método `apply()`, y luego se pueden manipular los datos como se quiera. Por ejemplo, el nombre del primer vino reseñado de cada bodega del dataset:

```python
reviews.groupby('winery').apply(lambda df: df.title.iloc[0])
```

- Para un control más fino se puede agrupar por **más de una columna**. Por ejemplo, el mejor vino por país _y_ provincia:

```python
reviews.groupby(['country', 'province']).apply(lambda df: df.loc[df.points.idxmax()])
```

- Otro método de `groupby` que merece mención es **`agg()`**, que permite ejecutar varias funciones distintas a la vez sobre el `DataFrame`. Por ejemplo, un resumen estadístico sencillo:

```python
reviews.groupby(['country']).price.agg([len, min, max])
```

El resultado tiene una fila por país y columnas `len`, `min` y `max` (p. ej. Argentina: 3800, 4.0, 230.0).

> **Regla:** un uso eficaz de `groupby()` permite hacer muchas cosas muy potentes con el dataset.

### 2.2 Índices múltiples (_multi-indexes_)

En todos los ejemplos anteriores se trabajaba con objetos `DataFrame` o `Series` con un índice de una sola etiqueta. `groupby()` es algo distinto: según la operación que se ejecute, a veces produce lo que se llama un **multi-índice**.

Un multi-índice se diferencia de un índice normal en que tiene **varios niveles**. Por ejemplo:

```python
countries_reviewed = reviews.groupby(['country', 'province']).description.agg([len])
countries_reviewed
```

```python
mi = countries_reviewed.index
type(mi)    # pandas.core.indexes.multi.MultiIndex
```

- Los multi-índices tienen varios métodos para tratar su estructura por niveles, que no existen para los índices de un solo nivel. También **requieren dos niveles de etiquetas** para recuperar un valor.
- Tratar con la salida de multi-índice es una trampa (_gotcha_) habitual para quien es nuevo en pandas.
- Los casos de uso se detallan en la sección _MultiIndex / Advanced Selection_ de la documentación de pandas.
- Pero, en general, el método de multi-índice que más se usa es el que convierte de vuelta a un índice normal: **`reset_index()`**.

```python
countries_reviewed.reset_index()
```

### 2.3 Ordenar (_sorting_)

Al mirar de nuevo `countries_reviewed` se ve que el agrupamiento devuelve los datos **en orden de índice**, no en orden de valores. Es decir, al sacar el resultado de un `groupby`, el orden de las filas depende de los valores del índice, no de los datos.

Para tener los datos en el orden que se quiere hay que ordenarlos. El método **`sort_values()`** sirve para esto:

```python
countries_reviewed = countries_reviewed.reset_index()
countries_reviewed.sort_values(by='len')
```

- `sort_values()` ordena por defecto de forma **ascendente** (primero los valores más bajos). Pero casi siempre se quiere un orden **descendente**, con los números más altos primero:

```python
countries_reviewed.sort_values(by='len', ascending=False)
```

- Para ordenar por los valores del índice se usa el método compañero **`sort_index()`**, que tiene los mismos argumentos y el mismo orden por defecto:

```python
countries_reviewed.sort_index()
```

- Por último, también se puede ordenar por **más de una columna** a la vez:

```python
countries_reviewed.sort_values(by=['country', 'len'])
```

## 3. Resumen rápido

| Quiero...                              | Uso                                                             |
| -------------------------------------- | --------------------------------------------------------------- |
| Contar valores por grupo               | `reviews.groupby('points').points.count()` (= `value_counts()`) |
| Un estadístico por grupo               | `reviews.groupby('points').price.min()`                         |
| Manipular cada grupo como `DataFrame`  | `groupby(...).apply(lambda df: ...)`                            |
| Agrupar por varias columnas            | `groupby(['country', 'province'])`                              |
| Varias funciones a la vez              | `.agg([len, min, max])`                                         |
| Volver de multi-índice a índice normal | `.reset_index()`                                                |
| Ordenar por valores                    | `.sort_values(by='len')` (ascendente por defecto)               |
| Ordenar de mayor a menor               | `.sort_values(by='len', ascending=False)`                       |
| Ordenar por el índice                  | `.sort_index()`                                                 |
| Ordenar por varias columnas            | `.sort_values(by=['country', 'len'])`                           |

## 4. Mis ejercicios

- Ejercicio "Grouping and Sorting" hecho y comprobado con `check()`.

## 5. Dudas

- Ninguna por ahora.
