# Pandas · Indexing, Selecting & Assigning (02/12/2026)

- **Curso**: Kaggle Learn · Pandas (asignatura de IA)
- **Lección**: 2 de 6 · Indexing, Selecting & Assigning
- **Fuente**: <https://www.kaggle.com/code/residentmario/indexing-selecting-assigning>
- **Fecha**: 2026-12-02

## 1. De qué va

- Cómo seleccionar datos de un `DataFrame` (columnas, filas, celdas, por condición) y cómo asignarles valores.
- El tutorial trabaja con el `DataFrame` `reviews` (reseñas de vinos): 129971 filas × 13 columnas.

## 2. Desarrollo

### 2.1 Accesores nativos de Python

Los objetos nativos de Python ya ofrecen formas de indexar y pandas las hereda, lo que facilita empezar.

- Se accede a una propiedad de un objeto como atributo (`book.title`). Las columnas de un `DataFrame` funcionan igual:

```python
reviews.country
```

- Con un diccionario se accede a sus valores con el operador `[]`. Con las columnas también:

```python
reviews['country']
```

- Son dos formas de seleccionar una `Series` de un `DataFrame`. Ninguna es más o menos válida que la otra, pero `[]` tiene la ventaja de que **admite nombres de columna con caracteres reservados** (por ejemplo, con una columna `country providence`, `reviews.country providence` no funcionaría).
- Una `Series` se parece a un diccionario sofisticado, así que para un valor concreto basta usar `[]` otra vez:

```python
reviews['country'][0]    # 'Italy'
```

### 2.2 Indexación propia de pandas: `loc` e `iloc`

El operador de indexación y la selección por atributo son cómodos porque funcionan como en el resto de Python. Pero pandas tiene sus propios operadores, **`loc` y `iloc`**, que son los que se deben usar para operaciones más avanzadas.

#### Selección por posición (`iloc`)

Pandas indexa según uno de dos paradigmas. El primero es la **selección basada en el índice**: se selecciona por la **posición numérica** en los datos. `iloc` sigue este paradigma.

```python
reviews.iloc[0]          # primera fila
```

- `loc` e `iloc` son **primero fila, luego columna**. Es lo contrario de lo habitual en Python nativo (primero columna, luego fila).
- Por eso es algo más fácil sacar filas y algo más difícil sacar columnas. Para una columna con `iloc`:

```python
reviews.iloc[:, 0]       # primera columna
```

- El operador `:` por sí solo significa "todo". Combinado con otros selectores indica un rango de valores:

```python
reviews.iloc[:3, 0]      # columna country de las filas 1ª, 2ª y 3ª
reviews.iloc[1:3, 0]     # solo la 2ª y la 3ª
reviews.iloc[[0, 1, 2], 0]   # también se puede pasar una lista
```

- Los **números negativos** cuentan desde el final:

```python
reviews.iloc[-5:]        # los últimos cinco elementos del dataset
```

#### Selección por etiqueta (`loc`)

El segundo paradigma es la **selección basada en etiquetas**, que sigue el operador `loc`: aquí importa el **valor del índice**, no su posición.

```python
reviews.loc[0, 'country']                                  # 'Italy'
reviews.loc[:, ['taster_name', 'taster_twitter_handle', 'points']]
```

- `iloc` es conceptualmente más simple que `loc` porque **ignora los índices** del dataset: se trata como una matriz grande (una lista de listas) a la que se indexa por posición.
- `loc`, en cambio, usa la información de los índices. Como el dataset suele tener índices con significado, normalmente es más fácil hacer las cosas con `loc`.

#### Elegir entre `loc` e `iloc`

Hay una trampa: los dos métodos usan esquemas de indexación ligeramente distintos.

| Método | Esquema                           | `0:10` selecciona   |
| ------ | --------------------------------- | ------------------- |
| `iloc` | Indexación de la stdlib de Python | entradas 0, ..., 9  |
| `loc`  | Indexa de forma **inclusiva**     | entradas 0, ..., 10 |

- En `iloc` el primer elemento del rango se incluye y el último se excluye.
- ¿Por qué el cambio? `loc` puede indexar cualquier tipo de la stdlib, como cadenas. Si el índice tiene valores `Apples, ..., Potatoes, ...` y se quieren "todas las frutas entre Apples y Potatoes", es mucho más cómodo `df.loc['Apples':'Potatoes']` que algo como `df.loc['Apples', 'Potatoet']` (la `t` va después de la `s` en el alfabeto).
- Es especialmente confuso cuando el índice es una lista numérica simple, p. ej. `0, ..., 1000`: `df.iloc[0:1000]` devuelve 1000 entradas, mientras que `df.loc[0:1000]` devuelve **¡1001!** Para obtener 1000 elementos con `loc` hay que pedir `df.loc[0:999]`.
- Aparte de eso, la semántica de `loc` es la misma que la de `iloc`.

> **Regla:** `iloc` excluye el final del rango y `loc` lo incluye.

### 2.3 Manipular el índice

La selección por etiquetas obtiene su potencia de las etiquetas del índice. El índice **no es inmutable**: se puede manipular como convenga. El método `set_index()` hace el trabajo; aquí con el campo `title`:

```python
reviews.set_index("title")
```

Es útil si se puede encontrar un índice mejor que el actual.

### 2.4 Selección condicional

Hasta ahora se han indexado tramos de datos usando propiedades estructurales del `DataFrame`. Para hacer cosas _interesantes_ con los datos normalmente hace falta preguntar por condiciones. Ejemplo: vinos de Italia mejores que la media.

Primero se comprueba si cada vino es italiano:

```python
reviews.country == 'Italy'
```

Eso produce una `Series` de booleanos `True`/`False` según el `country` de cada registro. Ese resultado se puede usar dentro de `loc` para seleccionar los datos relevantes:

```python
reviews.loc[reviews.country == 'Italy']
```

- Resultado: 19540 filas × 13 columnas. El original tenía unas 130.000, así que alrededor del **15 %** de los vinos son de Italia.
- Los vinos se puntúan en una escala de 80 a 100, así que "mejores que la media" puede significar al menos 90 puntos. Con el ampersand (`&`) se juntan las dos preguntas:

```python
reviews.loc[(reviews.country == 'Italy') & (reviews.points >= 90)]   # 6648 filas
```

- Para comprar cualquier vino hecho en Italia **o** puntuado por encima de la media se usa la barra vertical (`|`):

```python
reviews.loc[(reviews.country == 'Italy') | (reviews.points >= 90)]   # 61937 filas
```

Pandas trae algunos selectores condicionales incorporados; el tutorial destaca dos:

- **`isin`**: selecciona datos cuyo valor "está en" una lista de valores. Por ejemplo, vinos solo de Italia o Francia:

```python
reviews.loc[reviews.country.isin(['Italy', 'France'])]   # 41633 filas
```

- **`isnull`** (y su compañero **`notnull`**): señalan los valores que están (o no) vacíos (`NaN`). Por ejemplo, para filtrar los vinos que no tienen precio:

```python
reviews.loc[reviews.price.notnull()]   # 120975 filas
```

### 2.5 Asignar datos

Ir en sentido contrario, asignar datos a un `DataFrame`, es fácil. Se puede asignar un **valor constante**:

```python
reviews['critic'] = 'everyone'
reviews['critic']
```

O un **iterable de valores**:

```python
reviews['index_backwards'] = range(len(reviews), 0, -1)
reviews['index_backwards']
```

## 3. Resumen rápido

| Quiero...                       | Uso                                          |
| ------------------------------- | -------------------------------------------- |
| Una columna                     | `reviews.country` o `reviews['country']`     |
| Una fila por posición           | `reviews.iloc[0]`                            |
| Una columna por posición        | `reviews.iloc[:, 0]`                         |
| Una celda por etiqueta          | `reviews.loc[0, 'country']`                  |
| Los últimos cinco               | `reviews.iloc[-5:]`                          |
| Usar una columna como índice    | `reviews.set_index('title')`                 |
| Filas que cumplen una condición | `reviews.loc[condición]`                     |
| Condiciones combinadas          | `&` (y), `\|` (o), cada una entre paréntesis |
| Valor dentro de una lista       | `.isin([...])`                               |
| Valor vacío / no vacío          | `.isnull()` / `.notnull()`                   |
| Asignar una columna entera      | `reviews['critic'] = 'everyone'`             |

## 4. Mis ejercicios

- Ejercicio "Indexing, Selecting & Assigning" hecho y comprobado con `check()`.

## 5. Dudas

- Ninguna por ahora.
