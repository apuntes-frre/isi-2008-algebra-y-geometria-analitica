# Submatrices, determinante y rango con Mathcad

> Transcripción de `2-Mat_hoja_3_4_5_6.rtf` (3 páginas según LibreOffice), guía
> de la cátedra de Álgebra y Geometría Analítica sobre el uso del programa
> Mathcad. El encabezado de las páginas dice «.T.N.– F.R. Resistencia — CATEDRA
> ALGEBRA Y GEOMETRIA ANALITICA — Uso de la Herramienta informática - Programa
> Mathcad» (sin la «U») y el pie, «Ing. Mattei – V 2013 - Mathcad 14».
> [Procedencia y revisión](../../../resources/2013/fuentes.md).

Otra guía de la cátedra trata varios de estos temas:
[generación de matrices y rango, versión 2007](../../2007/practica/generacion-de-matrices-y-rango-con-mathcad.md).

**Como crear submatrices con la Función Submatrix** debemos indicar entre que
valores varía **a** (Nº de filas) y entre cuales **b** (Nº de columnas. Por
ejemplo una **submatriz de la matriz B**, recodar que el contador comienza en
cero

B=

```math
\begin{pmatrix}
-1 & 3 & 6 & 9
\\ 0 & 4 & 8 & 12
\\ 5 & 5 & 10 & 15
\\ -4 & 6 & 8 & 10
\end{pmatrix}
\qquad
\mathit{submatrix}(B,1,3,2,4) = \begin{pmatrix}
3 & 6 & 9
\\ 4 & 8 & 12
\\ 5 & 10 & 15
\end{pmatrix}
```

```math
\mathit{submatrix}(B,3,4,3,4) = \begin{pmatrix}
10 & 15
\\ 8 & 10
\end{pmatrix}
```

## Como unir dos Matrices existentes

**Augment** une dos Matrices poniendo una a la derecha de otra. Necesita igual
Nº de filas

**Stack** une dos Matrices poniendo una debajo de la otra. Necesita igual Nº de
columnas.

```math
C := \begin{pmatrix}
2 & -5
\\ 10 & 0
\\ -6 & 7
\end{pmatrix}
\qquad
E := \begin{pmatrix}
4 & -8 & 9
\\ 0 & 7 & -3
\\ 1 & 5 & -11
\end{pmatrix}
```

une dos matrices y las llamo D

```math
D := \mathrm{augment}(C,E) = \left( \begin{pmatrix}
2 & -5 & 4 & -8 & 9
\\ 10 & 0 & 0 & 7 & -3
\\ -6 & 7 & 1 & 5 & -11
\end{pmatrix} \right)
```

```math
\mathrm{stack}\left(C^{T},E\right) = \begin{pmatrix}
2 & 10 & -6
\\ -5 & 0 & 7
\\ 4 & -8 & 9
\\ 0 & 7 & -3
\\ 1 & 5 & -11
\end{pmatrix}
```

Se unen dos matrices la C trasp y la E una arriba de la otra

## Matriz identidad

Creamos con la sentencia **identity** se indica el Nº de filas y columnas

```math
\mathrm{identity}(5) = \begin{pmatrix}
1 & 0 & 0 & 0 & 0
\\ 0 & 1 & 0 & 0 & 0
\\ 0 & 0 & 1 & 0 & 0
\\ 0 & 0 & 0 & 1 & 0
\\ 0 & 0 & 0 & 0 & 1
\end{pmatrix}
```

## Matriz diagonal

**Con la sentencia diag** se indica una matriz de una columna previamente creado
(o sea un vector el cual será la diagonal)

```math
V := \begin{pmatrix}
2
\\ -4
\\ 6
\\ -5
\\ 0
\end{pmatrix}
\qquad
\mathrm{diag}(V) = \begin{pmatrix}
2 & 0 & 0 & 0 & 0
\\ 0 & -4 & 0 & 0 & 0
\\ 0 & 0 & 6 & 0 & 0
\\ 0 & 0 & 0 & -5 & 0
\\ 0 & 0 & 0 & 0 & 0
\end{pmatrix}
```

## Matriz triangular

Para triangular una matriz existente usamos la sentencia **rref**, recordar esta
sentencia cuando resolvamos Sistemas de Ecuaciones ya que me permite llegar a un
Sistema Equivalente. Lo aplicamos en las matrices D y E ya están definidas

```math
\mathrm{rref}(E) = \begin{pmatrix}
1 & 0 & 0
\\ 0 & 1 & 0
\\ 0 & 0 & 1
\end{pmatrix}
\qquad
\mathrm{rref}(D) = \begin{pmatrix}
1 & 0 & 0 & 0.7 & -0.3
\\ 0 & 1 & 0 & 1.4 & -1.842
\\ 0 & 0 & 1 & -0.6 & 0.097
\end{pmatrix}
```

## Determinante de una matriz

Se calcula con la sentencia de la paleta de Matrix vemos el **símbolo | x |**

Dada la matriz F. calculamos el determinante de la misma

```math
F = \begin{pmatrix}
12 & 15 & 18 & 21
\\ 16 & 20 & 24 & 28
\\ 20 & 25 & 30 & 35
\\ 24 & 30 & 36 & 42
\end{pmatrix}
```

```math
G = \begin{pmatrix}
-1 & 2 & 4 & 2 & 0 & -1
\\ -1 & -5 & 4 & 0 & -6 & 7
\\ 10 & -20 & 0 & 1 & -4 & -3
\\ 22 & -5 & 8 & -9 & 1 & 33
\\ 2 & -5 & 6 & 4 & -8 & 2
\\ -2 & -25 & 9 & -4 & 6 & 0
\end{pmatrix}
```

CALCULAMOS SU DETERMINANTE → $`|F| = 1`$ , $`|G| = -4{,}016 \,.\, 10^{4}`$

vemos que un determinante de 4x4 da nulo, construimos una submatriz mas pequeña
H

```math
H = \mathit{submatrix}(F,1,3,2,4) = \begin{pmatrix}
15 & 18 & 21
\\ 20 & 24 & 28
\\ 25 & 30 & 35
\end{pmatrix}
```

Calculamos su determinante → $`|H| = 0`$

vemos que un determinante de 3x3 da nulo, construimos una submatriz mas pequeña
la llamamos M

```math
M = \mathit{submatrix}(3,4,3,4) = \begin{pmatrix}
30 & 35
\\ 36 & 42
\end{pmatrix}
\qquad
|M| = 0
```

Vemos que el determinante es nulo

## Rango de una matriz

Con la sentencia **rank** obtenemos el rango de una matriz, entre paréntesis
ponemos el nombre de la matriz, la aplicaremos para las matrices definidas
anteriormente F y G

rank(G) = 6

rank(F) = 1   rank (M) = 1   rank(H) = 1

**Conclusión:** vemos que creando submatrices al azar a partir todos los
determinantes dan cero hasta las de 2x2, por lo tanto el único determinante no
nulo es el de un elemento, con lo que comprobamos que el rango es 1. Como
ejercicio pruebe con otras submatrices

## Notas sobre el original

- La guía dice que «el contador comienza en cero», pero los resultados que
  muestra corresponden a contar desde 1: `submatrix(B,1,3,2,4)` devuelve las
  filas 1 a 3 y las columnas 2 a 4 así numeradas.
- «$`|F| = 1`$» no concuerda con la frase siguiente («da nulo») ni con el
  «rank(F) = 1» del final.
- En `M = submatrix(3,4,3,4)` falta el nombre de la matriz de partida; por los
  valores, es F.
- Se conservan «recodar», «(Nº de columnas.» sin cerrar el paréntesis y «mas
  pequeña» sin tilde.
