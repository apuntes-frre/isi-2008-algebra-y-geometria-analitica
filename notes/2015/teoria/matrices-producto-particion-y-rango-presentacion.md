# Matrices: producto, partición y rango (presentación)

> Transcripción de `Power point Matrices 2.pptx` (26 diapositivas), presentación
> de la Unidad 2 de Álgebra y Geometría Analítica de la UTN FRRe. El archivo no
> imprime autor y su fecha de última modificación es 2015-04-17. Las
> diapositivas llevan su número; los títulos que se ven en mayúsculas se
> transcriben con mayúscula inicial. Las fórmulas están en el archivo como
> objetos de ecuación y se transcriben como fórmulas. Las líneas y flechas
> dibujadas sobre las diapositivas se expresan en las fórmulas o, en la
> diapositiva 3, con un recorte de ella.
> [Procedencia y revisión](../../../resources/2015/fuentes.md).

## Diapositiva 1. Álgebra y Geometría Analítica

UTN FRRe

## Diapositiva 2. Bibliografía

- ALGEBRA LINEAL; GERBER, HARVEY ; 1992; IBEROAMERICANA-MEXICO
- ALGEBRA LINEAL; GROSSMAN, STANLEY I. ; 2008 ; MCGRAW HILL-MEXICO
- ALGEBRA Y GEOMETRIA ANALITICA; GOICOECHEA, NOEMI G. O.; GASPARINI, MARIA ROSA
  U.N.N.E. FACULTAD DE INGENIERIA; 2003; U.N.N.E. FACULTAD DE ING.-CHACO
- ALGEBRA LINEAL; POOLE, DAVID ; 2005; THOMSON-MEXICO

## Diapositiva 3. Multiplicación de matrices

Sean $`A = [a_{ik}]`$ una matriz de dimensión mxn y $`B = [b_{kj}]`$ una matriz
de dimensión nxs. El producto AB es la matriz $`C = [c_{ij}]`$ de dimensión mxs,
donde la entrada $`c_{ij}`$ de C es el producto de la i-ésima fila de A y la
j-ésima columna de B.

Nota: Obsérvese que el producto de dos matrices está definido solamente cuando
el número de columnas de A es igual al número de filas de B.

```math
A_{mxn} \; . \; B_{nxs} = C_{mxs}
```

![A de dimensión m×n por B de dimensión n×s es igual a C de dimensión m×s; un corchete une las dos letras n del medio y otro, más ancho, las dimensiones m y s](../../../resources/2015/matrices-presentaciones/producto-particion-y-rango/diap-03-esquema-de-dimensiones.png)

## Diapositiva 4. Ejemplo

```math
\begin{array}{c|c}
A_{1x4} \, . \, B_{4x1} & \begin{pmatrix} 3 \\ 0 \\ 1 \\ -1 \end{pmatrix}
\\ \hline
\begin{pmatrix} 3 & -2 & 1 & 6 \end{pmatrix} & \begin{pmatrix} 4 \end{pmatrix}
\end{array}
```

```math
3.3+(-2).0+1.1+6.(-1) = 4
```

## Diapositiva 5. Actividad

- Multiplicar en forma genérica

```math
A_{mxp} \; . \; B_{pxq}
```

## Diapositiva 6. Elemento del producto

En general, el elemento $`c_{ij}`$ está dado por

```math
\begin{aligned}
c_{ij} &= \sum_{k=1}^{p} a_{ik} b_{kj}
\\ i &= 1, \dots, m
\\ j &= 1, \dots, q
\end{aligned}
```

Por ejemplo, si $`A_{3x4} , B_{4x7} , C_{7x3}`$ , los productos
$`AB_{3x7}, BC_{4x3}`$ y $`CA_{7x4}`$ están definidos, mientras que no es
posible multiplicar **BA**, **AC** y **CB**. Debe observarse que el producto de
matrices en general no es conmutativo, esto es, aún cuando los productos **AB**
y **BA** están definidos, no es necesariamente cierto que **AB=BA**, como
muestra el siguiente ejemplo

## Diapositiva 7. Producto A.B

- Sean las matrices :

```math
A = \begin{pmatrix} -1 & 2
\\ 3 & -4 \end{pmatrix} \qquad B = \begin{pmatrix} 0 & 1
\\ 2 & 5 \end{pmatrix}
```

```math
\begin{array}{c|c}
A.B & \begin{pmatrix} 0 & 1 \\ 2 & 5 \end{pmatrix}
\\ \hline
\begin{pmatrix} -1 & 2 \\ 3 & -4 \end{pmatrix} & \begin{pmatrix} 4 & 9 \\ -8 & -17 \end{pmatrix}
\end{array}
```

## Diapositiva 8. Producto B.A

```math
\begin{array}{c|c}
B.A & \begin{pmatrix} -1 & 2 \\ 3 & -4 \end{pmatrix}
\\ \hline
\begin{pmatrix} 0 & 1 \\ 2 & 5 \end{pmatrix} & \begin{pmatrix} 3 & -4 \\ 13 & -16 \end{pmatrix}
\end{array}
```

## Diapositiva 9. En general

```math
A.B \neq B.A
```

## Diapositiva 10. Propiedades

- La multiplicación de matrices no es conmutativa.
- Asociatividad del producto de matrices: Sean A,B y C matrices tales que sea
  posible el producto entre ellas: A(BC) = (AB)C.
- Ley distributiva a izquierda: A(B + C) = AB + AC
- Ley distributiva a derecha: (A + B)C = AC + BC

## Diapositiva 11. Propiedades

- Producto por matriz identidad: I A = A y B I = B
- Si A.B = A.C $`\nRightarrow`$ B=C
- Si A.B = N( Matriz Nula) $`\nRightarrow`$ A=N( Matriz Nula) o B=N( Matriz
  Nula).
- Transpuesta de un producto: sean A y B matrices k un número real

a) (k.A)<sup>T</sup> = k. A<sup>T</sup>

b) (A.B)<sup>T</sup> = B<sup>T</sup> . A<sup>T</sup>

## Diapositiva 12. Actividades

1\)

```math
\mathit{Si}\ A = \begin{bmatrix} 6 & 3 \\ 8 & 4 \end{bmatrix} , B = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix} \ \text{y} \ C = \begin{bmatrix} 0 & 0 \\ 3 & 1 \end{bmatrix}
```

*Calcular A.B y A.C . Comparar resultados.*

2\)

```math
\text{Resolver} : \begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix} . \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}
```

## Diapositiva 13. Actividades

Una empresa tiene tres fábricas, *F*1, *F*2, *F*3, en las que se elaboran
diariamente tres tipos diferentes de productos, *A*, *B* y *C*, como se indica a
continuación:

*F*1: 200 unidades de *A*, 40 de *B* y 30 de *C*.

*F*2: 20 unidades de *A*, 100 de *B* y 200 de *C*.

*F*3: 80 unidades de *A*, 50 de *B* y 40 de *C*.

Cada unidad de *A* que se vende proporciona un beneficio de \$ 55; por cada
unidad de *B*, se obtienen \$ 220 de beneficio; y por cada una de *C*, \$ 330 .

Sabiendo que la empresa vende toda la producción diaria, obtener matricialmente
el beneficio diario obtenido con cada una de las tres fábricas.

## Diapositiva 14. Particion de matrices

Dada una matriz A de dimensión mxn, se dice que la matriz C es una SUBMATRIZ de
A si C se puede obtener de A al suprimir (en A) algunas filas y (o) columnas. Se
considera que A es una submatriz de si misma

- Ejemplo: Si en la matriz A eliminamos la cuarta fila y cuarta columna
  obtenemos la sub matriz C<sub>1</sub>

```math
A = \left[ \begin{array}{ccc|c} 4 & 1 & 4 & 1
\\ 6 & 7 & 7 & 7
\\ 3 & 3 & 2 & -5
\\ \hline
8 & 0 & -1 & 0 \end{array} \right] \qquad C_1 = \begin{bmatrix} 4 & 1 & 4
\\ 6 & 7 & 7
\\ 3 & 3 & 2 \end{bmatrix}
```

## Diapositiva 15. Otras submatrices

- También son submatrices de A

```math
A = \begin{bmatrix} 4 & 1 & 4 & 1
\\ 6 & 7 & 7 & 7
\\ 3 & 3 & 2 & -5
\\ 8 & 0 & -1 & 0 \end{bmatrix} \quad A_1 = \begin{bmatrix} 4 & 1 & 4
\\ 6 & 7 & 7
\\ 3 & 3 & 2
\\ 8 & 0 & -1 \end{bmatrix} \quad A_2 = \left[ \begin{array}{c} \hline 1
\\ 7
\\ -5
\\ 0 \end{array} \right]
```

- ¿Qué líneas se eliminaron para obtener estas submatrices ?

## Diapositiva 16. Partición por bloques

- Podemos considerar una matriz A particionada por bloques

```math
A = \left[ \begin{array}{ccc|cc} -2 & 4 & 3 & 0 & 5
\\ 5 & 9 & 0 & 4 & 1
\\ \hline
8 & 2 & -1 & 7 & 7
\\ 3 & 0 & 1 & 8 & 4 \end{array} \right] \quad A_{11} = \begin{bmatrix} -2 & 4 & 3
\\ 5 & 9 & 0 \end{bmatrix} \quad A_{12} = \begin{bmatrix} 0 & 5
\\ 4 & 1 \end{bmatrix}
```

```math
A_{21} = \begin{bmatrix} 8 & 2 & -1
\\ 3 & 0 & 1 \end{bmatrix} \quad A_{22} = \begin{bmatrix} 7 & 7
\\ 8 & 4 \end{bmatrix}
```

## Diapositiva 17. Matriz de bloques

- O sea que

```math
A = \begin{bmatrix} A_{11} & A_{12}
\\ A_{21} & A_{22} \end{bmatrix}
```

## Diapositiva 18. Dependencia lineal entre filas (columnas) de una matriz

- Combinación lineal entre filas:

```math
A = \begin{bmatrix} 0 & 4 & 4 & -7
\\ -1 & 6 & 5 & 4
\\ -1 & 10 & 9 & -3 \end{bmatrix}
```

Fila 3 = Fila 1 +Fila 2 = F1 + F2

## Diapositiva 19. Dependencia lineal entre filas (columnas) de una matriz

- Combinación lineal entre columnas:

```math
A = \begin{bmatrix} 0 & 4 & -4 & -7
\\ -1 & 6 & -7 & 4
\\ 9 & 1 & 8 & -5 \end{bmatrix}
```

Columna 3= columna 1 +(-1).columna 2 = C1 + (-1).C2

Columna 3= C1-C2

## Diapositiva 20. Combinación lineal de filas (columnas)

La fila $`F_i`$ es combinación lineal de las filas $`F_1, F_2, F_3, \dots F_n`$
si existen los escalares $`k_1, k_2, k_3, \dots k_n`$ distintos de cero, tal
que:

```math
F_i = k_1.F_1+k_2.F_2+k_3.F_3+\dots+k_n.F_n
```

## Diapositiva 21. Filas (C0lumnas) linealmente dependientes (LD)

Las filas $`F_1, F_2, F_3, \dots F_n`$ son Linealmente dependientes (LD) si
existen los escalares $`k_1, k_2, k_3, \dots k_n`$ distintos de cero, tal que se
cumpla:

```math
k_1.F_1+k_2.F_2+k_3.F_3+\dots+k_n.F_n = 0 \ (\text{fila nula})
```

## Diapositiva 22. Filas (C0lumnas) linealmente independientes (LI)

Las filas $`F_1, F_2, F_3, \dots F_n`$ son Linealmente independientes (LI) si la
igualdad:

```math
k_1.F_1+k_2.F_2+k_3.F_3+\dots+k_n.F_n = 0 \ (\text{fila nula})
```

se cumple únicamente cuando todos los escalares $`k_1, k_2, k_3, \dots k_n`$ son
nulos.

## Diapositiva 23. Rango de una matriz

El rango de una matriz A es el número máximo de filas , o de columnas,
linealmente independientes de dicha matriz.

## Diapositiva 24. Operaciones elementales

Son las operaciones que podemos realizar en una matriz sin que su rango varíe:

- Permutar 2 filas ó 2 columnas.
- Multiplicar o dividir una línea por un número no nulo.
- Sumar o restar a una línea otra paralela multiplicada por un número no nulo.

## Diapositiva 25. Cálculo del rango de una matriz por el método de Gauss

- Aplicar op. elementales $`\longrightarrow`$ Triangular la matriz
- Rango $`\longrightarrow`$ Número de filas no nulas

## Diapositiva 26. Ejemplo

```math
A = \begin{bmatrix} 1 & 3 & 5
\\ 2 & 1 & 0
\\ 3 & 4 & 5 \end{bmatrix} \approx \begin{bmatrix} 1 & 3 & 5
\\ 0 & -5 & -10
\\ 0 & -5 & -10 \end{bmatrix} \approx \begin{bmatrix} 1 & 3 & 5
\\ 0 & -5 & -10
\\ 0 & 0 & 0 \end{bmatrix} \Rightarrow Rango = 2
```

```math
\begin{aligned}
F_2 &= F_2 + (-2)F_1 & F_3 &= F_3 + (-1)F_2
\\ F_3 &= F_3 + (-3)F_1
\end{aligned}
```

## Notas sobre el original

Se conservaron sin corregir:

- Diapositiva 14: «PARTICION» y «si misma» sin tilde.
- Diapositiva 15: el primer elemento de $`A_2`$ tiene dibujada una línea por
  encima.
- Diapositivas 20 a 22: se pide que los escalares sean «distintos de cero».
- Diapositivas 21 y 22: «C0LUMNAS» está escrito con un cero en lugar de la letra
  O.

En las diapositivas 9 y 11, los signos «≠» y «⇏» se forman en el original con
una línea dibujada sobre el signo «=» y sobre la flecha.
