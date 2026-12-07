# Sistemas de ecuaciones con Mathcad

> Transcripción de `4-Sist_Ecuacion_Hoja_1_2_3_.doc` (3 páginas según
> LibreOffice), guía de la cátedra de Álgebra y Geometría Analítica sobre el uso
> del programa Mathcad. El encabezado de las páginas dice «U.T.N.– F.R.
> Resistencia — CATEDRA ALGEBRA Y GEOMETRIA ANALITICA — Uso de la Herramienta
> informática - Programa Mathcad» y el pie, «Ing. Mattei – V 2013 - Mathcad 14».
> [Procedencia y revisión](../../../resources/2013/fuentes.md).

Hay una versión anterior de la misma guía:
[sistemas de ecuaciones, 2005](../../2005/practica/sistemas-de-ecuaciones-con-mathcad.md).

## 3 - Sistemas de ecuaciones

Como indicamos anteriormente existen varias opciones de resolver estos sistemas.
Primeramente aplicaremos la sentencia **solve** la encontramos abriendo siempre
toolbars -- symbolic -- solve.Primeramente damos el nombre a un vector por
ejemplo v seguido shift :(:=) y allí insertamos una matriz de tantas filas como
ecuaciones y de una columna, en cada fila escribimos las ecuaciones al final el
signo = lo hacemos con **ctrl+** y luego el témino independiente a continuacion
la sentencia **solve y en el guarda espacio insertar una matriz de Nº de filas
como variable y una columna y cargo las variables,** luego click fuera de cuadro
y aparece el resultado.

Resolvemos el siguiente Sistema:

```math
\begin{cases}
x + y + z = 3
\\ -y + 6z = 2
\\ x + 3y - z = -1
\end{cases}
```

### Analizamos el Sist. por el teorema de Rouche Fobrenius

```math
B := \begin{pmatrix}
1 & 1 & 1
\\ 0 & -1 & 6
\\ 1 & 3 & -1
\end{pmatrix}
\quad \text{Matriz coeficientes} \qquad
B1 := \begin{pmatrix}
1 & 1 & 1 & 3
\\ 0 & -1 & 6 & 2
\\ 1 & 3 & -1 & -1
\end{pmatrix}
\quad \text{Matriz ampliada}
```

```math
\mathrm{rank}(B) = 3
\qquad
\mathrm{rank}(B1) = 3
```

Nº incog: 3   Nº ecuac: 3   **S.C.D** (sol. única)

### Resolvemos usando la sentencia : resolver

*\[Objeto de Mathcad sin vista previa en el original: no se pudo recuperar su
contenido.\]*

otra Forma

```math
v := \begin{pmatrix}
x + y + z = 3
\\ -y + 6z = 2
\\ x + 3y - z = -1
\end{pmatrix}
\left| \;
\begin{array}{l}
\mathrm{resolver}
\\ \begin{pmatrix}
x
\\ y
\\ z
\end{pmatrix}
\end{array}
\right.
\rightarrow
\begin{pmatrix}
5 & -2 & 0
\end{pmatrix}
```

```math
v := \begin{pmatrix}
x + y + z = 3
\\ -y + 6z = 2
\\ x + 3y - z = -1
\end{pmatrix}
\mathrm{resolver},
\begin{pmatrix}
x
\\ y
\\ z
\end{pmatrix}
\rightarrow
\begin{pmatrix}
5 & -2 & 0
\end{pmatrix}
```

Solución del sistema **{ 5 ; -2 ; 0 }**

Verificamos:

**1ºEcuac.** $`5 - 2 = 3`$   **2º Ecuac** $`2 + 0 = 2`$   **3º Ecuac**
$`5 - 2 \cdot 3 = -1`$   Verifican

## Resolvemos un Sistema de 4x4. Este Sistema lo resolvemos por varios métodos

```math
\begin{cases}
-x + 3y + z + 6w = -5
\\ 9x - y + 5z + 12w = -1
\\ 3x - 2y - 4z + 3w = -2
\\ -x + 12y - 6z + 9z = -10
\end{cases}
```

Previamente analizamos por el teorema de Rouche --Frobenius, para lo cual
creamos la matriz de los coeficientes A y la matris ampliada A1

```math
A := \begin{pmatrix}
-1 & 3 & 1 & 6
\\ 9 & -1 & 5 & 12
\\ 3 & -2 & -4 & 3
\\ -1 & 12 & -6 & 9
\end{pmatrix}
\qquad
A1 := \begin{pmatrix}
-1 & 3 & 1 & 6 & -5
\\ 9 & -1 & 5 & 12 & -1
\\ 3 & -2 & -4 & 3 & -2
\\ -1 & 12 & -6 & 9 & 10
\end{pmatrix}
```

Nota:Aquí para crear A1 podemos usar como base la Matrz A y con la la sentencia
matrix **- insertar poner en Rows= 0 y Columns=1** y me crea los espacios para
que complete la columna términos independientes.

Analizamos el valor del Rango de la matriz de los coficientes y la ampliada

```math
\mathrm{rank}(A) = 4
\qquad
\mathrm{rank}(A1) = 4
```

Rango A= Rango A´=Nº incog **S.C.D Sol única**

### Usamos la sentencia: resolver

```math
u := \begin{pmatrix}
-x + 3y + z + 6w = -5
\\ 9x - y + 5z + 12w = -1
\\ 3x - 2y - 4z + 3w = -2
\\ -x + 12y - 6z + 9w = 10
\end{pmatrix}
\left| \;
\begin{array}{l}
\mathrm{solve}
\\ \begin{pmatrix}
x
\\ y
\\ z
\\ w
\end{pmatrix}
\end{array}
\right.
\rightarrow
\begin{pmatrix}
\dfrac{35}{16} & \dfrac{17}{8} & -\dfrac{1}{16} & -\dfrac{73}{48}
\end{pmatrix}
```

Conj. Solución = **{ 35/16 ; 17 /8 ; -1/16 ; -73/48 }**

Verificamos:

```math
\frac{-35}{16} + 3 \cdot \frac{17}{8} + \frac{-1}{16} - 6 \cdot \frac{73}{48} = -5
```

```math
9 \cdot \frac{35}{16} - \frac{17}{8} + 5 \cdot \frac{-1}{16} + 12 \left( \frac{-73}{48} \right) = -1
```

```math
3 \cdot \frac{35}{16} - 2 \cdot \frac{17}{8} - 4 \cdot \frac{-1}{16} + 3 \left( \frac{-73}{48} \right) = -2
```

```math
\frac{-35}{16} + 12 \cdot \frac{17}{8} - 6 \cdot \frac{-1}{16} + 9 \cdot \left( \frac{-73}{48} \right) = 10
```

### Resolvemos el mismo Sistema de Ecuaciones por Regla de Cramer

```math
AX := \begin{pmatrix}
-5 & 3 & 1 & 6
\\ -1 & -1 & 5 & 12
\\ -2 & -2 & -4 & 3
\\ 10 & 12 & -6 & 9
\end{pmatrix}
\qquad
|AX| = -7.56 \times 10^{3}
```

```math
AY := \begin{pmatrix}
-1 & -5 & 1 & 6
\\ 9 & -1 & 5 & 12
\\ 3 & -2 & -4 & 3
\\ -1 & 10 & -6 & 9
\end{pmatrix}
\qquad
|AY| = -7.344 \times 10^{3}
```

```math
AZ := \begin{pmatrix}
-1 & 3 & -5 & 6
\\ 9 & -1 & -1 & 12
\\ 3 & -2 & -2 & 3
\\ -1 & 12 & 10 & 9
\end{pmatrix}
\qquad
|AZ| = 216
```

```math
AW := \begin{pmatrix}
-1 & 3 & 1 & -5
\\ 9 & -1 & 5 & -1
\\ 3 & -2 & -4 & -2
\\ -1 & 12 & -6 & 10
\end{pmatrix}
\qquad
|AW| = 5.256 \times 10^{3}
```

Recordamos que ya teniamos definida la matriz de los coeficientes A

```math
|A| = -3.456 \times 10^{3}
```

Aplicando **Regla de Cramer**

```math
x := \frac{|AX|}{|A|}
\qquad
x = 2.188
```

```math
y := \frac{|AY|}{|A|}
\qquad
y = 2.125
```

```math
z := \frac{|AZ|}{|A|}
\qquad
z = -0.063
```

```math
w := \frac{|AW|}{|A|}
\qquad
w = -1.521
```

Resolviendo las fracciones de la solución veo que son iguales

### Resolvemos el Sistema de Ecuaciones Reduciendo el Sistema por Gauss-Jordan

para, recordando que mediante operaciones elementales tragulamos la Matriz
ampliada de manera de despejar directamenta cada incognita, esta operación el
progama MatCad como ya vimos la realiza con la sentencia **rref(matriz)**

```math
\mathrm{rref}(A1) = \begin{pmatrix}
1 & 0 & 0 & 0 & 2.188
\\ 0 & 1 & 0 & 0 & 2.125
\\ 0 & 0 & 1 & 0 & -0.063
\\ 0 & 0 & 0 & 1 & -1.521
\end{pmatrix}
```

de aquí despejamos directamente los valores, dando

w= -1.521 ; z= -0.063 ; y=2.125 ; x= 2.188 .Como vemos

son iguales los valores a los determinados con los otros sistemas.

## LSOLVE

Resolveremos usando la sentencia **lsolve** para el sistema de 4 x 4 que ya
definimos manera recomendada para una resolución rápida

```math
A = \begin{pmatrix}
-1 & 3 & 1 & 6
\\ 9 & -1 & 5 & 12
\\ 3 & -2 & -4 & 3
\\ -1 & 12 & -6 & 9
\end{pmatrix}
\qquad
I := \begin{pmatrix}
-5
\\ -1
\\ -2
\\ 10
\end{pmatrix}
```

```math
\mathrm{lsolve}(A,I) = \begin{pmatrix}
2.188
\\ 2.125
\\ -0.063
\\ -1.521
\end{pmatrix}
\qquad
\mathrm{soln} := \mathrm{lsolve}(A,I)
```

Verificación

```math
A \cdot \mathrm{soln} = \begin{pmatrix}
-5
\\ -1
\\ -2
\\ 10
\end{pmatrix}
```

## Notas sobre el original

- El primer objeto «resolver», anterior a «otra Forma», tiene la vista previa en
  blanco y su contenido no se transcribió.
- La cuarta ecuación del sistema de 4x4 está escrita `-x+12y-6z+9z=- 10`, pero
  las matrices, la sentencia `solve` y las verificaciones usan 9w y el término
  independiente 10. Se dejó como está.
- Se conservan las erratas «Fobrenius», «témino», «continuacion», «matris»,
  «Matrz», «la la sentencia», «coficientes», «teniamos», «tragulamos»,
  «directamenta», «incognita», «progama» y «MatCad».
- Los subrayados que Mathcad pone en los nombres no se reproducen.
- Las páginas usan cuadros flotantes que LibreOffice superpone; el orden de
  lectura se reconstruyó con las posiciones guardadas en el documento.
