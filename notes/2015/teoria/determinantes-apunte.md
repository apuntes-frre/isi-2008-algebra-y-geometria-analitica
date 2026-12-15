# Determinantes (apunte)

> Transcripción de `Teoría Determinantes.pdf` (8 páginas), apunte de la Unidad 3
> de Álgebra y Geometría Analítica de la UTN FRRe. Cada página lleva el
> encabezado «ÁLGEBRA Y GEOMETRÍA ANALÍTICA» y el pie «Prof. Carmen Graciela Del
> Valle» con su número; no imprime año. Las fórmulas (Cambria Math) y el ejemplo
> de la regla de Sarrus de la página 2, que el original trae como imagen, se
> transcriben como fórmulas; las dos figuras de Sarrus se conservan. El archivo
> `Teoría Determinantes.docx` tiene el mismo texto, sin las fórmulas, y no se
> transcribe por separado.
> [Procedencia y revisión](../../../resources/2015/fuentes.md).

<!-- Página 1 -->

## Determinante

Determinante es toda función que asigna a cada matriz cuadrada un escalar
llamado determinante de la matriz.

El determinante de una matriz cuadrada es un número que se obtiene a partir de
los elementos de la matriz.

## Determinantes de primer orden

Si la matriz es de 1x1, el determinante es igual al único elemento de dicha
matriz

## Determinantes de segundo orden

Dada una matriz de orden dos

```math
A = \begin{pmatrix} a_{11} & a_{12}
\\ a_{21} & a_{22} \end{pmatrix}
```

se llama determinante de la matriz al número que se obtiene así:
$`a_{11} . a_{22} - a_{21} . a_{12}`$.

Se representa det(A) ó $`|A|`$.

<ins>Ejemplo</ins>

```math
A = \begin{pmatrix} 3 & 4
\\ 2 & 5 \end{pmatrix} \qquad \det(A) = 3.5 - 2.4 = 15 - 8 = 7
```

## Determinantes de tercer orden

Sea A una matriz cuadrada de orden 3, se llama determinante de A al número que
se obtiene aplicando la **Regla de Sarrus**.

**Observación: La regla de Sarrus es válida únicamente para determinantes de
orden 3**

<ins>**REGLA DE SARRUS :**</ins> El valor del determinante se obtiene mediante
la suma de tres productos a los que se les resta la suma de otros tres
productos.

Los términos que se suman están formados por el producto de los elementos de la
**diagonal principal** y los productos de los elementos de las **diagonales
paralelas** con su correspondiente **vértice opuesto**.

<!-- Página 2 -->

![Regla de Sarrus, términos que se suman: A igual al determinante de a11 a12 a13, a21 a22 a23, a31 a32 a33, con la diagonal principal y las diagonales paralelas marcadas](../../../resources/2015/determinantes-apunte/pag-02-sarrus-terminos-que-se-suman.png)

Los términos que se restan están formados por los productos de los elementos de
la **diagonal secundaria** y los productos de los elementos de las **diagonales
paralelas** con su correspondiente **vértice opuesto**.

![Regla de Sarrus, términos que se restan: A igual al determinante de a11 a12 a13, a21 a22 a23, a31 a32 a33, con la diagonal secundaria y las diagonales paralelas marcadas](../../../resources/2015/determinantes-apunte/pag-02-sarrus-terminos-que-se-restan.png)

<strong>Ejemplo</strong>

```math
\begin{vmatrix} 1 & 2 & 3
\\ 1 & 1 & -1
\\ 2 & 0 & 5 \end{vmatrix} = 1 \cdot 1 \cdot 5 + 2 \cdot (-1) \cdot 2 + 3 \cdot 1 \cdot 0 - 3 \cdot 1 \cdot 2 - 2 \cdot 1 \cdot 5 - 1 \cdot 0 \cdot (-1) =
```

```math
= 5 - 4 + 0 - 6 - 10 + 0 = -15
```

## Definicion axiomatica de determinante

Se llama determinante de la matriz A a la función de los vectores columna de
dicha matriz que satisface los siguientes axiomas:

```math
A_1)\ D(A_1\ A_2\ \ldots\ A_j^{`}+A_j^{``}\ \ldots A_n) = D(A_1\ A_2\ \ldots\ A_j^{`}\ \ldots A_n) + D(A_1\ A_2\ \ldots\ A_j^{``}\ \ldots A_n)
```

```math
A_2)\ D(A_1\ A_2\ \ldots\ \alpha A_j\ \ldots A_n) = \alpha D(A_1\ A_2\ \ldots\ A_j\ \ldots A_n) \qquad \text{donde } \alpha \text{ es un escalar}
```

```math
A_3)\ D(A_1\ A_2\ \ldots\ A_j\ \ldots A_k\ \ldots A_n) = -D(A_1\ A_2\ \ldots A_k\ \ldots A_j\ \ldots A_n)
```

```math
A_4)\ D(I) = 1
```

## Propiedades que se deducen de los axiomas

Estas propiedades son generales para determinantes de cualquier orden.

1\) *El determinante no varía si se traspone la matriz.* Es decir:
$`\det A = \det A^T`$. (Esta propiedad permite enunciar las demás sólo para
filas o columnas).

<!-- Página 3 -->

2\) *Si dos columnas son iguales el determinante vale cero.*

*Demostramos: suponemos que las columnas iguales son* $`A_j = A_k`$ *.*

```math
D(A_1\ A_2\ \ldots\ A_j\ \ldots A_k\ \ldots A_n) = -D(A_1\ A_2\ \ldots A_k\ \ldots A_j\ \ldots A_n)
```

por el axioma A<sub>3</sub>

$`D(A) = - D(A)`$ , como el único número que es igual a su opuesto es el cero,
concluimos que si dos columnas son iguales el determinante es cero.

3\) *Si una columna es nula, el determinante es nulo.*

4\) *El determinante no varía si a una columna se le suma una combinación lineal
de las restantes (n-1) columnas.*

5\) *Si en un determinante las columnas son Linealmente dependientes el
determinante es nulo.*

6\) *Sean las matrices cuadradas A y B de orden n*

<em>D( A. B ) = D(A) . D( B)</em>

7\) *Si una matriz cuadrada es triangular (superior o inferior) su determinante
es igual al producto de los elementos de su diagonal principal.*

## Menor complementario del elemento a<sub>ij</sub>

Sea A una matriz cuadrada de orden nxn. Se llama menor complementario del
elemento a<sub>ij</sub> al determinante de la matriz de orden (n-1) x(n-1) que
se obtiene de A eliminando la fila i y la columna j.

Se indica M<sub>ij</sub>

```math
A = \begin{pmatrix} a_{11} & a_{12} & a_{13}
\\ a_{21} & a_{22} & a_{23}
\\ a_{31} & a_{32} & a_{33} \end{pmatrix}
```

Los menores complementarios de la columna 1 serán

```math
M_{11} = \begin{vmatrix} a_{22} & a_{23} \\ a_{32} & a_{33} \end{vmatrix} \qquad M_{21} = \begin{vmatrix} a_{12} & a_{13} \\ a_{32} & a_{33} \end{vmatrix} \qquad M_{31} = \begin{vmatrix} a_{12} & a_{13} \\ a_{22} & a_{23} \end{vmatrix}
```

<ins>Actividad 1:</ins> Hallar los menores complementarios de la primera columna
de la matriz A

```math
A = \begin{pmatrix} 1 & 2 & 3
\\ 1 & 1 & -1
\\ 2 & 0 & 5 \end{pmatrix}
```

Rta: M<sub>11</sub> = 5 , M<sub>21</sub> = 10 , M<sub>31</sub> = -5

## Cofactor o adjunto del elemento a<sub>ij</sub>

Sea A una matriz cuadrada de orden nxn. El cofactor o adjunto A<sub>ij</sub> de
A esta dado por :

<!-- Página 4 -->

```math
A_{ij} = (-1)^{i+j} . M_{ij}
```

Si i + j es par: A<sub>ij</sub> = M<sub>ij</sub>

Si i + j es impar: A<sub>ij</sub> = - M<sub>ij</sub>

<ins>Actividad 2:</ins> Hallar los adjuntos de la primera columna de la matriz A
de la actividad anterior.

Rta: A<sub>11</sub> = 5 , A<sub>21</sub> = -10 , A<sub>31</sub> = -5

## Desarrollo de un determinante por los elementos de una linea

El determinante de una matriz cuadrada de orden nx n es igual a la suma de los
productos de los elementos de una línea (fila o columna) cualquiera por sus
adjuntos respectivos.

```math
\mathrm{Det}(A) = a_{i1} . A_{i1} + a_{i2} . A_{i2} + \ldots + a_{in} . A_{in} = \sum_{j=1}^{n} a_{ij} . A_{ij}
```

Desarrollo de un determinante por los elementos de la fila i.

O también

```math
\mathrm{Det}(A) = a_{1j} . A_{1j} + a_{2j} . A_{2j} + \ldots + a_{nj} . A_{nj} = \sum_{i=1}^{n} a_{ij} . A_{ij}
```

Desarrollo de un determinante por los elementos de la columna j.

Observación: Mediante el desarrollo de un determinante por los elementos de una
línea podemos hallar el valor de cualquier determinante cualquiera sea el orden.

<ins>Actividad 3:</ins> Hallar el valor del determinante de la matriz A de la
actividad anterior:

a) Desarrollándolo por la primera columna.

b) Desarrollándolo por la tercera fila.

## Más propiedades de los determinantes

8\) *En todo determinante la suma de los productos de los elementos de una línea
por los adjuntos de una paralela es nula.*

9\) *Si todos los elementos de una línea son nulos excepto uno de ellos, el
determinante es igual al producto del elemento no nulo por su correspondiente
adjunto.*

<ins>Actividad 4:</ins> Dado el determinante:

```math
\begin{vmatrix} 2 & -3 & 0 & 1
\\ 5 & 4 & 2 & 0
\\ 1 & -1 & 0 & 3
\\ -2 & 1 & 0 & 0 \end{vmatrix}
```

a) ¿Qué línea conviene elegir para desarrollarlo?

b) Resolverlo

Rta: - 22

<!-- Página 5 -->

## Matriz adjunta

Definición: Dada una matriz A **cuadrada** se llama adjunta de A a la matriz que
se obtiene reemplazando cada elemento de la transpuesta de A por su adjunto.

Sea la matriz cuadrada

```math
A = \begin{pmatrix} a_{11} & a_{12} & \ldots & a_{1n}
\\ a_{21} & a_{22} & \ldots & a_{2n}
\\ \ldots & \ldots & \ldots & \ldots
\\ a_{n1} & a_{n2} & \ldots & a_{nn} \end{pmatrix} \Rightarrow \mathit{Adj}\ A = \begin{pmatrix} A_{11} & A_{21} & \ldots & A_{n1}
\\ A_{12} & A_{22} & \ldots & A_{n2}
\\ \ldots & \ldots & \ldots & \ldots
\\ A_{1n} & A_{2n} & \ldots & A_{nn} \end{pmatrix}
```

<ins>**Actividad 1:**</ins> **Hallar la Adjunta de**

```math
A = \begin{pmatrix} 1 & 0 & 1
\\ 2 & 1 & 0
\\ 1 & 3 & 2 \end{pmatrix} \qquad \text{Rta: } \begin{pmatrix} 2 & 3 & -1
\\ -4 & 1 & 2
\\ 5 & -3 & 1 \end{pmatrix}
```

<ins>**Propiedad de la matriz adjunta:**</ins> El producto de una matriz
cuadrada por su adjunta es igual al determinante de dicha matriz por la matriz
identidad.

```math
\forall A \in M^{nxn} : A . \mathit{Adj}\ A = |A| . I
```

Demostración: Multiplicamos A. adj A:

```math
\begin{array}{c|c}
A . \mathit{Adj}\ A & \begin{pmatrix} A_{11} & A_{21} & \ldots & A_{n1}
\\ A_{12} & A_{22} & \ldots & A_{n2}
\\ \ldots & \ldots & \ldots & \ldots
\\ A_{1n} & A_{2n} & \ldots & A_{nn} \end{pmatrix}
\\ \hline
\begin{pmatrix} a_{11} & a_{12} & \ldots & a_{1n}
\\ a_{21} & a_{22} & \ldots & a_{2n}
\\ \ldots & \ldots & \ldots & \ldots
\\ a_{n1} & a_{n2} & \ldots & a_{nn} \end{pmatrix} & \begin{pmatrix} |A| & 0 & \ldots & 0
\\ 0 & |A| & \ldots & 0
\\ \ldots & \ldots & \ldots & \ldots
\\ 0 & 0 & \ldots & |A| \end{pmatrix}
\end{array}
```

Observemos que:

- ✓ Al multiplicar la primera fila de A por la primera columna de Adj A
  obtenemos:

  $`a_{11} A_{11} + a_{12} A_{12} + \ldots + a_{1n} A_{1n} = |A|`$ por ser el
  desarrollo del det. A por la primera fila.

- ✓ Al multiplicar la primera fila de A por la segunda columna de Adj A
  obtenemos:

  $`a_{11} A_{21} + a_{12} A_{22} + \ldots + a_{1n} A_{2n} = 0`$ por ser la suma
  de los productos de los elementos de una línea por los adjuntos de una
  paralela ( Propiedad 8 de determinantes).

<!-- Página 6 -->

En forma análoga se obtienen el resto de los elementos de A. Adj A

Además:

```math
\begin{pmatrix} |A| & 0 & \ldots & 0
\\ 0 & |A| & \ldots & 0
\\ \ldots & \ldots & \ldots & \ldots
\\ 0 & 0 & \ldots & |A| \end{pmatrix} = |A| . I
```

Podemos afirmar entonces que:

```math
A . \mathit{Adj}\ A = |A| . I
```

<ins>Actividad 2:</ins> verificar la propiedad demostrada para la matriz de la
actividad anterior.

## Matriz inversa

Definición: Si A es una matriz cuadrada de orden nxn , la inversa de A es una
matriz llamada A<sup>-1</sup> de orden nxn que cumple la siguiente propiedad:

```math
A . A^{-1} = A^{-1} . A = I
```

Donde I es la matriz identidad de orden nxn.

Si existe A<sup>-1</sup> , se dice que la matriz A es invertible o no singular.
Si una matriz A no tiene inversa se llama no invertible o singular.

Una condición necesaria y suficiente para que una matriz A sea invertible es que
su determinante sea distinto de cero.

PROPIEDADES:

1\) La inversa de una matriz es única.

Demostración: Suponemos que existen dos matrices B y C que son inversas de A

Si B es inversa de A: A.B=B.A = I (1)

Si C es inversa de A: A.C=C.A = I (2)

Vamos a probar que B=C

B=B.I por prop. de matriz identidad

B=B.(A.C) por (2)

B=(B.A).C por prop. asociativa

B=I.C por (1)

B=C por prop. de matriz identidad

Queda demostrado entonces que si existen dos matrices inversas de A, estas son
iguales.

<!-- Página 7 -->

2\) Si A es una matriz invertible, entonces A<sup>-1</sup> es invertible y :

```math
(A^{-1})^{-1} = A
```

3\) Si A es una matriz invertible, entonces A<sup>t</sup> es invertible y :

```math
(A^t)^{-1} = (A^{-1})^t
```

4\) Si A y B son matrices invertibles del mismo orden, entonces A.B es invertible
y :

```math
(A.B)^{-1} = B^{-1} . A^{-1}
```

5\) Si A es una matriz invertible y c es un escalar distinto de cero, entonces
c.A es una matriz invertible y:

```math
(c.A)^{-1} = \frac{1}{c} . A^{-1}
```

6\) Si A es una matriz invertible, entonces A<sup>n</sup> es invertible para
todos los enteros no negativos n y :

```math
(A^n)^{-1} = (A^{-1})^n
```

<ins>Actividad 3:</ins> Demostrar las propiedades 2) y 4) .

Sugerencia: Consultar el texto Algebra Lineal de David Poole.pag 166.

## Cálculo de la matriz inversa utilizando la matriz adjunta

Sabemos que por propiedad de la matriz adjunta:

```math
A . \mathit{Adj}\ A = |A| . I
```

Dividimos esta igualdad por $`|A|`$ que es distinto de cero

```math
\frac{A . \mathit{Adj} A}{|A|} = \frac{|A| . I}{|A|}
```

```math
\frac{A . \mathit{Adj} A}{|A|} = I
```

Por definición de matriz inversa: $`A . A^{-1} = I`$

Como la inversa es única:

```math
A^{-1} = \frac{\mathit{Adj} A}{|A|}
```

<ins>Actividad 4:</ins> Calcular la inversa de la matriz A de la actividad
1.Verificar que A.A<sup>-1</sup> =I

<!-- Página 8 -->

<ins>Actividad 5:</ins> Ingresar al siguiente sitio de internet donde se explica
otro método para hallar la inversa de una matriz:
<http://www.youtube.com/watch?v=dD3EgWBAI-I&feature=related>

## Notas sobre el original

Se conservaron sin corregir:

- Los títulos del original están en mayúsculas; se transcriben con mayúscula
  inicial. Dos de ellos no llevan tilde en el original y se conservaron así
  («DEFINICION AXIOMATICA DE DETERMINANTE» y «… DE UNA LINEA»). El título
  «DETERMINANTES DE TERCER ORDEN.» termina con un punto, que no se reproduce.
- Página 1: tras la matriz del determinante de segundo orden, el texto sigue con
  «, se llama determinante…»; la coma no se reproduce porque la matriz quedó en
  un bloque aparte.
- Página 2: en los axiomas, «An» se imprime sin subíndice (A1 y A2 sí lo
  llevan); se transcribe `A_n`. Las marcas sobre A<sub>j</sub> del axioma 1 son
  un acento grave y dos acentos graves (U+0060), que se conservan como tales.
- Página 3: «esta dado por» (sin tilde) y «Linealmente» con mayúscula.
- Página 5: la numeración de las actividades vuelve a empezar en «Matriz
  adjunta» (1 a 5, hasta la página 8), después de las actividades 1 a 4 de los
  determinantes.
- Página 7: en la actividad 4, «1.Verificar» sin espacio.
- Página 8: contiene solo la actividad 5; la dirección de YouTube se parte en
  dos renglones en el original («…dD3EgWBAI-» / «I&feature=related»).
