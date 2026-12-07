# Ecuaciones con una y dos incógnitas en Mathcad

> Transcripción de `4-Ecuac hoja 7-8.rtf` (3 páginas según LibreOffice), guía de
> la cátedra de Álgebra y Geometría Analítica sobre el uso del programa Mathcad.
> El encabezado de las páginas dice «U.T.N.– F.R. Resistencia — CATEDRA ALGEBRA
> Y GEOMETRIA ANALITICA — Uso de la Herramienta informática - Programa Mathcad».
> No imprime autor ni año.
> [Procedencia y revisión](../../../resources/2005/fuentes.md).

## Tema: ecuaciones y sistemas de ecuaciones

Mathcad tiene varias formas de resolver ecuaciones, según el tipo, aplicaremos
variantes según el tipo, queda abierta la invitación a seguir intentando
resolver por caminos distintos.

### 1- Ecuaciones con una incognita

Usamos la función **root (Raíz)** para resolver la ecuación
$`\boxed{x^2+x-5=0}`$, previamente graficaremos la ecuación para ver la
solución, o sea sus raices (en pág 19 se explica como hacer un gráfico).

```math
x := -10, -10.1 \,..\, 10
```

estos valores representa entre que intervalo quiero graficar mi ecuación

![Gráfico de x² + x − 5 para x entre −10 y 10](../../../resources/2005/ecuaciones-con-mathcad/grafico-ecuacion-cuadratica.png)

La función **root** me devuelve la raíz de la expresión que pongo como argumento
en la variable que le indico separada por una coma. Como en general existen
varias raíces, poe ello previamente debo indicar un valor estimado de la raiz,
en mi caso pongo x=1, luego root (la ecuación, la variable) poniendo = da el
valor de una raíz, si hay mas, repito con un valor aproximado en mi caso x=-1 y
sigo así con las otras raíces si no hay mas como en nuestro caso me dará valores
repetidos. **Tener en cuenta que cuando asigno un valor a una variable := ( lo
hago con Shift = ) y cuando debo tener el resultado = ( el signo =)**

```math
x := 1
```

```math
\mathrm{root}\left(x^2 + x - 5, x\right) = 1.791
```

```math
x := -1
```

```math
\mathrm{root}\left(x^2 + x - 5, x\right) = -2.791
```

```math
x := -3
```

```math
\mathrm{root}\left(x^2 + x - 5, x\right) = -2.791
```

valor repetido

El conjunto solución es: **{ -2,791 ; 1,791 }**

Resolvemos otra ecuación mas complicada $`2^{y} - y^{2}`$. Definimos la variable
"y" dado que ya usamos "x" en esta hoja y tomaría los valores que determinamos
en la ecuación anterior. Graficamos

```math
y := -10, -10.1 \,..\, 10
```

![Gráfico de 2^y − y² para y entre −12 y 12](../../../resources/2005/ecuaciones-con-mathcad/grafico-ecuacion-exponencial.png)

usamos la función root

```math
y := -2
```

```math
\mathrm{root}\left(2^{y} - y^{2}, y\right) = -0.767
```

```math
y := 1
```

```math
\mathrm{root}\left(2^{y} - y^{2}, y\right) = 2
```

```math
y := 8
```

```math
\mathrm{root}\left(2^{y} - y^{2}, y\right) = 4
```

como vemos le damos valores a la variable entre los intervalos de las raíces

El conjunto solución es: **{ - 0,767 ; 2,00 ; 4,00 }**

### 2- Ecuaciones con dos incognitas

Como en los casos anteriores previamente le daremos dos valores cualesquiera a
las variable con := (tipeando shift :) luego usaremos la función **given,** y a
continuación la ecuación a resolver, luego la función **Find(variables separadas
por comas) .** Resolveremos la ecuación $`\boxed{4z^2+3z-5w=10}`$**, el signo
igual a diferencia de las otras en esta ecuaciones se hace con tipeando “ctrl y
+”**

Como dijimos le damos valores cualesquiera a las variables, en nuestro caso z y
w, luego tipeamos la función Given:

```math
z := 1
```

```math
w := 1
```

```math
\mathrm{Given}
```

```math
4z^{2} + 3z - 5w = 10
\qquad
\mathrm{Find}(z,w) = \begin{pmatrix}
1.521 \\
0.763
\end{pmatrix}
```

El conjunto solución es: **{ 1.521 ; 0,763 }**

Resolveremos otra ecuación: $`\boxed{a^3+5 = 9b^2}`$, previamente damos valores
arbitrario de las incógnitas que en este caso las llamamos a,b,c. luego tipeamos
la función Given:

```math
a := 2
\qquad
b := -5
```

```math
\mathrm{Given}
```

```math
a^{3} + 5 = 9 \cdot b^{2}
```

```math
\mathrm{Find}(a,b) = \begin{pmatrix}
2.106 \\
-1.262
\end{pmatrix}
```

verificamos valores

(2,106)³+5-9. (-1,262)² = 0,006

## Notas sobre el original

- Se conservan las erratas «incognita(s)», «raices», «raiz», «poe ello», «mas»,
  «las variable», «en esta ecuaciones» y «valores arbitrario».
- Los dos rangos «x := -10, -10.1 .. 10» e «y := -10, -10.1 .. 10» aparecen en
  Mathcad con los valores en rojo. Con ese segundo valor el paso sería de −0,1;
  no se corrigió.
- El texto menciona las incógnitas «a,b,c», pero solo usa a y b.
- La remisión a la «pág 19» corresponde a una numeración que este archivo no
  incluye.
