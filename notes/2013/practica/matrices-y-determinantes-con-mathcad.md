# Matrices y determinantes con Mathcad

> Transcripción de `1-Mat-Hoja1,2,3.rtf` (4 páginas según LibreOffice), guía de
> la cátedra de Álgebra y Geometría Analítica sobre el uso del programa Mathcad.
> El encabezado de las páginas dice «U.T.N.– F.R. Resistencia — CATEDRA ALGEBRA
> Y GEOMETRIA ANALITICA — Uso de la Herramienta informática - Programa Mathcad»
> y el pie, «Ing. Mattei – V 2013 - Mathcad 14».
> [Procedencia y revisión](../../../resources/2013/fuentes.md).

## Tema: matrices y determinantes

### 1- Operaciones con matrices

Para introducir una matriz utilizamos en la Barra de Menu: pulsamos VIEW y luego
desplegamos TOOLBARS y allí MATH nos queda el símbolo:

![Barra de menú y de herramientas de Mathcad, paleta Math y paleta Matrix](../../../resources/2013/matrices-y-determinantes-con-mathcad/barra-de-herramientas-y-paletas.png)

Dentro de Math clickeamos el símbolo de matriz. Volvemos a hacer click en matriz
y nos pide el número de filas y columnas las cuales ingresamos en nuestro caso 3
y 3 y nos quedan los espacios para que nosotros llenemos con los valores de
nuestra matriz.

```math
\begin{pmatrix}
\blacksquare & \blacksquare & \blacksquare
\\ \blacksquare & \blacksquare & \blacksquare
\\ \blacksquare & \blacksquare & \blacksquare
\end{pmatrix}
```

Por ejemplo definimos las matrices A y B para luego hacer operaciones con ellas,
recuerde que si quiero borrar un valor mal ingresado debo poner el mause sobre
el hasta que la linea azul me indique que estoy posicionado y luego borro, si
quiero borrar toda la matriz me posiciono al final y cuando quedó marcada toda
la matriz suprimo. Para definir cada matriz escribo A y luego : y aparece el
símbolo := que significa que le asigno a “A” lo que sigue a continuación en mi
caso una matriz y alli hago click sobre el símbolo matríz y cargo rows=3 y
columns=3. Para pasar de un valor a otro dentro de la matriz uso las teclas tab
o flechas, ingresamos A y B:

```math
A := \begin{pmatrix}
-1 & 2 & -6
\\ 4 & 0 & 11
\\ 12 & -9 & 16
\end{pmatrix}
\qquad
B := \begin{pmatrix}
-11 & 10 & 1
\\ 0 & -5 & 15
\\ -7 & 8 & 3
\end{pmatrix}
```

### Producto de matrices

Para calcular A x B tipeamos A\*B=, calculamos el producto de las matrices
definidas anteriormente:

```math
A \cdot B = \begin{pmatrix}
53 & -68 & 11
\\ -121 & 128 & 37
\\ -244 & 293 & -75
\end{pmatrix}
```

### Matriz traspuesta

En la paleta de Matrix tenemos el símbolo de Matriz traspuesta M<sup>-T</sup> ,
ingresamos el nombre de la matriz luego vamos a la paleta

```math
A^{T} = \begin{pmatrix}
-1 & 4 & 12
\\ 2 & 0 & -9
\\ -6 & 11 & 16
\end{pmatrix}
\qquad
B^{T} = \begin{pmatrix}
-11 & 0 & -7
\\ 10 & -5 & 8
\\ 1 & 15 & 3
\end{pmatrix}
```

```math
(A \cdot B)^{T} = \begin{pmatrix}
53 & -121 & -244
\\ -68 & 128 & 293
\\ 11 & 37 & -75
\end{pmatrix}
\qquad
B^{T} \cdot A^{T} = \begin{pmatrix}
53 & -121 & -244
\\ -68 & 128 & 293
\\ 11 & 37 & -75
\end{pmatrix}
```

Se verifica la propiedad del producto

### Potencia de una matriz

En la paleta de Calculator tenemos el símbolo X<sup>y</sup> ingresando el nombre
de la Matriz y clikeamos ese símbolo y el exponente

```math
A^{4} = \begin{pmatrix}
833 & 152 & 6.408 \times 10^{3}
\\ 2.176 \times 10^{3} & -3.303 \times 10^{3} & -9.616 \times 10^{3}
\\ -1.219 \times 10^{4} & 8.208 \times 10^{3} & -2.081 \times 10^{4}
\end{pmatrix}
```

### Matriz inversa

En la paleta de Math tenemos el símbolo de Matriz inversa X<sup>-1</sup>
clickeamos y luego ingresamos el nombre de la Matriz

Sea la Matriz

```math
A := \begin{pmatrix}
-1 & 2 & -5
\\ 20 & -8 & 13
\\ 0 & 4 & -7
\end{pmatrix}
```

Mediante la paleta definimos:

```math
A^{-1} = \begin{pmatrix}
-0.03 & 0.05 & 0.11
\\ -1.13 & -0.06 & 0.7
\\ -0.65 & -0.03 & 0.26
\end{pmatrix}
```

Verificamos haciendo los productos:

```math
A \cdot A^{-1} = \begin{pmatrix}
1 & 0 & 0
\\ 0 & 1 & 0
\\ 0 & 0 & 1
\end{pmatrix}
\quad \text{también} \quad
A^{-1} \cdot A = \begin{pmatrix}
1 & 0 & 0
\\ 0 & 1 & 0
\\ 0 & 0 & 1
\end{pmatrix}
```

### Matriz adjunta

Teniendo en cuenta la expresión de la Matriz Inversa despejamos la Adjunta

A<sup>-1</sup>= Adj A / |A|   donde   Adj A = A<sup>-1</sup> x | A |

Calculamos la Adjunta de A

```math
\mathrm{AdjA} := A^{-1} \cdot |A|
```

Adj A . A =

```math
\begin{pmatrix}
4 & -6 & -14
\\ 14 \; 0 & 7 & -87
\\ 80 & 4 & -32
\end{pmatrix}
```

Recordamos un producto singular:

```math
A \cdot \mathrm{AdjA} = \begin{pmatrix}
-124 & 0 & 0
\\ -0 & -124 & 0
\\ 0 & 0 & -124
\end{pmatrix}
```

Verificamos:

```math
A \cdot \frac{\mathrm{AdjA}}{|A|} = \begin{pmatrix}
1 & 0 & 0
\\ 0 & 1 & 0
\\ 0 & 0 & 1
\end{pmatrix}
```

## Notas sobre el original

- Se conservan las erratas: «Menu», «mause», «linea», «alli», «matríz» y
  «clikeamos».
- La matriz que sigue a «Adj A . A =» no es ese producto: sus valores
  corresponden a la adjunta de A, y el producto aparece después como A · AdjA.
  El primer elemento de su segunda fila está escrito «14 0», con un espacio; por
  el resto de la guía corresponde a 140.
- El cero «-0» de la segunda fila de A · AdjA está así en el original.
- La letra A designa primero la matriz del producto y la potencia y, desde
  «Matriz inversa», otra matriz.
- Los cuadros de las páginas 2 a 4 están posicionados de forma libre; el orden
  de lectura se reconstruyó con sus coordenadas en el RTF.
