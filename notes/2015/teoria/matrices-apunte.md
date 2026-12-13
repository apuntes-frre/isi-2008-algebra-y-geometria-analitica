# Matrices (apunte)

> Transcripción de `U  2 MATRICES.pdf` (11 páginas), apunte de la Unidad 2 de
> Álgebra y Geometría Analítica de la UTN FRRe. Cada página lleva el encabezado
> «UTN- FRRe- Álgebra y Geometría Analítica» y su número; no imprime autor ni
> año. Los ejemplos que el original trae como imágenes se transcriben como
> fórmulas. La tabla «Tipo de matriz / Definición / Ejemplo» (páginas 2 a 4) se
> presenta como un apartado por fila, con la definición y luego el ejemplo.
> [Procedencia y revisión](../../../resources/2015/fuentes.md).

<!-- Página 1 -->

## Matrices

Las matrices se utilizan en el cálculo numérico, en la resolución de sistemas de
ecuaciones lineales y de diversos problemas.

Además de su utilidad para el estudio de sistemas de ecuaciones lineales, las
matrices aparecen de forma natural en geometría, estadística, economía,
informática, física, etc...

La utilización de matrices constituye actualmente una parte esencial de los
lenguajes de programación, ya que la mayoría de los datos se introducen en los
ordenadores como tablas organizadas en filas y columnas: hojas de cálculo, bases
de datos,...etc.

## Concepto de matriz

Cuando necesitamos presentar alguna información que requiera el uso de tablas o
cuadros necesitaremos una nueva herramienta matemática: Las matrices.

Una matriz de clase “mxn” es un arreglo rectangular de “m.n” números reales
ordenados en “m” renglones ( o filas) y “n” columnas.

El orden o clase de una matriz también se denomina <ins>dimensión</ins> o
<ins>tamaño</ins>, siendo m y n números naturales.

Las matrices se denotan con letras mayúsculas: A, B, C, y los elementos de las
mismas con letras minúsculas y subíndices que indican el lugar ocupado: a, b, c,
Un elemento genérico que ocupe la fila i y la columna j se escribe
a<sub>ij</sub>.

Si el elemento genérico aparece entre paréntesis representa a toda la matriz :

A = (a<sub>ij</sub>)

```math
A = \begin{pmatrix} a_{11} & a_{12} & \dots & a_{1n}
\\ a_{21} & a_{22} & \dots & a_{2n}
\\ \dots & \dots & a_{ij} & \dots
\\ a_{m1} & a_{m2} & \dots & a_{mn} \end{pmatrix}
```

*Ej.*

```math
A_{2 \times 3} = \begin{pmatrix} \frac{1}{6} & -3 & 5
\\ 7 & \sqrt{2} & 4 \end{pmatrix}
```

donde sus filas son :

```math
\begin{pmatrix} \frac{1}{6} & -3 & 5 \end{pmatrix} \quad y \quad \begin{pmatrix} 7 & \sqrt{2} & 4 \end{pmatrix}
```

y sus columnas

```math
\begin{pmatrix} \frac{1}{6} \\ 7 \end{pmatrix} \, , \, \begin{pmatrix} -3 \\ \sqrt{2} \end{pmatrix} \quad y \quad \begin{pmatrix} 5 \\ 4 \end{pmatrix}
```

Cuando nos referimos indistintamente a filas o columnas hablamos de líneas. El
número total de elementos de una matriz $`A_{m \times n}`$ es $`m \cdot n`$

<!-- Página 2 -->

## Matrices iguales

Dos matrices $`A = (a_{ij})_{m \times n}`$ y $`B = (b_{ij})_{p \times q}`$ son
iguales, sí y solo si, tienen en los mismo lugares elementos iguales, es decir :

```math
m = p \, , \, n = q \; ; \; a_{ij} = b_{ij} \quad \forall i \, , \forall j
```

## Algunos tipos de matrices

Hay algunas matrices que aparecen frecuentemente y que según su forma y sus
elementos reciben nombres diferentes:

### Fila

Aquella matriz que tiene una sola fila, siendo su orden $`1 \times n`$

```math
A_{1 \times 3} = \begin{pmatrix} 7 & 2 & -5 \end{pmatrix}
```

### Columna

Aquella matriz que tiene una sola columna, siendo su orden $`m \times 1`$

```math
A_{3 \times 1} = \begin{pmatrix} -7 \\ 1 \\ 6 \end{pmatrix}
```

### Rectangular

Aquella matriz que tiene distinto número de filas que de columnas, siendo su
orden $`m \times n`$ , $`m \neq n`$

```math
A_{3 \times 4} = \begin{pmatrix} 1 & 3 & 2 & 9
\\ 5 & 7 & -1 & 8
\\ 0 & 3 & 5 & 1 \end{pmatrix}
```

### Traspuesta

Dada una matriz A, se llama traspuesta de A a la matriz que se obtiene cambiando
ordenadamente las filas por las columnas. Se representa por $`A^t`$ ó $`A^T`$

*Si es* $`A = (a_{ij})_{m \times n}`$

*su traspuesta es* $`A^t = (a_{ji})_{n \times m}`$

```math
A = \begin{pmatrix} 1 & 2 & 5
\\ 3 & -4 & 7 \end{pmatrix} \; ; \; A^t = \begin{pmatrix} 1 & 3
\\ 2 & -4
\\ 5 & 7 \end{pmatrix}
```

### Opuesta

La matriz opuesta de una dada es la que resulta de sustituir cada elemento por
su opuesto. La opuesta de A es -A.

```math
A = \begin{pmatrix} 1 & 3
\\ 5 & -7
\\ -6 & 4 \end{pmatrix} \, , \, -A = \begin{pmatrix} -1 & -3
\\ -5 & 7
\\ 6 & -4 \end{pmatrix}
```

### Nula

Si todos sus elementos son cero. También se denomina matriz cero y se denota por
$`0_{m \times n}`$

```math
0_{3 \times 4} = \begin{pmatrix} 0 & 0 & 0 & 0
\\ 0 & 0 & 0 & 0
\\ 0 & 0 & 0 & 0 \end{pmatrix}
```

<!-- Página 3 -->

### Cuadrada

Aquella matriz que tiene igual número de filas que de columnas, m = n,
diciendose que la matriz es de <ins>orden n</ins>.

<ins>Diagonal principal</ins> : son los elementos a<sub>11</sub> ,
a<sub>22</sub> , ..., a<sub>nn</sub>

<ins>Diagonal secundaria</ins> : son los elementos a<sub>ij</sub> con i+j = n+1

```math
A_3 = \begin{pmatrix} 1 & 9 & -6
\\ 0 & 2 & 1
\\ -2 & 4 & 5 \end{pmatrix}
```

Diagonal principal :

![Matriz A de 4 × 4 con una línea roja sobre la diagonal principal: 5, 2, 4, 8](../../../resources/2015/matrices-apunte/pag-03-diagonal-principal.png)

Diagonal secundaria :

![Matriz A de 4 × 4 con una línea verde sobre la diagonal secundaria: -6, 0, -3, 1](../../../resources/2015/matrices-apunte/pag-03-diagonal-secundaria.png)

```math
A = \begin{pmatrix} 5 & 1 & 5 & -6
\\ 1 & 2 & 0 & 3
\\ 7 & -3 & 4 & 11
\\ 1 & 9 & 3 & 8 \end{pmatrix}
```

### Simétrica

Es una matriz cuadrada que es igual a su traspuesta. $`A = A^t`$ ,
$`a_{ij} = a_{ji}`$

![Matriz simétrica de 3 × 3 con recuadros de colores que marcan los pares de elementos iguales a ambos lados de la diagonal](../../../resources/2015/matrices-apunte/pag-03-matriz-simetrica.png)

```math
A_3 = \begin{pmatrix} 1 & 9 & -6
\\ 9 & 2 & 1
\\ -6 & 1 & 5 \end{pmatrix}
```

### Antisimétrica

Es una matriz cuadrada que es igual a la opuesta de su traspuesta. $`A = -A^t`$
, $`a_{ij} = -a_{ji}`$ Necesariamente $`a_{ii} = 0`$

```math
A_3 = \begin{pmatrix} 0 & 9 & -6
\\ 9 & 0 & 1
\\ -6 & 1 & 0 \end{pmatrix}
```

### Diagonal

Es una matriz cuadrada que tiene todos sus elementos nulos excepto los de la
diagonal principal. Si A es cuadrada y además $`a_{ij} = 0`$ siempre que i sea
distinto a j, A se llama matriz diagonal.

```math
A = \begin{pmatrix} 7 & 0 & 0
\\ 0 & 5 & 0
\\ 0 & 0 & -2 \end{pmatrix}
```

### Escalar

Es una matriz cuadrada que tiene todos sus elementos nulos excepto los de la
diagonal principal que son iguales Si A es diagonal y además
$`\forall i : a_{ii} = k`$, siendo k un número real distinto a cero, A se llama
matriz escalar.

```math
A = \begin{pmatrix} 7 & 0 & 0
\\ 0 & 7 & 0
\\ 0 & 0 & 7 \end{pmatrix}
```

<!-- Página 4 -->

### Identidad

Es una matriz cuadrada que tiene todos sus elementos nulos excepto los de la
diagonal principal que son iguales a 1. Tambien se denomina matriz unidad.

```math
I = \begin{pmatrix} 1 & 0 & 0
\\ 0 & 1 & 0
\\ 0 & 0 & 1 \end{pmatrix}
```

### Triangular

Es una matriz cuadrada que tiene todos los elementos por encima (por debajo) de
la diagonal principal nulos.

T. superior:

```math
A = \begin{pmatrix} 1 & 3 & 5
\\ 0 & 4 & -1
\\ 0 & 0 & 9 \end{pmatrix}
```

T. inferior:

```math
A = \begin{pmatrix} 1 & 0 & 0
\\ 5 & 4 & 0
\\ 2 & 8 & 7 \end{pmatrix}
```

### Matriz triangular superior

- Sea A una matriz cuadrada,

A es Triangular Superior
$`\Leftrightarrow a_{ij} = 0 \quad \forall i \rangle j`$

```math
A = \begin{pmatrix} 2 & -1 & 9
\\ 0 & 6 & 3
\\ 0 & 0 & 7 \end{pmatrix}
```

### Matriz triangular inferior

- Sea A una matriz cuadrada,

A es Triangular Inferior
$`\Leftrightarrow a_{ij} = 0 \quad \forall i \langle j`$

```math
A = \begin{pmatrix} 5 & 0 & 0
\\ 9 & 6 & 0
\\ -3 & 0 & -2 \end{pmatrix}
```

<!-- Página 5 -->

## Operaciones con matrices

## Suma de matrices

La suma de dos matrices $`A = (a_{ij})_{m \times n}`$ y
$`B = (b_{ij})_{p \times q}`$ de la misma dimensión (equidimensionales) : m = p
y n = q es otra matriz $`C = A+B = (c_{ij})_{m \times n} = (a_{ij}+b_{ij})`$

```math
A = \begin{pmatrix} a_{11} & a_{12} & a_{13}
\\ a_{21} & a_{22} & a_{23} \end{pmatrix} \; ; \; B = \begin{pmatrix} b_{11} & b_{12} & b_{13}
\\ b_{21} & b_{22} & b_{23} \end{pmatrix}
```

```math
A+B = \begin{pmatrix} a_{11}+b_{11} & a_{12}+b_{12} & a_{13}+b_{13}
\\ a_{21}+b_{21} & a_{22}+b_{22} & a_{23}+b_{23} \end{pmatrix}
```

*p.ej.*

```math
A = \begin{pmatrix} 2 & -3 & 5
\\ 4 & 1 & -7 \end{pmatrix} \; ; \; B = \begin{pmatrix} 1 & 0 & 2
\\ -3 & 5 & 8 \end{pmatrix}
```

```math
A+B = \begin{pmatrix} 3 & -3 & 7
\\ 1 & 6 & 1 \end{pmatrix}
```

Es una ley de composición interna con las siguientes

<ins>PROPIEDADES:</ins> Sea $`M_{mxn}`$ el conjunto de todas las matrices de
orden mxn

1. <ins>Ley de cierre</ins>: $`\forall A, B \in M_{mxn} : A+B = S \in M_{mxn}`$
1. <ins>Asociativa</ins> : $`\forall A, B, C \in M_{mxn} : A+(B+C) = (A+B)+C`$
1. <ins>Conmutativa</ins> : $`\forall A, B \in M_{mxn} : A+B = B+A`$
1. <ins>Elem. neutro</ins> : $`\exists N_{m \times n}`$ ( matriz nula) /
   $`\forall A \in M_{mxn} : N+A = A+N = A`$
1. <ins>Elem. simétrico</ins> : $`\forall A \in M_{mxn} \; \exists`$ -A ( matriz
   opuesta -A ) / $`A + (-A) = (-A) + A = N`$ (matríz nula)

<ins>Actividad:</ins> Demostrar las propiedades. Puedes consultar Álgebra
Lineal. Grossman.

<!-- Página 6 -->

Debido a que se cumplen las cinco propiedades arriba enunciadas, podemos afirmar
que $`(M_{mxn} \; ; +)`$ es un Grupo Abeliano.

Otra Propiedad:

```math
(A+B+C+\dots+M)^T = A^T + B^T + C^T + \dots + M^T
```

## Diferencia o resta de matrices

La resta entre dos matrices se resuelve convirtiendo la resta en una suma.

A-B = A + (-B)

Ejemplo: Sean las matrices A y B. Calculamos A-B

```math
A = \begin{pmatrix} 2 & -9
\\ 4 & 7
\\ 8 & 3 \end{pmatrix} \, , \qquad B = \begin{pmatrix} 3 & 5
\\ 3 & 4
\\ -6 & 0 \end{pmatrix}
```

```math
A - B = \begin{pmatrix} 2 & -9
\\ 4 & 7
\\ 8 & 3 \end{pmatrix} + \begin{pmatrix} -3 & -5
\\ -3 & -4
\\ 6 & 0 \end{pmatrix} = \begin{pmatrix} -1 & -14
\\ 1 & 3
\\ 2 & 3 \end{pmatrix}
```

¡¡ La suma y diferencia de dos matrices NO está definida si sus dimensiones son
distintas. !!

## Producto de un número real por una matriz

Para multiplicar un escalar por una matriz se multiplica el escalar por todos
los elementos de la matriz, obteniéndose otra matriz del mismo orden.

```math
A = (a_{ij}) = \begin{pmatrix} a_{11} & a_{12} & \dots & a_{1n}
\\ a_{21} & a_{22} & \dots & a_{2n}
\\ \dots & \dots & \dots & \dots
\\ a_{m1} & a_{m2} & \dots & a_{mn} \end{pmatrix} \; ; \; \lambda \cdot A = \begin{pmatrix} \lambda a_{11} & \lambda a_{12} & \dots & \lambda a_{1n}
\\ \lambda a_{21} & \lambda a_{22} & \dots & \lambda a_{2n}
\\ \dots & \dots & \dots & \dots
\\ \lambda a_{m1} & \lambda a_{m2} & \dots & \lambda a_{mn} \end{pmatrix}
```

*p.ejm.*

```math
A = \begin{pmatrix} 1 & -2 & 3
\\ 0 & 1 & 8 \end{pmatrix} \; ; \; (-5) \cdot A = \begin{pmatrix} -5 & 10 & -15
\\ 0 & -5 & -40 \end{pmatrix}
```

<!-- Página 7 -->

Es una ley de composición externa con las siguientes propiedades:

<ins>PROPIEDADES:</ins>

Sean $`A, B \in M_{mxn} \, , \, \lambda_1, \lambda_2 \in R`$

1. $`\lambda_1.(A+B) = \lambda_1.A + \lambda_1.B`$
1. $`(\lambda_1 + \lambda_2).A = \lambda_1.A + \lambda_2.A`$
1. $`(\lambda_1.\lambda_2).A = \lambda_1.(\lambda_2.A)`$
1. $`1 \in R : 1.A = A.1 = A`$
1. $`0 \in R : 0.A = A.0 = N`$ (matriz Nula)
1. Sea N la matriz Nula : $`\lambda_1.N = N`$

## Producto de matrices

Dadas dos matrices $`A = (a_{ij})_{m \times n}`$ y $`B = (b_{ij})_{p \times q}`$
donde n = p, es decir, el número de columnas de la primera matriz A es igual al
número de filas de la matriz B , se define el producto A·B de la siguiente forma
:

El elemento a que ocupa el lugar (i, j) en la matriz producto se obtiene sumando
los productos de cada elemento de la fila i de la matriz A por el
correspondiente de la columna j de la matriz B.

Por ejemplo, multiplicar A de clase 1x3 por B de clase 3x1

```math
A = \begin{pmatrix} 3 & 2 & 0 \end{pmatrix} \quad y \quad B = \begin{pmatrix} 4 \\ 5 \\ 1 \end{pmatrix}
```

, A.B=(3.4+2.5+0.1) = ( 22 ) matriz de 1x1

Si multiplicamos A de clase 2x2 por B de clase 2x3, obtenemos una matriz de
clase 2x3.

Sean las matrices:

```math
A = \begin{pmatrix} 2 & -1 \\ 1 & 3 \end{pmatrix} \quad y \quad B = \begin{pmatrix} 2 & 3 & 0 \\ 3 & -2 & 1 \end{pmatrix}
```

Es conveniente disponer las matrices así:

```math
\begin{array}{c|c}
& \begin{pmatrix} 2 & 3 & 0 \\ 3 & -2 & 1 \end{pmatrix}
\\ \hline
\begin{pmatrix} 2 & -1 \\ 1 & 3 \end{pmatrix} & \begin{pmatrix} 1 & 8 & -1 \\ 11 & -3 & 3 \end{pmatrix}
\end{array}
```

<!-- Página 8 -->

El producto B.A no es posible. La multiplicación de matrices no es conmutativa.

Observamos que el producto de matrices está definido solamente cuando el número
de columnas de A es igual al número de filas de B.

```math
A_{mxp} \; . \; B_{pxq}
```

Multiplicamos estas dos matrices:

```math
\begin{array}{c|c}
A_{mxp} \, . \, B_{pxq} & \begin{pmatrix} b_{11} & b_{12} & \dots b_{1j} \dots b_{1q}
\\ b_{21} & b_{22} & \dots b_{2j} \dots b_{2q}
\\ . & . & \cdots
\\ . & . & \dots \dots
\\ . & . & .
\\ b_{p1} & b_{p2} & b_{pj} \dots b_{pq} \end{pmatrix}
\\ \hline
\begin{pmatrix} a_{11} & a_{12} & \dots a_{1p}
\\ a_{21} & a_{22} & \dots a_{2p}
\\ . & . & \cdots
\\ a_{i1} & a_{i2} & \dots a_{ip}
\\ . & . & .
\\ a_{m1} & a_{m2} & \dots a_{mp} \end{pmatrix}
& \begin{pmatrix} c_{11} & c_{12} & \dots c_{1j} \dots c_{1q}
\\ c_{21} & c_{22} & c_{2j} \dots c_{2q}
\\ . & . & \cdots
\\ c_{i1} & c_{i2} & c_{ij} \dots c_{iq}
\\ . & . & .
\\ c_{m1} & c_{m2} & c_{mj} \dots c_{mq} \end{pmatrix}
\end{array}
```

<ins>Actividad:</ins>

a) Escribe a que es igual los elementos c<sub>11</sub> , c<sub>12</sub> ,
c<sub>2j</sub> , c<sub>ij</sub> de la matriz producto.

b) Exprésalos usando el símbolo de sumatoria $`\Sigma`$

<!-- Página 9 -->

### Definición de Producto de matrices

El producto de dos matrices $`A_{mxp}`$ y $`B_{pxq}`$ es igual a otra matriz
$`C_{mxq}`$ , donde :

```math
\begin{aligned}
c_{ij} &= \sum_{k=1}^{p} a_{ik} b_{kj}
\\ i &= 1, \dots, m
\\ j &= 1, \dots, q
\end{aligned}
```

<ins>PROPIEDADES:</ins>

1\) En general el producto de matrices no es conmutativo.

Sean A, B y C matrices tales que sea posible el producto entre ellas:

2\) A.(B+C)=A.B+A.C

3\) A.(B.C)=(A.B).C

4\) Si A.B= N (matriz nula) no implica que A o B sea la matriz nula.

<ins>Actividad:</ins>

Multiplicar:

```math
\begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix} \, . \, \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}
```

5\) Si A.B = A.C no implica que B=C

<ins>Actividad:</ins>

Verificar con las matrices hallando los productos A.B y A.C

```math
A = \begin{pmatrix} 6 & 3 \\ 8 & 4 \end{pmatrix} \; B = \begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix} \; y \; C = \begin{pmatrix} 0 & 0 \\ 3 & 1 \end{pmatrix}
```

6\) Transpuesta de un producto

a) (k.A)<sup>T</sup>= k.A<sup>T</sup>

b) (A.B)<sup>T</sup> = B<sup>T</sup> . A<sup>T</sup>

<!-- Página 10 -->

## Particion de matrices

En muchos casos es conveniente, antes de efectuar operaciones, subdividir las
matrices en matrices más pequeñas.

Por ejemplo, la matriz A, podemos separarlas en columnas

```math
A = \begin{pmatrix} 2 & 0 & 1 \\ -6 & 4 & 5 \\ 7 & 8 & 9 \end{pmatrix}
```

subdividimos en

```math
A_1 = \begin{pmatrix} 2 \\ -6 \\ 7 \end{pmatrix} \; A_2 = \begin{pmatrix} 0 \\ 4 \\ 8 \end{pmatrix} \; A_3 = \begin{pmatrix} 1 \\ 5 \\ 9 \end{pmatrix}
```

Entonces: A = (A<sub>1</sub> A<sub>2</sub> A<sub>3</sub> )

Otro ejemplo:

```math
A = \begin{bmatrix} -2 & 4 & 3 & 0 & 5
\\ 5 & 9 & 0 & 4 & 1
\\ 8 & 2 & -1 & 7 & 7
\\ 3 & 0 & 1 & 8 & 4 \end{bmatrix} \; A_{11} = \begin{bmatrix} -2 & 4 & 3
\\ 5 & 9 & 0 \end{bmatrix} \; A_{12} = \begin{bmatrix} 0 & 5
\\ 4 & 1 \end{bmatrix}
```

```math
A_{21} = \begin{bmatrix} 8 & 2 & -1
\\ 3 & 0 & 1 \end{bmatrix} \; A_{22} = \begin{bmatrix} 7 & 7
\\ 8 & 4 \end{bmatrix}
```

```math
A = \begin{bmatrix} A_{11} & A_{12}
\\ A_{21} & A_{22} \end{bmatrix}
```

Página en la que se puede profundizar el tema:

<http://www.abaco.com.ve/lineal/libroLineal2009_Capitulo_2.pdf>

<!-- Página 11 -->

## Rango de una matriz

El rango de una matriz es el número máximo de filas no nulas, luego de haber
triangulado la misma mediante operaciones elementales.

## Operaciones elementales

1. Intercambio de dos filas
1. Multiplicación de todos los elementos de una fila por un número distinto de
   cero.
1. Sustitución de una fila por el resultado de la suma de dicha fila con otra
   fila, que además pueden ser multiplicadas por escalares distintos de cero.

Ejemplo:

```math
A = \begin{pmatrix} 1 & 3 & 5
\\ 2 & 1 & 0
\\ 3 & 4 & 5 \end{pmatrix}
```

$`F_2 = F_2 +(-2). F_1`$ y $`F_3 = F_3+(-3). F_1`$

```math
\begin{pmatrix} 1 & 3 & 5
\\ 0 & -5 & -10
\\ 0 & -5 & -10 \end{pmatrix}
```

$`F_3 = F_3 +(-1). F_2`$

```math
\begin{pmatrix} 1 & 3 & 5
\\ 0 & -5 & -10
\\ 0 & 0 & 0 \end{pmatrix}
```

El rango es 2

## Notas sobre el original

Se conservaron sin corregir:

- Página 2: «sí y solo si» y «en los mismo lugares». Antes de la tabla hay un
  signo «:» suelto, que no se reproduce.
- Página 3: «diciendose». El ejemplo de matriz antisimétrica
  `(0 9 -6 / 9 0 1 / -6 1 0)` no cumple la definición: sus elementos opuestos
  respecto de la diagonal son iguales y no de signo contrario. En la fila
  «Escalar» falta el punto entre «iguales» y «Si».
- Página 4: «Tambien». La tabla termina con tres filas vacías. En las
  definiciones de matriz triangular superior e inferior, los signos de mayor y
  menor están dibujados como «⟩» y «⟨».
- Página 5: «matríz».
- Página 6: en `A - B`, la tercera fila del resultado figura como `2 3`; con los
  datos del ejemplo, `8 - (-6)` es 14.
- Página 7: «El elemento a que ocupa el lugar (i, j)».
- Página 10: «Particion» y «separarlas».
