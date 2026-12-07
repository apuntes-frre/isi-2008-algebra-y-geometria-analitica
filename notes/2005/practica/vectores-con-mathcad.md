# Vectores con Mathcad

> Transcripción de `7-vect hoja 14,15.rtf` (2 páginas según LibreOffice), guía
> de la cátedra de Álgebra y Geometría Analítica sobre el uso del programa
> Mathcad. El encabezado de las páginas dice «U.T.N.– F.R. Resistencia — CATEDRA
> ALGEBRA Y GEOMETRIA ANALITICA — Uso de la Herramienta informática - Programa
> Mathcad». No imprime autor ni año.
> [Procedencia y revisión](../../../resources/2005/fuentes.md).

## Vectores

El programa permite hacer operaciones con vectores. Primeramente veremos como se
crea un vector. Una manera es por sus componentes (x<sub>0</sub> ; x<sub>1</sub>
; …; x<sub>n</sub>) , llamamos "i" al subíndice:

```math
i := 0 \,..\, 4
```

```math
x_i := \begin{array}{|r|}
\hline
-6 \\
\hline
3 \\
\hline
5 \\
\hline
0 \\
\hline
2 \\
\hline
\end{array}
\qquad
x = \begin{pmatrix}
-6 \\
3 \\
5 \\
0 \\
2
\end{pmatrix}
```

Primero indicamos para el subíndice **“i”** los valores entre los que varía, de
acuerdo a la cantidad de componentes en nuestro caso de 0 a 4 (tener en cuenta
subíndice que el contador comienza desde cero, por ello x<sub>0</sub>= -6, si
deseo que comience en 1, debo modificar en Math→options→ array Origins **poner
1**). Seguimos con el ejemplo ponemos **i** luego **=:** y los valores 0..4
tener en cuenta que **“..” lo hacemos con** ;. Luego ponemos **x<sub>i</sub>**
el subíndice lo hacemos con **altGr \[ y vamos tipeando las componentes
separadas por coma** y se va generando la lista que vemos separadas por cuadros
luego ponemos x= y aparece el vector con todas sus componentes.

Si queremos conocer entre los valores que varía el subíndice usamos la sentencia
**last(x)** en el caso de x nos dará 4 (varía entre cero y cuatro) si queremos
conocer la cantidad de componentes de un vector usamos la sentencia **length
(x)**

```math
\mathrm{last}(x) = 4
\qquad
\mathrm{length}(x) = 5
```

**Otra forma** de ingresar un vector es a través de la sentencia de las
matrices, como una Matriz de una columna y tantas filas como componentes tenga
el vector, en nuestro caso sería clic en la paleta de matriz y poner Rows= 5
Columns= 1

```math
v := \begin{pmatrix}
-1 \\
5 \\
-7 \\
8 \\
6
\end{pmatrix}
\qquad
u := \begin{pmatrix}
-2 \\
4 \\
1 \\
0 \\
-7
\end{pmatrix}
```

## Operaciones con vectores

### Suma y resta de Vectores

Directamente tipeamos los nombres de los vectores, que deberán tener igual
número de componentes y el signo + o - y luego =

```math
v + u = \begin{pmatrix}
-3 \\
9 \\
-6 \\
8 \\
-1
\end{pmatrix}
\qquad
v - u = \begin{pmatrix}
1 \\
1 \\
-8 \\
8 \\
13
\end{pmatrix}
```

### Producto Escalar de Vectores

```math
v \cdot u = -27
```

si desarrollamos por componentes quedaría:

```math
-1 \cdot (-2) + 5 \cdot 4 + (-7) \cdot 1 + 8 \cdot 0 + 6 \cdot (-7) = -27
```

### Producto Vectorial de Vectores

Definimos para hacer los cálculos los siguientes vectores

```math
i := \begin{pmatrix}
1 \\
0 \\
0
\end{pmatrix}
\qquad
j := \begin{pmatrix}
0 \\
1 \\
0
\end{pmatrix}
\qquad
k := \begin{pmatrix}
0 \\
0 \\
1
\end{pmatrix}
```

```math
w := 5 \cdot i - 3 \cdot j + 10 \cdot k
```

```math
s := -i + 5 \cdot j - 7 \cdot k
```

el símbolo del producto lo obtenemos de la **paleta Matrix** donde esta ***x***
x ***y*** con el hacemos el producto vectorial de w x s

```math
\vec{w} \times \vec{s} = \begin{pmatrix}
-29 \\
25 \\
22
\end{pmatrix}
```

Aquí obtenemos el valor del Producto Vectorial

Recordamos que haciendo el producto vectorial entre los vectores fundamentales
que definimos anteriormente obtenemos el vector fundamental perpendicular

```math
\vec{i} \times \vec{j} = \begin{pmatrix}
0 \\
0 \\
1
\end{pmatrix}
\qquad
\vec{j} \times \vec{k} = \begin{pmatrix}
1 \\
0 \\
0
\end{pmatrix}
\qquad
\vec{k} \times \vec{i} = \begin{pmatrix}
0 \\
1 \\
0
\end{pmatrix}
```

Observar como este producto no es conmutativo ya que varía el signo

```math
\vec{j} \times \vec{i} = \begin{pmatrix}
0 \\
0 \\
-1
\end{pmatrix}
\qquad
\vec{k} \times \vec{j} = \begin{pmatrix}
-1 \\
0 \\
0
\end{pmatrix}
\qquad
\vec{i} \times \vec{k} = \begin{pmatrix}
0 \\
-1 \\
0
\end{pmatrix}
```

### Módulo de un vector

```math
\vec{w} = \begin{pmatrix}
5 \\
-3 \\
10
\end{pmatrix}
\qquad
\vec{s} = \begin{pmatrix}
-1 \\
5 \\
-7
\end{pmatrix}
```

Usando el comando que para el cálculo del Determinante de una Matriz que esta en
la paleta Math

```math
|s| = 8.66
\qquad
|w| = 11.576
```

Verificamos módulo w = ( 5² + -3² +10²)<sup>1/2</sup> = 11,5758 verifica

## Notas sobre el original

- El texto indica escribir «=:» para asignar el rango; el símbolo que muestra
  Mathcad es «:=».
- En la verificación del módulo, «-3²» está escrito sin paréntesis; la cuenta
  que da 11,5758 usa (−3)².
- Se conservan «como se crea», «tener en cuenta subíndice», «esta» sin tilde y
  «con el hacemos».
