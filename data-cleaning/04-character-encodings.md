# Data Cleaning · Character Encodings (02/12/2026)

- **Curso**: Kaggle Learn · Data Cleaning (asignatura de IA)
- **Lección**: 4 de 5 · Character Encodings
- **Profesora**: Alexis Cook
- **Fuente**: <https://www.kaggle.com/code/alexisbcook/character-encodings>
- **Fecha**: 2026-12-02

## 1. De qué va

- Qué son las codificaciones de caracteres, qué pasa cuando se lee un archivo con una codificación equivocada y cómo guardarlo siempre en UTF-8.
- El tutorial usa proyectos de Kickstarter; el ejercicio, un dataset de tiroteos mortales de la policía en EE. UU.

## 2. Desarrollo

### 2.1 Entorno

```python
import pandas as pd
import numpy as np

# módulo de ayuda para codificaciones
import charset_normalizer

np.random.seed(0)
```

### 2.2 ¿Qué son las codificaciones?

- Las **codificaciones de caracteres** son conjuntos de reglas para pasar de cadenas binarias de bytes (como `0110100001101001`) a caracteres que forman texto legible (como "hi").
- Hay muchas. Si se lee un texto con una codificación distinta de la original, sale texto revuelto llamado **mojibake** (se pronuncia "mo-gui-ba-kei").
- También pueden aparecer caracteres "desconocidos" (`�`): es lo que se imprime cuando no hay correspondencia entre un byte y un carácter de la codificación que se está usando.
- Los desajustes son menos comunes que antes, pero siguen siendo un problema. La codificación principal que hay que conocer es **UTF-8**.

> **Regla:** UTF-8 es _la_ codificación estándar de texto. Todo el código Python está en UTF-8 y, idealmente, todos los datos también. Los problemas llegan cuando no lo están.

En Python 3 (los cuadernos de Kaggle solo usan Python 3) hay dos tipos de datos para trabajar con texto:

| Tipo    | Qué es                      |
| ------- | --------------------------- |
| `str`   | cadena de texto (lo normal) |
| `bytes` | secuencia de enteros        |

```python
before = "This is the euro symbol: €"
type(before)                                    # str

after = before.encode("utf-8", errors="replace")
type(after)                                     # bytes
after                                           # b'This is the euro symbol: \xe2\x82\xac'

print(after.decode("utf-8"))                    # This is the euro symbol: €
```

- Un objeto `bytes` se muestra con una `b` delante porque se imprime como si fueran caracteres en ASCII (una codificación antigua que no sirve para otros idiomas que no sean el inglés). El símbolo del euro se ve como `\xe2\x82\xac`.
- Para convertir los bytes de vuelta a cadena hay que usar la codificación correcta. Con otra da error:

```python
print(after.decode("ascii"))
# UnicodeDecodeError: 'ascii' codec can't decode byte 0xe2 in position 25: ordinal not in range(128)
```

Analogía del tutorial: las codificaciones son como formas de grabar música (CD, cinta de casete, 8 pistas). La música suena más o menos igual, pero hay que usar el reproductor adecuado: un casete en un reproductor de CD no funciona.

También hay problemas al pasar de cadena a bytes con la codificación equivocada. Las cadenas son UTF-8 por defecto en Python 3. Si se codifica a ASCII con `errors="replace"`, los caracteres que ASCII no soporta se sustituyen por el carácter desconocido, y al volver a convertir no hay forma de saber cuál era el original:

```python
before = "This is the euro symbol: €"
after = before.encode("ascii", errors="replace")
print(after.decode("ascii"))                    # This is the euro symbol: ?
```

> **Regla:** hay que evitarlo. Es mucho mejor convertir todo el texto a UTF-8 cuanto antes y mantenerlo así. El mejor momento para convertir una entrada que no es UTF-8 es **al leer el archivo**.

### 2.3 Leer archivos con problemas de codificación

La mayoría de los archivos estarán en UTF-8, que es lo que Python espera por defecto. A veces sale un error como este:

```python
# leer un archivo que no está en UTF-8
kickstarter_2016 = pd.read_csv("../input/kickstarter-projects/ks-projects-201612.csv")
# UnicodeDecodeError: 'utf-8' codec can't decode byte 0x99 in position 7955: invalid start byte
```

- Es el mismo `UnicodeDecodeError` de antes: el archivo no es realmente UTF-8, pero no se sabe cuál es su codificación.
- Una forma es probar varias codificaciones. Una forma mejor es usar el módulo **`charset_normalizer`** para adivinarla. No es 100 % seguro, pero suele ser más rápido que probar a ciegas.
- Se miran solo los primeros diez mil bytes: suele bastar y es mucho más rápido que leer todo el archivo. Además, según el tutorial, por el mensaje de error el primer problema es el undécimo carácter, así que basta mirar el principio del archivo.

```python
# mirar los primeros diez mil bytes para adivinar la codificación
with open("../input/kickstarter-projects/ks-projects-201801.csv", 'rb') as rawdata:
    result = charset_normalizer.detect(rawdata.read(10000))

# ver qué codificación podría ser
print(result)
```

- El texto del tutorial dice que `charset_normalizer` tiene un 73 % de confianza en que la codificación correcta es "Windows-1252". El resultado que muestra la propia página (`'utf-8'`, confianza 1.0) no coincide con ese texto.

```python
# leer el archivo con la codificación detectada
kickstarter_2016 = pd.read_csv("../input/kickstarter-projects/ks-projects-201612.csv",
                               encoding='Windows-1252')
kickstarter_2016.head()
```

- Funcionó: el archivo se lee sin problemas (con un aviso sobre tipos de datos) y las primeras filas se ven bien.

> **Qué pasa si la codificación que adivina `charset_normalizer` no es correcta:** es básicamente un "adivinador sofisticado", así que a veces se equivoca. Se puede probar a mirar más o menos del archivo para ver si da un resultado distinto y probar con ese.

### 2.4 Guardar archivos con codificación UTF-8

Una vez conseguido el archivo en UTF-8, lo más fácil es guardarlo en UTF-8. Como UTF-8 es la codificación estándar de Python, al guardar un archivo se guarda en UTF-8 por defecto:

```python
# guardar el archivo (se guarda en UTF-8 por defecto)
kickstarter_2016.to_csv("ks-projects-201801-utf8.csv")
```

## 3. Resumen rápido

| Situación                           | Qué hacer                                              |
| ----------------------------------- | ------------------------------------------------------ |
| `UnicodeDecodeError` al leer un CSV | El archivo no está en UTF-8: averiguar su codificación |
| No sé qué codificación tiene        | `charset_normalizer.detect(rawdata.read(10000))`       |
| Ya sé la codificación               | `pd.read_csv(..., encoding='Windows-1252')`            |
| Quiero conservarlo bien             | `to_csv(...)`: se guarda en UTF-8 por defecto          |

## 4. Mis ejercicios

Ejercicio "Character Encodings" (tiroteos policiales en EE. UU.), comprobado con `check()`:

```python
# Pasar una cadena en bytes de big5-tw a UTF-8
new_entry = sample_entry.decode('big5-tw').encode('utf-8')

# Leer el archivo con la codificación correcta
police_killings = pd.read_csv('../input/fatal-police-shootings-in-the-us/PoliceKillingsUS.csv',
                              encoding='Windows-1252')

# Guardarlo (en UTF-8 por defecto)
police_killings.to_csv('my_file.csv')
```

## 5. Dudas

- En el texto del tutorial, el resultado de `charset_normalizer` (`utf-8`, 1.0) no coincide con lo que dice después (Windows-1252, 73 %).
