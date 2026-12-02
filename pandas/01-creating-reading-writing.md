# Pandas · Creating, Reading and Writing (02/12/2026)

- **Curso**: Kaggle Learn · Pandas (asignatura de IA)
- **Lección**: 1 de 6 · Creating, Reading and Writing
- **Fuente**: <https://www.kaggle.com/code/residentmario/creating-reading-and-writing>
- **Fecha**: 2026-12-02

## 1. De qué va

- Cómo crear un `DataFrame` o una `Series` a mano y cómo leer datos que ya existen, como un CSV.
- Pandas se usa normalmente empezando con `import pandas as pd`.

## 2. Desarrollo

### 2.1 Crear datos

Hay dos objetos principales en pandas: el **`DataFrame`** y la **`Series`**.

#### DataFrame

- Un `DataFrame` es una **tabla**. Contiene un array de _entradas_ individuales, cada una con un _valor_. Cada entrada corresponde a una fila (o _registro_) y a una columna.
- Las entradas no se limitan a enteros: también pueden ser cadenas.

```python
import pandas as pd

pd.DataFrame({'Yes': [50, 21], 'No': [131, 2]})

pd.DataFrame({'Bob': ['I liked it.', 'It was awful.'],
              'Sue': ['Pretty good.', 'Bland.']})
```

- Se usa el constructor `pd.DataFrame()`. La sintaxis es un diccionario cuyas **claves son los nombres de las columnas** (`Bob` y `Sue` en el ejemplo) y cuyos valores son **listas de entradas**. Es la forma estándar de construir un `DataFrame` y la más habitual.
- El constructor de diccionario-lista asigna valores a las _etiquetas de columna_, pero para las _etiquetas de fila_ usa una cuenta ascendente desde 0 (0, 1, 2, 3...). A veces está bien, pero muchas veces se quieren asignar esas etiquetas a mano.
- La lista de etiquetas de fila de un `DataFrame` se llama **índice** (`Index`). Se asigna con el parámetro `index` del constructor:

```python
pd.DataFrame({'Bob': ['I liked it.', 'It was awful.'],
              'Sue': ['Pretty good.', 'Bland.']},
             index=['Product A', 'Product B'])
```

#### Series

- Si un `DataFrame` es una tabla, una `Series` es una **lista**: una secuencia de valores. Se puede crear con una simple lista.
- Una `Series` es, en esencia, **una sola columna de un `DataFrame`**. Se le pueden asignar etiquetas de fila igual que antes, con `index`. Pero no tiene nombre de columna: solo tiene un `name` global.

```python
pd.Series([1, 2, 3, 4, 5])

pd.Series([30, 35, 40], index=['2015 Sales', '2016 Sales', '2017 Sales'], name='Product A')
```

> **Regla:** la `Series` y el `DataFrame` están íntimamente relacionados: un `DataFrame` es en realidad un conjunto de `Series` "pegadas".

### 2.2 Leer archivos de datos

- Normalmente no se crean los datos a mano: se trabaja con datos que ya existen, en distintos formatos. El más básico es el **CSV** (_Comma-Separated Values_): una tabla de valores separados por comas.

```text
Product A,Product B,Product C,
30,21,9,
35,34,1,
41,11,11
```

- Para leer un CSV a un `DataFrame` se usa `pd.read_csv()`:

```python
wine_reviews = pd.read_csv("../input/wine-reviews/winemag-data-130k-v2.csv")
```

- Con el atributo `shape` se comprueba el tamaño del `DataFrame` resultante: `(129971, 14)`, es decir, unos 130.000 registros repartidos en 14 columnas, casi 2 millones de entradas.
- `head()` devuelve las primeras cinco filas.

```python
wine_reviews.shape      # (129971, 14)
wine_reviews.head()
```

- `pd.read_csv()` tiene más de 30 parámetros opcionales. Por ejemplo, este CSV trae un índice propio que pandas no detectó (sale como columna `Unnamed: 0`). Para que pandas use esa columna como índice en vez de crear uno nuevo se especifica `index_col`:

```python
wine_reviews = pd.read_csv("../input/wine-reviews/winemag-data-130k-v2.csv", index_col=0)
wine_reviews.head()
```

## 3. Resumen rápido

| Qué quiero                           | Cómo                                         |
| ------------------------------------ | -------------------------------------------- |
| Una tabla a mano                     | `pd.DataFrame({'col': [..], ...})`           |
| Etiquetas de fila propias            | `index=[...]` (en `DataFrame` o en `Series`) |
| Una lista con etiquetas              | `pd.Series([...], index=[...], name='...')`  |
| Leer un CSV                          | `pd.read_csv(ruta)`                          |
| Usar una columna del CSV como índice | `pd.read_csv(ruta, index_col=0)`             |
| Ver tamaño y primeras filas          | `shape` y `head()`                           |

## 4. Mis ejercicios

- Ejercicio "Creating, Reading and Writing" hecho y comprobado con `check()`.

## 5. Dudas

- Ninguna por ahora.
