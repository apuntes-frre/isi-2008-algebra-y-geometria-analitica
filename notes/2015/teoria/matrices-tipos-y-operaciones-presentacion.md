# Matrices: definición, tipos y operaciones (presentación)

> Transcripción de `Power point Matrices 1.pptx` (29 diapositivas), presentación
> de la Unidad 2 de Álgebra y Geometría Analítica de la UTN FRRe. El archivo no
> imprime autor y su fecha de última modificación es 2015-04-14. Cada
> diapositiva lleva el pie «matrices» y su número; los títulos que se ven en
> mayúsculas se transcriben con mayúscula inicial. Las fórmulas están en el
> archivo como objetos de ecuación o como imágenes y se transcriben como
> fórmulas. [Procedencia y revisión](../../../resources/2015/fuentes.md).

## Diapositiva 1. Bibliografía

- ALGEBRA LINEAL; GERBER, HARVEY ; 1992; IBEROAMERICANA-MEXICO
- ALGEBRA LINEAL; GROSSMAN, STANLEY I. ; 2008 ; MCGRAW HILL-MEXICO
- ALGEBRA Y GEOMETRIA ANALITICA; GOICOECHEA, NOEMI G. O.; GASPARINI, MARIA ROSA
  U.N.N.E. FACULTAD DE INGENIERIA; 2003; U.N.N.E. FACULTAD DE ING.-CHACO
- ALGEBRA LINEAL; POOLE, DAVID ; 2005; THOMSON-MEXICO

## Diapositiva 2. Matrices

- El concepto de matriz
- Operaciones con matrices
- Propiedades de las operaciones con matrices

## Diapositiva 3. El concepto de matriz

Supongamos que un fabricante de bebidas gaseosas tiene cuatro plantas. En cada
una de ellas se fabrica tres tipos de gaseosas. Se nos solicita información
sobre la cantidad de productos elaborados en cada planta en el transcurso de una
semana.

¿Cómo presentamos esta información?

| <!-- vacío --> | Planta 1 | Planta 2 | Planta 3 | Planta 4 |
| -- | -- | -- | -- | -- |
| Prod. 1 | 560 | 270 | 400 | 150 |
| Prod. 2 | 300 | 200 | 350 | 200 |
| Prod. 3 | 400 | 350 | 200 | 350 |

## Diapositiva 4. Definición

**Definición:** Una matriz A de clase “mxn” es un arreglo rectangular de m.n
números reales ordenados en “m” renglones (o filas) y “n” columnas.

Simbólicamente:

```math
A = \left[ a_{ij} \right] = \begin{pmatrix} a_{11} & a_{12} & \cdots & a_{1n}
\\ a_{21} & a_{22} & \vdots & a_{2n}
\\ \vdots & \vdots & \ddots & \vdots
\\ a_{m1} & a_{m2} & \cdots & a_{mn} \end{pmatrix}
```

Un elemento genérico de A se simboliza : a<sub>ij</sub>

El primer subíndice(i) indica la fila donde está ubicado el elemento

$`1 \leq i \leq m`$.

El segundo subíndice (j) indica la columna donde está ubicado dicho elemento

$`1 \leq j \leq n`$

## Diapositiva 5. Ejemplos

Ejemplos:

```math
P = \begin{pmatrix} 3 & 0 & 1
\\ -5 & \frac{2}{5} & 0
\\ 9 & -8 & 1 \end{pmatrix} \qquad S = \begin{bmatrix} 5 & -2 & 1
\\ 6 & 0 & 0 \end{bmatrix}
```

```math
B = \begin{pmatrix} 7 \\ 2 \end{pmatrix} \qquad C = \begin{pmatrix} 2 & 7 & -8 & 10 \end{pmatrix}
```

## Diapositiva 6. Igualdad de matrices

- Sean las matrices:

```math
A = \begin{pmatrix} 3 & 0 & 1
\\ 2 & 1 & 0
\\ 7 & -8 & 2 \end{pmatrix} \quad B = \begin{pmatrix} 1 & 0 & 3
\\ 2 & 1 & 2
\\ 7 & -8 & 0 \end{pmatrix} \quad C = \begin{pmatrix} 3 & 0 & 1
\\ 2 & 1 & 0
\\ 7 & -8 & 2 \end{pmatrix}
```

```math
D = \begin{pmatrix} 3 & 5
\\ 3 & -2
\\ 7 & 0 \end{pmatrix} \quad E = \begin{pmatrix} 3 & 3 & 7
\\ 5 & -2 & 0 \end{pmatrix}
```

¿ Que matrices son iguales?

## Diapositiva 7. Matrices iguales

Definición: Dos matrices A y B son iguales si:

- Son del mismo tamaño
- Los elementos correspondientes son iguales

## Diapositiva 8. Matrices especiales

Sea la matriz A de clase mxn. Definimos:

**MATRIZ RECTANGULAR:** Si m es distinto a n, A se llama matriz rectangular.

Ejemplo:

```math
C = \begin{pmatrix} 8 & 3 & 0
\\ 3 & 7 & 6 \end{pmatrix}
```

## Diapositiva 9. Matriz fila y matriz columna

**MATRIZ FILA:** Si m es igual a 1, A se llama matriz fila o vector fila

```math
A = \begin{pmatrix} 2 & 7 & -8 & 10 \end{pmatrix}
```

**MATRIZ COLUMNA:** Si n es igual a 1, A se llama matriz columna o vector
columna

```math
A = \begin{pmatrix} 9 \\ 7 \\ 0 \end{pmatrix}
```

## Diapositiva 10. Matriz cuadrada

Si m es igual a n, A se llama matriz cuadrada.

```math
A = \begin{pmatrix} 8 & 0 & 1
\\ 4 & 5 & 4
\\ -7 & 3 & 2 \end{pmatrix}
```

## Diapositiva 11. Matriz diagonal

Si A es cuadrada y además $`a_{ij} = 0`$ siempre que i sea distinto a j, A se
llama matriz diagonal.

```math
A = \begin{pmatrix} 8 & 0 & 0
\\ 0 & 5 & 0
\\ 0 & 0 & 2 \end{pmatrix}
```

## Diapositiva 12. Matriz escalar

Si A es diagonal y además $`\forall i : a_{ii} = k`$, siendo k un número real
distinto a cero, A se llama matriz escalar.

```math
A = \begin{pmatrix} 3 & 0 & 0
\\ 0 & 3 & 0
\\ 0 & 0 & 3 \end{pmatrix}
```

## Diapositiva 13. Matriz identidad

La matriz identidad de dimensión nxn, denotada I<sub>n</sub> es la matriz cuyos
elementos sobre la diagonal principal son iguales a 1, y todas las otras
entradas son iguales a cero.

```math
I_2 = \begin{pmatrix} 1 & 0
\\ 0 & 1 \end{pmatrix}
```

## Diapositiva 14. Matrices diagonal, escalar e identidad

Matriz Diagonal:

```math
A = \begin{pmatrix} 6 & 0 & 0
\\ 0 & 7 & 0
\\ 0 & 0 & -5 \end{pmatrix}
```

Matriz Escalar:

```math
B = \begin{pmatrix} 5 & 0 & 0
\\ 0 & 5 & 0
\\ 0 & 0 & 5 \end{pmatrix}
```

Matriz Identidad:

```math
I = \begin{pmatrix} 1 & 0 & 0
\\ 0 & 1 & 0
\\ 0 & 0 & 1 \end{pmatrix}
```

## Diapositiva 15. Matriz nula

- Es la matriz en la que todas las entradas son iguales a cero.

```math
N = \begin{pmatrix} 0 & 0
\\ 0 & 0 \end{pmatrix} \qquad N = \begin{pmatrix} 0 & 0 & 0
\\ 0 & 0 & 0 \end{pmatrix}
```

## Diapositiva 16. Matriz transpuesta

- Sea A una matriz mxn. La matriz transpuesta, denotada como $`A^T`$ es la
  matriz cuyas columnas son las filas de A.

```math
\mathit{Si}\ A = \left[ a_{ij} \right]_{nxm} \rightarrow A^T = \left[ a_{ji} \right]_{mxn}
```

```math
A = \begin{pmatrix} 2 & 9
\\ -5 & 1
\\ 0 & 4
\\ 7 & 3 \end{pmatrix} \longrightarrow A^T = \begin{pmatrix} 2 & -5 & 0 & 7
\\ 9 & 1 & 4 & 3 \end{pmatrix}
```

## Diapositiva 17. Matriz opuesta

- La opuesta de una matriz $`A_{mxn}`$ es la matriz - $`A_{mxn}`$ en la que los
  elementos correspondientes son números opuestos a los de A.

```math
A = \begin{pmatrix} 2 & -{}^{4}\!/_{3}
\\ -3 & 5
\\ 0 & 9 \end{pmatrix} \longrightarrow -A = \begin{pmatrix} -2 & {}^{4}\!/_{3}
\\ 3 & -5
\\ 0 & -9 \end{pmatrix}
```

## Diapositiva 18. Matriz simétrica

- Una matriz cuadrada es simétrica si es igual a su transpuesta

```math
A = \begin{pmatrix} 3 & 0 & 5
\\ 0 & 6 & 9
\\ 5 & 9 & 2 \end{pmatrix} \Rightarrow A^T = \begin{pmatrix} 3 & 0 & 5
\\ 0 & 6 & 9
\\ 5 & 9 & 2 \end{pmatrix}
```

## Diapositiva 19. Matriz antisimétrica

- Una matriz cuadrada es antisimétrica si es igual a la opuesta de su
  transpuesta.

```math
A = -A^T
```

- ¿Cuál es antisimétrica?

```math
A = \begin{pmatrix} 2 & 1 & -3
\\ -1 & 3 & 5
\\ 3 & -5 & 0 \end{pmatrix} \quad B = \begin{pmatrix} -1 & 3 & 5
\\ -3 & 0 & 7
\\ -5 & -7 & -1 \end{pmatrix} \quad C = \begin{pmatrix} 0 & 8 & -5
\\ -8 & 0 & 3
\\ 5 & -3 & 0 \end{pmatrix}
```

## Diapositiva 20. Matriz triangular superior

- Sea A una matriz cuadrada,

A es Triangular Superior
$`\Leftrightarrow a_{ij} = 0 \quad \forall i \rangle j`$

```math
A = \begin{pmatrix} 2 & -1 & 9
\\ 0 & 6 & 3
\\ 0 & 0 & 7 \end{pmatrix}
```

## Diapositiva 21. Matriz triangular inferior

- Sea A una matriz cuadrada,

A es Triangular Inferior
$`\Leftrightarrow a_{ij} = 0 \quad \forall i \langle j`$

```math
A = \begin{pmatrix} 5 & 0 & 0
\\ 9 & 6 & 0
\\ -3 & 0 & -2 \end{pmatrix}
```

## Diapositiva 22. Operaciones con matrices

**Suma de matrices:** Sean $`A = [a_{ij}]`$ y $`B = =[b_{ij}]`$ matrices de la
misma dimensión mxn. La suma A+B es la matriz $`C = [c_{ij}]`$ de dimensión mxn,
donde

```math
c_{ij} = a_{ij} + b_{ij}
```

esto es, la suma de las entradas correspondientes.

## Diapositiva 23. Ejemplo de suma

- Ejemplo:

```math
\begin{pmatrix} 1 & 2 & -4
\\ 0 & 3 & -1 \end{pmatrix} + \begin{pmatrix} -1 & 0 & 2
\\ 1 & -5 & -1 \end{pmatrix} = \begin{pmatrix} 0 & 2 & -2
\\ 1 & -2 & -2 \end{pmatrix}
```

## Diapositiva 24. Propiedades

Sea $`M_{mxn}`$ el conjunto de todas las matrices de orden mxn

a) Ley de cierre: $`\forall A, B \in M_{mxn} : A+B = S \in M_{mxn}`$

b) Propiedad Conmutativa : $`\forall A, B \in M_{mxn} : A+B = B+A`$

c) Propiedad Asociativa: $`\forall A, B, C \in M_{mxn} : (A+B)+C = A+(B+C)`$

## Diapositiva 25. Elemento neutro y opuestos

d) Existencia de Elemento Neutro :

```math
\exists N (\text{Matriz Nula}) \in M_{mxn} / \forall A \in M_{mxn} : A+N = N+A = A
```

e)Existencia de elementos opuestos:

```math
\forall A \in M_{mxn} \exists -A \in M_{mxn} / -A+A = A+(-A) = N
```

```math
(M_{mxn}, +) \ \text{Grupo Abeliano}
```

## Diapositiva 26. Otra propiedad

- Otra propiedad:

```math
(A+B+ \dots +M)^T = A^T + B^T + \dots M^T
```

- ACTIVIDAD: Demostrar la Propiedad conmutativa de la suma de matrices.

## Diapositiva 27. Resta de matrices

Sean $`A = [a_{ij}]`$ y $`B = =[b_{ij}]`$ matrices de la misma dimensión mxn. La
resta **A-B =A+(-B).**

**Ejemplo:**

```math
\begin{pmatrix} 5 & 2 & -4
\\ 0 & 3 & -7 \end{pmatrix} - \begin{pmatrix} -6 & 0 & -2
\\ 1 & 4 & -1 \end{pmatrix} = \begin{pmatrix} 5 & 2 & -4
\\ 0 & 3 & -7 \end{pmatrix} + \begin{pmatrix} 6 & 0 & 2
\\ -1 & -4 & 1 \end{pmatrix}
```

```math
= \begin{pmatrix} 11 & 2 & -2
\\ -1 & -1 & -6 \end{pmatrix}
```

## Diapositiva 28. Producto de una matriz por un número real

- Para multiplicar un escalar por una matriz se multiplica el escalar por todos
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

## Diapositiva 29. Propiedades

Sean $`A, B \in M_{mxn} \, , \, \lambda_1, \lambda_2 \in R`$

1. $`\lambda_1.(A+B) = \lambda_1.A + \lambda_1.B`$
1. $`(\lambda_1 + \lambda_2).A = \lambda_1.A + \lambda_2.A`$
1. $`(\lambda_1.\lambda_2).A = \lambda_1.(\lambda_2.A)`$
1. $`1 \in R : 1.A = A.1 = A`$
1. $`0 \in R : 0.A = A.0 = N`$ (matriz Nula)
1. Sea N la matriz Nula : $`\lambda_1.N = N`$

## Notas sobre el original

Se conservaron sin corregir:

- Diapositiva 4: en la segunda fila de la matriz genérica figura «⋮» donde
  corresponde «⋯».
- Diapositiva 6: «¿ Que matrices son iguales?» sin tilde.
- Diapositiva 16: el texto dice «Sea A una matriz mxn» y la fórmula usa
  $`[a_{ij}]_{nxm}`$ y $`[a_{ji}]_{mxn}`$.
- Diapositivas 20 y 21: los signos de mayor y menor están dibujados como «⟩» y
  «⟨».
- Diapositivas 22 y 27: «B= =[bij]», con un signo «=» repetido.
- Diapositiva 26: falta el signo «+» antes de $`M^T`$ en el segundo miembro.

La diapositiva 11 tiene además un objeto de ecuación vacío, que no se ve.
