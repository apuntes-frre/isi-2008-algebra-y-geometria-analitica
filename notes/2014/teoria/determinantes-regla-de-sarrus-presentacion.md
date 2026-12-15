# Determinantes: órdenes 1, 2 y 3 y regla de Sarrus (presentación)

> Transcripción de `DETERMINANTES_1_.pptx` (6 diapositivas), presentación de la
> Unidad 3 de Álgebra y Geometría Analítica de la UTN FRRe. El archivo no
> imprime autor y su fecha de última modificación es 2014-11-05. Cada
> diapositiva lleva el pie «UTN FRRe» y su número; los títulos se ven en
> mayúsculas por el estilo del tema y se transcriben con mayúscula inicial. Las
> fórmulas están en el archivo como objetos de ecuación y se transcriben como
> fórmulas. [Procedencia y revisión](../../../resources/2014/fuentes.md).

## Diapositiva 1. Portada

Álgebra y Geometría Analítica

## Diapositiva 2. Determinantes

Determinante es toda función que asigna a cada matriz cuadrada un escalar
llamado DETERMINANTE de la matriz.

Si la matriz es de orden 1x1:

```math
M = (a_{11}) \quad \Rightarrow \quad \det(A) = |A| = a_{11}
```

## Diapositiva 3

Si la matriz es de orden 2x2:

```math
A = \begin{bmatrix} a_{11} & a_{12}
\\ a_{21} & a_{22} \end{bmatrix} \Rightarrow \det(A) = |A| = a_{11} . a_{22} - a_{21} . a_{12}
```

El orden del determinante es igual al orden de la matriz

## Diapositiva 4. Regla de Sarrus

Si la matriz es de orden 3, el determinante se calcula aplicando la Regla de
Sarrus:

Se suman los productos formados por los elementos de la **diagonal principal** y
los de las **diagonales paralelas** con su correspondiente **vértice opuesto**.

![Regla de Sarrus, términos que se suman: A igual al determinante de a11 a12 a13, a21 a22 a23, a31 a32 a33, con la diagonal principal en verde y las diagonales paralelas en amarillo y marrón](../../../resources/2014/determinantes-presentaciones/regla-de-sarrus/diap-04-terminos-que-se-suman.png)

## Diapositiva 5

Se restan los productos formados por los elementos de la **diagonal secundaria**
y los de las **diagonales paralelas** con su correspondiente **vértice
opuesto**.

![Regla de Sarrus, términos que se restan: A igual al determinante de a11 a12 a13, a21 a22 a23, a31 a32 a33, con la diagonal secundaria en verde y las diagonales paralelas en amarillo y marrón](../../../resources/2014/determinantes-presentaciones/regla-de-sarrus/diap-05-terminos-que-se-restan.png)

## Diapositiva 6

Ejemplo: Consideremos la matriz A

```math
A = \begin{pmatrix} 1 & 4 & 3
\\ -2 & 3 & 1
\\ 4 & 2 & 0 \end{pmatrix} \Rightarrow \textit{calculamos el determinante} \begin{vmatrix} 1 & 4 & 3
\\ -2 & 3 & 1
\\ 4 & 2 & 0 \end{vmatrix}
```

```math
|A| = 1.3.0 + (-2).2.3 + 4.1.4 - 4.3.3 - 2.1.1 - (-2).4.0 = -34
```

## Notas sobre el original

Estas notas señalan particularidades del original que se conservaron tal como
figuran; no son correcciones.

- Diapositivas 3 y 6: el texto de la diapositiva forma parte del objeto de
  ecuación («Si la matriz es de orden 2x2:», «El orden del determinante es igual
  al orden de la matriz») y se transcribe como texto. En la diapositiva 3 la
  matriz va entre corchetes y en la 6, entre paréntesis.
- Diapositiva 2: la flecha entre la matriz y «det(A)» es una forma dibujada (una
  flecha azul), que se transcribe como `⇒`.
- Diapositiva 6: la frase «calculamos el determinante» está en negrita cursiva
  dentro de la ecuación y no lleva el signo de igualdad antes del determinante.
- Las dos figuras de Sarrus (diapositivas 4 y 5) son rásteres de 144 × 74 px,
  con el texto alternativo «positivo» y «negativo». Son la versión en colores de
  las dos figuras de la página 2 del
  [apunte](../../2015/teoria/determinantes-apunte.md), que están en gris.
