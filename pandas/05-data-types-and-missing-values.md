# Pandas · Data Types and Missing Values (02/12/2026)

- **Curso**: Kaggle Learn · Pandas (asignatura de IA)
- **Lección**: 5 de 6 · Data Types and Missing Values
- **Fuente**: <https://www.kaggle.com/code/residentmario/data-types-and-missing-values>
- **Fecha**: 2026-12-02

## 1. De qué va

- Tipos de dato (`dtype`) de las columnas y cómo convertirlos.
- Datos que faltan (`NaN`): cómo seleccionarlos y cómo reemplazarlos.
- El tutorial sigue con el dataset de reseñas de vinos (`reviews`).

## 2. Desarrollo

### 2.1 Tipos de dato (_dtypes_)

El tipo de dato de una columna se obtiene con la propiedad `dtype`. Por ejemplo, el de la columna `price`:

```python
reviews.price.dtype      # dtype('float64')
```

La propiedad `dtypes` devuelve el `dtype` de **cada** columna del `DataFrame`:

```python
reviews.dtypes
```

- Los tipos de dato dicen algo sobre cómo almacena pandas los datos internamente. `float64` significa que usa un número de coma flotante de 64 bits; `int64` significa un entero de tamaño parecido, etc.
- Una peculiaridad que conviene recordar: las columnas formadas solo por cadenas **no tienen un tipo propio**; reciben el tipo **`object`**.
- Se puede convertir una columna de un tipo a otro, siempre que la conversión tenga sentido, con la función `astype()`. Por ejemplo, `points` pasa de `int64` a `float64`:

```python
reviews.points.astype('float64')
```

- El índice de un `DataFrame` o de una `Series` también tiene su propio `dtype`:

```python
reviews.index.dtype      # dtype('int64')
```

- Pandas también admite tipos de dato más exóticos, como los datos categóricos y las series temporales. Como se usan menos, el tutorial los deja para una sección posterior.

> **Regla:** las columnas formadas solo por cadenas tienen `dtype` `object`.

### 2.2 Datos que faltan (_missing data_)

- A las entradas sin valor se les da el valor **`NaN`**, abreviatura de "Not a Number". Por razones técnicas, estos `NaN` son siempre del `dtype` **`float64`**.
- Pandas ofrece métodos específicos para datos que faltan. Para seleccionar las entradas `NaN` se usa `pd.isnull()` (o su compañero `pd.notnull()`):

```python
reviews[pd.isnull(reviews.country)]     # 63 filas × 13 columnas
```

- Reemplazar valores que faltan es una operación habitual. Pandas ofrece el método **`fillna()`**, que da varias estrategias para mitigar esos datos. Por ejemplo, sustituir cada `NaN` por `"Unknown"`:

```python
reviews.region_2.fillna("Unknown")
```

- O se puede rellenar cada valor que falta con el primer valor no nulo que aparezca después del registro en la base de datos. Es la estrategia de **relleno hacia atrás** (_backfill_).
- Alternativamente, se puede querer reemplazar un valor **no nulo**. Ejemplo: desde que se publicó el dataset, la catadora Kerin O'Keefe ha cambiado su usuario de Twitter de `@kerinokeefe` a `@kerino`. Una forma de reflejarlo es el método **`replace()`**:

```python
reviews.taster_twitter_handle.replace("@kerinokeefe", "@kerino")
```

- `replace()` merece mención porque es útil para reemplazar datos que faltan a los que se ha dado algún tipo de **valor centinela** en el dataset: cosas como `"Unknown"`, `"Undisclosed"`, `"Invalid"`, etc.

## 3. Resumen rápido

| Quiero...                        | Uso                                                                |
| -------------------------------- | ------------------------------------------------------------------ |
| El tipo de una columna           | `reviews.price.dtype`                                              |
| El tipo de todas las columnas    | `reviews.dtypes`                                                   |
| Convertir el tipo de una columna | `reviews.points.astype('float64')`                                 |
| El tipo del índice               | `reviews.index.dtype`                                              |
| Filas con valor que falta        | `reviews[pd.isnull(reviews.country)]`                              |
| Filas con valor presente         | `pd.notnull(...)`                                                  |
| Rellenar `NaN` con un valor      | `reviews.region_2.fillna("Unknown")`                               |
| Reemplazar un valor por otro     | `reviews.taster_twitter_handle.replace("@kerinokeefe", "@kerino")` |

## 4. Mis ejercicios

- Ejercicio "Data Types and Missing Values" hecho y comprobado con `check()`.

## 5. Dudas

- Ninguna por ahora.
