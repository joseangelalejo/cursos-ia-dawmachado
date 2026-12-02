# Pandas · Renaming and Combining (02/12/2026)

- **Curso**: Kaggle Learn · Pandas (asignatura de IA)
- **Lección**: 6 de 6 · Renaming and Combining
- **Fuente**: <https://www.kaggle.com/code/residentmario/renaming-and-combining>
- **Fecha**: 2026-12-02

## 1. De qué va

- Cómo cambiar los nombres de columnas e índices con funciones de pandas.
- Cómo **combinar** datos de varios `DataFrame` y/o `Series`.
- El tutorial usa `reviews` (vinos) para renombrar y el _YouTube Videos dataset_ (vídeos en tendencia de Canadá y Reino Unido) para combinar.

## 2. Desarrollo

### 2.1 Renombrar (_renaming_)

La primera función es **`rename()`**, que permite cambiar los nombres del índice y/o de las columnas. Por ejemplo, para cambiar la columna `points` por `score`:

```python
reviews.rename(columns={'points': 'score'})
```

- `rename()` permite renombrar valores del índice _o_ de las columnas especificando un parámetro `index` o `column`, respectivamente.
- Admite varios formatos de entrada, pero normalmente lo más cómodo es un **diccionario de Python**. Ejemplo renombrando algunos elementos del índice:

```python
reviews.rename(index={0: 'firstEntry', 1: 'secondEntry'})
```

- Lo normal es renombrar columnas a menudo, pero renombrar valores del índice **muy rara vez**. Para eso suele ser más cómodo `set_index()`.
- Tanto el índice de filas como el de columnas pueden tener su propio atributo `name`. El método complementario **`rename_axis()`** sirve para cambiar esos nombres:

```python
reviews.rename_axis("wines", axis='rows').rename_axis("fields", axis='columns')
```

### 2.2 Combinar (_combining_)

Al operar con un dataset, a veces hace falta combinar distintos `DataFrame` y/o `Series` de formas no triviales. Pandas tiene **tres métodos centrales** para ello. En orden de complejidad creciente: **`concat()`**, **`join()`** y **`merge()`**. La mayor parte de lo que hace `merge()` también se puede hacer de forma más simple con `join()`, así que el tutorial **omite `merge()`** y se centra en las dos primeras.

#### `concat()`

Es el método de combinación más simple. Dada una lista de elementos, esta función los junta a lo largo de un eje.

Es útil cuando se tienen datos en distintos objetos `DataFrame` o `Series` pero con los **mismos campos (columnas)**. Ejemplo: el _YouTube Videos dataset_, que reparte los datos según el país de origen (aquí Canadá y Reino Unido). Para estudiar varios países a la vez se puede usar `concat()`:

```python
canadian_youtube = pd.read_csv("../input/youtube-new/CAvideos.csv")
british_youtube = pd.read_csv("../input/youtube-new/GBvideos.csv")

pd.concat([canadian_youtube, british_youtube])    # 79797 filas × 16 columnas
```

#### `join()`

Es el intermedio en complejidad. `join()` permite combinar distintos objetos `DataFrame` que tienen un **índice en común**. Por ejemplo, para sacar los vídeos que estuvieron en tendencia el mismo día en Canadá _y_ en Reino Unido:

```python
left = canadian_youtube.set_index(['title', 'trending_date'])
right = british_youtube.set_index(['title', 'trending_date'])

left.join(right, lsuffix='_CAN', rsuffix='_UK')   # 40900 filas × 28 columnas
```

- Los parámetros `lsuffix` y `rsuffix` son **necesarios** aquí porque los datos tienen los mismos nombres de columna en los datasets británico y canadiense. Si no fuera así (por ejemplo, porque se hubieran renombrado antes) no harían falta.

> **Regla:** `concat()` junta objetos con los mismos campos a lo largo de un eje; `join()` combina `DataFrame` con un índice en común, y necesita `lsuffix`/`rsuffix` si hay columnas con el mismo nombre.

## 3. Resumen rápido

| Quiero...                                  | Uso                                                                               |
| ------------------------------------------ | --------------------------------------------------------------------------------- |
| Renombrar una columna                      | `reviews.rename(columns={'points': 'score'})`                                     |
| Renombrar valores del índice               | `reviews.rename(index={0: 'firstEntry', 1: 'secondEntry'})`                       |
| Poner nombre a los ejes                    | `reviews.rename_axis("wines", axis='rows').rename_axis("fields", axis='columns')` |
| Juntar `DataFrame` con las mismas columnas | `pd.concat([df1, df2])`                                                           |
| Combinar `DataFrame` con índice en común   | `left.join(right, lsuffix='_CAN', rsuffix='_UK')`                                 |

## 4. Mis ejercicios

- Ejercicio "Renaming and Combining" hecho y comprobado con `check()`.

## 5. Dudas

- Ninguna por ahora.
