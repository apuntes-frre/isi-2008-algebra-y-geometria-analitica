# Generación de matrices y rango con Mathcad

> Transcripción de `2-matriz hoja 3,4,5.rtf` (4 páginas según LibreOffice), guía
> de la cátedra de Álgebra y Geometría Analítica sobre el uso del programa
> Mathcad. El encabezado de las páginas dice «.T.N.– F.R. Resistencia — CATEDRA
> ALGEBRA Y GEOMETRIA ANALITICA — Uso de la Herramienta informática - Programa
> Mathcad» (sin la «U») y el pie, «Ing. Mattei – V 2007 - Mathcad 14».
> [Procedencia y revisión](../../../resources/2007/fuentes.md).

Otra guía de la cátedra trata varios de estos temas:
[submatrices, determinante y rango, versión 2013](../../2013/practica/submatrices-determinante-y-rango-con-mathcad.md).

## Otra forma de generar una matriz

Es definir cada elemento recordamos que es este caso el programa comienza de
cero la cuenta o sea que el primer elemento es el 0,0 se puede variar para que
cuente desde 1, para el i,j de cada elemento debo entrar como subindice en tabla
Matrix X<sub>n</sub>

```math
A_{0,0} := 1
\qquad
A_{0,1} := -2
\qquad
A_{1,0} := 22
\qquad
A_{1,1} := -5
```

Los elementos que no ponemos Math los toma como cero, completado esto tipeamos A
y el signo =

```math
A = \begin{pmatrix}
1 & -2 \\
22 & -5
\end{pmatrix}
```

**También podemos generar una Matriz mediante una ley**, debemos indicar entre
que valores varía a (Nº de filas) y entre cuales b (Nº de columnas)

```math
a := 1 \,..\, 5
\qquad
b := 1 \,..\, 6
```

Ley o Función:

```math
B_{a,b} := a \cdot (b - 1)
```

```math
B = \begin{pmatrix}
0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 2 & 3 & 4 & 5 \\
0 & 0 & 2 & 4 & 6 & 8 & 10 \\
0 & 0 & 3 & 6 & 9 & 12 & 15 \\
0 & 0 & 4 & 8 & 12 & 16 & 20 \\
0 & 0 & 5 & 10 & 15 & 20 & 25
\end{pmatrix}
```

**Otra forma de crear una Matriz en mediante la teclas ctrl-M** luego ingresar
el número de filas y columnas

**Otra forma expresando cual es la ley:** se puede generar la Matriz que le
indicamos según una función con variables **i** y **j** (fila y columnas), se
usa **matrix**

La Función es:

```math
f(i,j) := 2 \cdot i - j
```

```math
\mathrm{matrix}(5,7,f) = \begin{pmatrix}
0 & -1 & -2 & -3 & -4 & -5 & -6 \\
2 & 1 & 0 & -1 & -2 & -3 & -4 \\
4 & 3 & 2 & 1 & 0 & -1 & -2 \\
6 & 5 & 4 & 3 & 2 & 1 & 0 \\
8 & 7 & 6 & 5 & 4 & 3 & 2
\end{pmatrix}
```

**Crear submatrices con la Función Submatrix** debemos indicar entre que valores
varía **a** (Nº de filas) y entre cuales **b** (Nº de columnas. Por ejemplo una
**submatriz de la matriz B**, recodar que el contador comienza en cero

```math
\mathrm{submatrix}(B,3,5,2,4) = \begin{pmatrix}
3 & 6 & 9 \\
4 & 8 & 12 \\
5 & 10 & 15
\end{pmatrix}
\qquad
\mathrm{submatrix}(B,0,2,4,6) = \begin{pmatrix}
0 & 0 & 0 \\
3 & 4 & 5 \\
6 & 8 & 10
\end{pmatrix}
```

## Como unir dos Matrices existentes

**Augment** une dos Matrices una a la derecha de otra.Necesita = Nº de filas

**Stack** une dos Matrices una debajo de la otra. Necesita = Nº de col.

```math
C := \begin{pmatrix}
2 & -5 \\
10 & 0 \\
-6 & 7
\end{pmatrix}
\qquad
E := \begin{pmatrix}
4 & -8 & 9 \\
0 & 7 & -3 \\
1 & 5 & -11
\end{pmatrix}
```

```math
D := \mathrm{augment}(C,E) = \begin{pmatrix}
2 & -5 & 4 & -8 & 9 \\
10 & 0 & 0 & 7 & -3 \\
-6 & 7 & 1 & 5 & -11
\end{pmatrix}
```

se unen dos matrices y las llamo D

```math
\mathrm{stack}\left(C^{T},E\right) = \begin{pmatrix}
2 & 10 & -6 \\
-5 & 0 & 7 \\
4 & -8 & 9 \\
0 & 7 & -3 \\
1 & 5 & -11
\end{pmatrix}
```

Se unen dos matrices la C trasp y la E una arriba de la otra

## Matriz identidad

Creamos con la sentencia **identity** se indica el Nº de filas y columnas

```math
\mathrm{identity}(5) = \begin{pmatrix}
1 & 0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 \\
0 & 0 & 0 & 1 & 0 \\
0 & 0 & 0 & 0 & 1
\end{pmatrix}
```

## Matriz diagonal

**Con la sentencia diag** se indica una matriz de una columna previamente creado
(o sea un vector el cual será la diagonal)

```math
V := \begin{pmatrix}
2 \\
-4 \\
6 \\
-5 \\
0
\end{pmatrix}
\qquad
\mathrm{diag}(V) = \begin{pmatrix}
2 & 0 & 0 & 0 & 0 \\
0 & -4 & 0 & 0 & 0 \\
0 & 0 & 6 & 0 & 0 \\
0 & 0 & 0 & -5 & 0 \\
0 & 0 & 0 & 0 & 0
\end{pmatrix}
```

## Matriz triangular

Para triangular una matriz existente usamos la sentencia **rref** ,recordar esta
sentencia cuando resolvamos Sistemas de Ecuaciones ya que me permite llegar a un
Sistema Equivalente. Lo aplicamos en las matrices D y E ya están definidas

```math
\mathrm{rref}(D) = \begin{pmatrix}
1 & 0 & 0 & 0.7 & -0.3 \\
0 & 1 & 0 & 1.4 & -1.842 \\
0 & 0 & 1 & -0.6 & 0.097
\end{pmatrix}
\qquad
\mathrm{rref}(E) = \begin{pmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 1
\end{pmatrix}
```

## Rango de una matriz

Con la sentencia **rank** entre paréntesis ponemos el nombre de la matriz, la
aplicaremos para las matrices definidas anteriormente

```math
\mathrm{rank}(A) = 2
\qquad
\mathrm{rank}(E) = 3
\qquad
\mathrm{rank}(C) = 2
```

```math
\mathrm{rank}(B) = 1
\qquad
\mathrm{rank}(D) = 3
```

**Veremos un caso muy curioso**: Donde generamos mediante una ley una matriz muy
grande de 18 filas por 15 columnas luego calcularemos su Rango, sorpresivamente
veremos que da 1

```math
e := 0 \,..\, 17
\qquad
d := 0 \,..\, 14
```

Ley o Función:

```math
G_{e,d} := e \cdot (d - 1)
```

G =

| <!-- vacío --> | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
| -: | -: | -: | -: | -: | -: | -: | -: | -: | -: | -: | -: | -: | -: | -: | -: |
| **0** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **1** | -1 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| **2** | -2 | 0 | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 |
| **3** | -3 | 0 | 3 | 6 | 9 | 12 | 15 | 18 | 21 | 24 | 27 | 30 | 33 | 36 | 39 |
| **4** | -4 | 0 | 4 | 8 | 12 | 16 | 20 | 24 | 28 | 32 | 36 | 40 | 44 | 48 | 52 |
| **5** | -5 | 0 | 5 | 10 | 15 | 20 | 25 | 30 | 35 | 40 | 45 | 50 | 55 | 60 | 65 |
| **6** | -6 | 0 | 6 | 12 | 18 | 24 | 30 | 36 | 42 | 48 | 54 | 60 | 66 | 72 | 78 |
| **7** | -7 | 0 | 7 | 14 | 21 | 28 | 35 | 42 | 49 | 56 | 63 | 70 | 77 | 84 | 91 |
| **8** | -8 | 0 | 8 | 16 | 24 | 32 | 40 | 48 | 56 | 64 | 72 | 80 | 88 | 96 | 104 |
| **9** | -9 | 0 | 9 | 18 | 27 | 36 | 45 | 54 | 63 | 72 | 81 | 90 | 99 | 108 | 117 |
| **10** | -10 | 0 | 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 | 90 | 100 | 110 | 120 | 130 |
| **11** | -11 | 0 | 11 | 22 | 33 | 44 | 55 | 66 | 77 | 88 | 99 | 110 | 121 | 132 | 143 |
| **12** | -12 | 0 | 12 | 24 | 36 | 48 | 60 | 72 | 84 | 96 | 108 | 120 | 132 | 144 | 156 |
| **13** | -13 | 0 | 13 | 26 | 39 | 52 | 65 | 78 | 91 | 104 | 117 | 130 | 143 | 156 | 169 |
| **14** | -14 | 0 | 14 | 28 | 42 | 56 | 70 | 84 | 98 | 112 | 126 | 140 | 154 | 168 | 182 |
| **15** | -15 | 0 | 15 | 30 | 45 | 60 | 75 | 90 | 105 | 120 | 135 | 150 | 165 | 180 | 195 |
| **16** | -16 | 0 | 16 | 32 | 48 | 64 | 80 | 96 | 112 | 128 | 144 | 160 | 176 | 192 | 208 |
| **17** | -17 | 0 | 17 | 34 | 51 | 68 | 85 | 102 | 119 | 136 | 153 | 170 | 187 | 204 | 221 |

Determinamos su Rango

```math
\mathrm{rank}(G) = 1
```

Rango = 1 a pesar de su tamaño, según la definición de Rango implica es el orden
del mayor determinante no nulo es uno, verificaremos con submatrices

En paleta de Matrix vemos el **símbolo | x |**, con ella determinamos Rango de G
Creamos submatrices cuadradas de la matriz G tomadas al azar.

```math
F := \mathrm{submatrix}(G,3,6,5,8)
```

```math
F = \begin{pmatrix}
12 & 15 & 18 & 21 \\
16 & 20 & 24 & 28 \\
20 & 25 & 30 & 35 \\
24 & 30 & 36 & 42
\end{pmatrix}
\qquad
|F| = 0
```

determinante de 4x4 da nulo,

construimos una submatriz mas pequeña la llamos H

```math
H := \mathrm{submatrix}(G,9,11,12,14)
```

```math
H = \begin{pmatrix}
99 & 108 & 117 \\
110 & 120 & 130 \\
121 & 132 & 143
\end{pmatrix}
```

Calculamos su determinante

```math
|H| = 0
```

vemos que un determinante de 3x3 da nulo, construimos una submatriz mas pequeña
la llamamos M

```math
M := \mathrm{submatrix}(G,7,8,2,3)
```

```math
M = \begin{pmatrix}
7 & 14 \\
8 & 16
\end{pmatrix}
\qquad
|M| = 0
```

Vemos que el determinante es nulo

Creamos otra submatriz de 2x2 la llamamos N

```math
N := \mathrm{submatrix}(G,14,15,3,4)
```

```math
N = \begin{pmatrix}
28 & 42 \\
30 & 45
\end{pmatrix}
\qquad
|N| = 0
```

Vemos que el determiante es nulo

**Conclusión: vemos que buscando matrices al azar todos los determinantes dan
cero hasta las de 2x2, por lo tanto el único determinante no nulo es el de un
elemento, con lo que comprobamos que el rango es 1. Como ejercicio pruebe con
otras submatrices y verifique.**

## Notas sobre el original

- Se conservan las erratas «es este caso» (por «en este caso»), «subindice», «en
  mediante la teclas», «recodar», «llamos», «determiante» y el paréntesis sin
  cerrar de «(Nº de columnas.».
- «Rango = 1 a pesar de su tamaño, según la definición de Rango implica es el
  orden del mayor determinante no nulo es uno» está redactado así.
- La tabla de G es la salida de Mathcad, con los índices de fila (0 a 17) y de
  columna (0 a 14); sus 270 valores salen del texto del gráfico incrustado.
- Las páginas se leyeron con las coordenadas de sus cuadros en el RTF:
  LibreOffice las superpone al renderizar.
