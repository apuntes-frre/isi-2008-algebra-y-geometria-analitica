# Determinantes: axiomas, desarrollo por una línea, adjunta e inversa (presentación)

> Transcripción de `DETERMINANTES_2_.pptx` (23 diapositivas), presentación de la
> Unidad 3 de Álgebra y Geometría Analítica de la UTN FRRe. El archivo no
> imprime autor y su fecha de última modificación es 2014-11-05. Cada
> diapositiva lleva el pie «UTN FRRe» y su número; los títulos se ven en
> mayúsculas por el estilo del tema y se transcriben con mayúscula inicial. Las
> 31 fórmulas están en el archivo como objetos de ecuación y se transcriben como
> fórmulas. [Procedencia y revisión](../../../resources/2014/fuentes.md).

## Diapositiva 1. Portada

Álgebra y Geometría Analítica

## Diapositiva 2. Determinante: definición axiomática

Se llama determinante de la matriz A a la función de los vectores columna de
dicha matriz que satisface los siguientes axiomas:

```math
1)\ D(A_1 A_2 \ldots A_{\acute{\ }j}^{\acute{\ }} + A_j^{\acute{\ }\acute{\ }} \ldots A_n) = D(A_1 A_2 \ldots A_j^{\acute{\ }} \ldots A_n) + D(A_1 A_2 \ldots A_j^{\acute{\ }\acute{\ }} \ldots A_n)
```

```math
2)\ D(A_1 A_2 \ldots \lambda A_j \ldots A_n) = \lambda D(A_1 A_2 \ldots A_j \ldots A_n)
```

```math
3)\ D(A_1 A_2 \ldots A_j \ldots A_k \ldots A_n) = -D(A_1 A_2 \ldots A_k \ldots A_j \ldots A_n)
```

```math
4)\ D(I) = 1
```

## Diapositiva 3. Propiedades

1. Si dos columnas son iguales, el determinante vale cero.
1. Si una columna es nula, el determinante es nulo.
1. El determinante no varía si a una columna se le suma una combinación lineal
   de las restantes (n-1) columnas.
1. Si en un determinante las columnas son L.D. el determinante es nulo.
1. Si A y B son matrices cuadradas : D(A.B)=D(A). D(B)
1. El determinante de una matriz es igual al determinante de su transpuesta.

## Diapositiva 4. Consecuencia de la Propiedad 6

**Todas las propiedades enunciadas para las columnas son válidas para las
filas.**

## Diapositiva 5

<ins>**Actividad:**</ins>

Demostrar las propiedades 1 y 2

1. Si dos columnas son iguales, el determinante vale cero.
1. Si una columna es nula, el determinante es nulo

## Diapositiva 6. Menor complementario del elemento a<sub>ij</sub>

- Consideremos la matriz cuadrada A=\[a<sub>ij</sub>\] de orden n
- El menor complementario del elemento a<sub>ij</sub> de la matriz, es el
  determinante de la misma de orden (n-1), que se obtiene suprimiendo la fila i
  y la columna j.
- Si A=

```math
\begin{bmatrix} a_{11} & a_{12} & a_{13}
\\ a_{21} & a_{22} & a_{23}
\\ a_{31} & a_{32} & a_{33} \end{bmatrix}
```

Los menores complementarios de C<sub>1</sub>

```math
M_{11} = \begin{vmatrix} a_{22} & a_{23} \\ a_{32} & a_{33} \end{vmatrix} \qquad M_{21} = \begin{vmatrix} a_{12} & a_{13} \\ a_{32} & a_{33} \end{vmatrix} \qquad M_{31} = \begin{vmatrix} a_{12} & a_{13} \\ a_{22} & a_{23} \end{vmatrix}
```

## Diapositiva 7. Adjunto o cofactor del elemento a<sub>ij</sub>

- El adjunto o cofactor del elemento a<sub>ij</sub> es el siguiente producto:

```math
A_{ij} = (-1)^{i+j} . M_{ij} \Rightarrow \begin{cases} \textit{si } (i+j) \textit{ es par } A_{ij} = M_{ij} \\ \textit{si } (i+j) \textit{ es impar } A_{ij} = -M_{ij} \end{cases}
```

```math
A_{11} = (-1)^{1+1} . M_{11} = (-1)^{2} . \begin{vmatrix} a_{22} & a_{23} \\ a_{32} & a_{33} \end{vmatrix} = M_{11} \ , \qquad A_{21} = (-1)^{2+1} . M_{21} = (-1)^{3} . \begin{vmatrix} a_{12} & a_{13} \\ a_{32} & a_{33} \end{vmatrix} = -1 . M_{21}
```

## Diapositiva 8. Actividad

a) Hallar los adjuntos de la primera fila de A

b) Hallar los adjuntos de la segunda columna de A

```math
A = \begin{pmatrix} 1 & 4 & 3
\\ -2 & 3 & 1
\\ 4 & 2 & 0 \end{pmatrix}
```

## Diapositiva 9. Desarrollo de un determinante por los elementos de una línea

```math
\mathrm{Det}(A) = \begin{vmatrix} a_{11} & a_{12} & a_{13}
\\ a_{21} & a_{22} & a_{23}
\\ a_{31} & a_{32} & a_{33} \end{vmatrix} =
```

```math
= a_{11} a_{22} a_{33} + a_{21} a_{32} a_{13} + a_{12} a_{23} a_{31} - a_{31} a_{22} a_{13} - a_{32} a_{23} a_{11} - a_{21} a_{12} a_{33} =
```

Sacamos factor común los elementos de la primera col.

```math
= a_{11} (a_{22} a_{33} - a_{32} a_{23}) - a_{21} (a_{12} a_{33} - a_{32} a_{13}) + a_{31} (a_{12} a_{23} - a_{22} a_{13}) =
```

```math
= a_{11} . \begin{vmatrix} a_{22} & a_{23} \\ a_{32} & a_{33} \end{vmatrix} - a_{21} . \begin{vmatrix} a_{12} & a_{13} \\ a_{32} & a_{33} \end{vmatrix} + a_{31} \begin{vmatrix} a_{12} & a_{13} \\ a_{22} & a_{23} \end{vmatrix} = a_{11} A_{11} + a_{21} A_{21} + a_{31} A_{31}
```

## Diapositiva 10

**Generalizamos para la columna j:**

```math
\mathrm{Det}(A) = \sum_{i=1}^{n} a_{ij} . A_{ij}
```

**Generalizamos para la fila i:**

```math
\mathrm{Det}(A) = \sum_{j=1}^{n} a_{ij} . A_{ij}
```

## Diapositiva 11. Resolución de determinantes

REGLA DE SARRUS

↓

Solo para det. de orden 3

DESARROLLO POR LOS ELEMENTOS DE UNA LÍNEA

↓

Para det. de cualquier orden

## Diapositiva 12. Actividad

Calcular el valor del siguiente determinante:

```math
\begin{vmatrix} 2 & -3 & 0 & 1
\\ 5 & 4 & 2 & 0
\\ 1 & -1 & 0 & 3
\\ -2 & 1 & 0 & 0 \end{vmatrix}
```

¿Qué línea elegirías?

## Diapositiva 13. Propiedades

7.En todo determinante la suma de los productos de los elementos de una línea
por los adjuntos de una paralela es nula.

8.Si todos los elementos de una línea son nulos excepto uno de ellos, el
determinante es igual al producto del elemento no nulo por su correspondiente
adjunto.

9.El determinante de una matriz triangular es igual al producto de los elementos
de su diagonal principal.

## Diapositiva 14

**MATRIZ SINGULAR**: Una matriz cuadrada es singular cuando su determinante es
**nulo**

**MATRIZ REGULAR O NO SINGULAR**: Una matriz cuadrada es no singular cuando su
determinante es **no nulo**

## Diapositiva 15. Matriz adjunta

Dada una matriz A cuadrada se llama adjunta de A, a la matriz que se obtiene
reemplazando cada elemento de la transpuesta de A por su adjunto.

```math
A = \begin{pmatrix} a_{11} & a_{12} & \cdots & a_{1n}
\\ a_{21} & a_{22} & \ldots & a_{2n}
\\ \vdots & \vdots & \ddots & \vdots
\\ a_{n1} & a_{n2} & \cdots & a_{nn} \end{pmatrix} \Rightarrow \mathit{Adj} A = \begin{pmatrix} A_{11} & A_{21} & \cdots & A_{n1}
\\ A_{12} & A_{22} & \ldots & A_{n2}
\\ \vdots & \vdots & \ddots & \vdots
\\ A_{1n} & A_{2n} & \cdots & A_{nn} \end{pmatrix}
```

## Diapositiva 16. Ejemplo

Hallamos la adjunta de A

```math
A = \begin{pmatrix} 1 & 0 & 1
\\ 2 & 1 & 0
\\ 1 & 3 & 2 \end{pmatrix} \Rightarrow A^{T} = \begin{pmatrix} 1 & 2 & 1
\\ 0 & 1 & 3
\\ 1 & 0 & 2 \end{pmatrix}
```

```math
\mathit{Adj} A = \begin{pmatrix} + \begin{vmatrix} 1 & 3 \\ 0 & 2 \end{vmatrix} & - \begin{vmatrix} 0 & 3 \\ 1 & 2 \end{vmatrix} & + \begin{vmatrix} 0 & 1 \\ 1 & 0 \end{vmatrix}
\\ - \begin{vmatrix} 2 & 1 \\ 0 & 2 \end{vmatrix} & + \begin{vmatrix} 1 & 1 \\ 1 & 2 \end{vmatrix} & - \begin{vmatrix} 1 & 2 \\ 1 & 0 \end{vmatrix}
\\ + \begin{vmatrix} 2 & 1 \\ 1 & 3 \end{vmatrix} & - \begin{vmatrix} 1 & 1 \\ 0 & 3 \end{vmatrix} & + \begin{vmatrix} 1 & 2 \\ 0 & 1 \end{vmatrix} \end{pmatrix} = \begin{pmatrix} 2 & 3 & -1
\\ -4 & 1 & 2
\\ 5 & -3 & 1 \end{pmatrix}
```

## Diapositiva 17. Propiedad de la matriz adjunta

Para toda matriz cuadrada A, se cumple:

```math
A . \mathit{Adj} A = |A| . I
```

```math
\begin{array}{c|c}
A . \mathit{Adj} A & \begin{pmatrix} A_{11} & A_{21} & \cdots & A_{n1}
\\ A_{12} & A_{22} & \ldots & A_{n2}
\\ \vdots & \vdots & \ddots & \vdots
\\ A_{1n} & A_{2n} & \cdots & A_{nn} \end{pmatrix}
\\ \hline
\begin{pmatrix} a_{11} & a_{12} & \cdots & a_{1n}
\\ a_{21} & a_{22} & \ldots & a_{2n}
\\ \vdots & \vdots & \ddots & \vdots
\\ a_{n1} & a_{n2} & \cdots & a_{nn} \end{pmatrix} & \begin{pmatrix} |A| & 0 & \cdots & 0
\\ 0 & |A| & \ldots & 0
\\ \vdots & \vdots & \ddots & \vdots
\\ 0 & 0 & \cdots & |A| \end{pmatrix} = |A| . I
\end{array}
```

JUSTIFICAR!!

## Diapositiva 18. Matriz inversa

Una matriz cuadrada A admite inversa, si existe otra matriz cuadrada
A<sup>-1</sup> que conmuta con A y que verifica:

```math
A . A^{-1} = A^{-1} . A = I
```

(I : matriz identidad)

## Diapositiva 19

Una condición necesaria y suficiente para que una matriz A sea invertible es que
sea no singular.

```math
A \in M_{nxn} \textit{ es invertible} \Leftrightarrow |A| \neq 0
```

## Diapositiva 20. Propiedades

1. La inversa de una matriz es única
1. $`(A^{-1})^{-1} = A`$
1. $`(A^{T})^{-1} = (A^{-1})^{T}`$
1. Si A y B son matrices no singulares ( admiten inversa) entonces A.B es no
   singular y : $`(A.B)^{-1} = B^{-1} . A^{-1}`$
1. $`(A.A)^{-1} = A^{-1} . A^{-1}`$

## Diapositiva 21. Actividad

Demostrar las propiedades siguientes:

1. La inversa de una matriz es única
1. $`(A^{-1})^{-1} =A`$

## Diapositiva 22. Cálculo de la matriz inversa

- Por propiedad de la matriz adjunta:

```math
A . \mathit{Adj} A = |A| . I
```

```math
A . \frac{\mathit{Adj} A}{|A|} = \frac{|A| . I}{|A|}
```

Dividimos por $`|A| \neq 0`$

- Sabemos que $`A . A^{-1} = I`$ Por def. de matriz inversa
- Como la inversa es única:

```math
A^{-1} = \frac{\mathit{Adj} A}{|A|}
```

## Diapositiva 23. Actividad

a) Hallar la matriz inversa de la matriz A

```math
A = \begin{pmatrix} 1 & 0 & 1
\\ 2 & 1 & 0
\\ 1 & 3 & 2 \end{pmatrix}
```

b) Verificar

## Notas sobre el original

Estas notas señalan particularidades del original que se conservaron tal como
figuran; no son correcciones.

- Diapositiva 2: el título tiene dos renglones («DETERMINANTE» y «DEFINICIÓN
  AXIOMÁTICA»). Los rótulos «1)» a «4)» son texto de la diapositiva y las
  ecuaciones son objetos superpuestos. En el axioma 1, el primer A<sub>j</sub>
  lleva un acento agudo suelto antes de la «j» del subíndice, además del acento
  agudo del exponente; el segundo lleva dos. El apunte
  ([página 2](../../2015/teoria/determinantes-apunte.md)) usa acentos graves y,
  en el axioma 2, α en lugar de λ. En los axiomas de la presentación los puntos
  suspensivos son tres puntos tipeados.
- Diapositiva 3: la numeración de las propiedades difiere de la del apunte (aquí
  la 6 es la propiedad de la traspuesta, que el apunte numera como 1). Las
  propiedades 7 a 9 de la diapositiva 13 corresponden a las 8, 9 y 7 del apunte;
  la «7.En» no lleva espacio tras el punto.
- Diapositiva 5: la actividad repite el enunciado de las propiedades 1 y 2.
- Diapositiva 6: «Los menores complementarios de C<sub>1</sub>» (la columna 1).
- Diapositiva 7: en la segunda ecuación inferior, el resultado se escribe «=
  -1.M<sub>21</sub>». La diapositiva termina con una viñeta vacía antes de la
  ecuación.
- Diapositiva 9: las líneas de desarrollo son texto cursivo, salvo los
  determinantes, que son objetos de ecuación.
- Diapositiva 11: las dos flechas azules son formas dibujadas y se transcriben
  como «↓».
- Diapositiva 17: el rótulo «JUSTIFICAR!!» está en rojo; la ecuación
  `A.AdjA = |A|.I` está arriba a la derecha, junto al enunciado, y el esquema
  del producto se dibuja con dos líneas (una horizontal y una vertical).
- Diapositiva 20: la propiedad 5 se escribe `(A.A)^{-1}`, no `(A^2)^{-1}`.
- Diapositiva 22: en la primera ecuación, A multiplica a la fracción
  `AdjA / |A|`; la línea «Sabemos que … Por def. de matriz inversa» lleva la
  ecuación entre las dos frases.
- Las diapositivas 8, 12 y 23 plantean actividades sin resolver; no se
  resuelven.
