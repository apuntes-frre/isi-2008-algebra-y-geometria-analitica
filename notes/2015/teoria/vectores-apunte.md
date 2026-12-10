# Vectores (apunte de la cátedra)

> Transcripción de `U 1 - Vectores .pdf` (16 páginas), apunte de la Unidad 1 de
> Álgebra y Geometría Analítica. El pie de cada página imprime «Prof. Carmen
> Graciela Del Valle» y «Página N»; el PDF se creó el 2015-03-15. Se conserva el
> orden y la numeración del original; las figuras se recortaron del PDF y las
> ecuaciones se transcribieron desde la imagen de cada página.
> [Procedencia y revisión](../../../resources/2015/fuentes.md).

<!-- Página 1 -->

## Vectores

En muchas ocasiones de nuestra vida cotidiana empleamos magnitudes, algunas
escalares, las que quedan definidas mediante un escalar (número real) y la
unidad correspondiente, y otras vectoriales, que requieren se indique una
intensidad, una dirección y un sentido.

**Actividad 1**: ¿Cuáles de estas magnitudes son escalares y cuáles vectoriales?

- La longitud de un cable,
- La velocidad de una lancha,
- La memoria de una PC,
- La aceleración de la gravedad,
- La fuerza que debemos aplicar sobre una puerta para cerrarla.

**Sugerencia**: Formen un grupo de dos a cuatro integrantes. Lean la
Introducción del capítulo 1 del libro “Álgebra Lineal una Introducción Moderna”
de Poole, David, luego lleven a cabo el juego de la pista de carreras.

**Vector**: Dada una recta y dos puntos A y B llamamos vector geométrico a todo
segmento de recta orientado: $`\overline{AB} = \overline{V}`$

![Vector AB con origen en A y extremo en B](../../../resources/2015/vectores-apunte/pag-01-vector-ab.png)

El vector queda perfectamente determinado si se dan esos dos puntos. El primer
punto se llama origen y el segundo extremo.

Un vector tiene tres características:

- Dirección
- Sentido
- Módulo

![Vector V sobre su recta de soporte, dibujada con trazos](../../../resources/2015/vectores-apunte/pag-01-recta-de-soporte.png)

Llamamos **dirección** del vector $`\overrightarrow{AB}`$ a la dirección de la
recta **r**, llamada recta de soporte

Lamamos **sentido** del vector $`\overrightarrow{AB}`$ al que determinan los
puntos A y B tomados en ese orden.

Llamamos **módulo** de un vector $`\overrightarrow{AB}`$ a la longitud de
segmento $`\overline{AB}`$ . Notación:
$`\left|\vec{V}\right| = \left|\overline{AB}\right|`$

<!-- Página 2 -->

## Clasificación de vectores

En Física y considerando el contexto en el cual se aplican, los vectores pueden
clasificarse, así tenemos:

**Vectores fijos**: Son los vectores que quedan definidos cuando especificamos
módulo, dirección, sentido y punto de aplicación.

**Vectores deslizantes**: Son los vectores que quedan definidos cuando
especificamos módulo, dirección, sentido y línea de acción.

**Vectores equipolentes**: Dos o más vectores son equipolentes si tienen igual
dirección, igual sentido e igual módulo.

**Vector libre**:

Es el vector representante de infinitos vectores equipolentes.

![Tres vectores u, v y w paralelos, del mismo sentido y la misma longitud](../../../resources/2015/vectores-apunte/pag-02-vectores-equipolentes.png)

**Vectores iguales**: Dos vectores son iguales cuando tienen igual dirección,
sentido, módulo y punto de aplicación.

## Vectores en Sistemas de coordenadas

### Vectores en el plano R<sup>2</sup>

El plano R<sup>2</sup> es el conjunto de todos los pares ordenados de números
reales, en general se define de la siguiente manera:

```math
R^2 = \{(x_1, x_2) / x_1, x_2 \in R\}
```

Consideremos el plano R <sup>2</sup> con los ejes cartesianos “xy”. Cada par
ordenado de números reales (a,b) es un punto del plano R<sup>2</sup> .

El conjunto de todos los puntos en el plano corresponde al conjunto de todos los
vectores con origen en el origen de coordenadas.

En R<sup>2</sup> existen dos vectores particulares que nos permiten representar
otros vectores en el plano. Si denotamos el vector horizontal (1,0) por el
símbolo “ $`\vec{i}`$ ” y el vector vertical (0,1) por el símbolo “ $`\vec{j}`$
”.

<!-- Página 3 -->

![Plano con los ejes x e y, los versores i en (1,0) y j en (0,1) y un vector v con origen en o](../../../resources/2015/vectores-apunte/pag-03-plano-r2-versores.png)

Cualquier vector del plano (a,b) será: (a,b) = a(1,0) + b(0,1) y lo podemos
escribir:

```math
\boxed{\vec{v} = (a, b) = a\vec{i} + b\vec{j}}
```

de esta forma descomponemos el vector $`\vec{v}`$ en sus componentes
horizontal(a) y vertical (b).

Los vectores “ $`\vec{i}`$ ” y “ $`\vec{j}`$ ” se denominan versores.

**Observa que**: Un punto P de coordenadas (a, b), determina un vector de
componentes (a, b)

### Vectores en el espacio R<sup>3</sup>

El espacio R<sup>3</sup> es el conjunto de todas las ternas ordenadas de números
reales, en general se define de la siguiente manera:

```math
R^3 = \{(x_1, x_2, x_3) / x_1, x_2, x_3 \in R\}
```

Vimos que todo punto del plano se puede representar como un par ordenado de
números reales, de igual manera un punto del espacio se puede representar por
una terna ordenada de números reales. Para representar vectores en
R<sup>3</sup>, consideramos tres rectas perpendiculares entre sí en un punto,
que determinan los ejes: “x”; “y” y “z” . Denotando respectivamente a los
vectores:

(1,0,0) = $`\vec{i}`$ ; (0,1,0) = $`\vec{j}`$ ; (0,0,1) = $`\vec{k}`$

```math
\boxed{\Rightarrow \vec{v} = (a, b, c) = a\vec{i} + b\vec{j} + c\vec{k}}
```

![Ejes x, y y z con los versores i en (1,0,0), j en (0,1,0) y k en (0,0,1) y un vector v](../../../resources/2015/vectores-apunte/pag-03-espacio-r3-versores.png)

<!-- Página 4 -->

**Sugerencia**: Visita la página:
<http://www.vitutor.com/analitica/vectores/vectores_espacio.html>

### Vectores en el espacio R<sup>n</sup>

Se define R<sup>n</sup> como el conjunto de todas las n-uplas ordenadas de
números reales.

```math
R^n = \{(x_1, x_2, x_3, \ldots x_n) / x_1, x_2, x_3, \ldots x_n \in R\}
```

Un vector de R<sup>n</sup> lo podemos indicar como vector renglón o vector
columna.

```math
\vec{v} = (x_1, x_2, x_3, \ldots\ x_i \ldots x_n) \text{ ó } \begin{pmatrix} x_1 \\ x_2 \\ x_3 \\ . \\ x_i \\ . \\ x_n \end{pmatrix}
```

La componente i-ésima del vector $`\vec{v}`$ , la simbolizamos: $`x_i`$

En R<sup>n</sup> no es posible representar gráficamente los vectores, solo se
trabaja en forma analítica.

### Módulo de un vector

El módulo de un vector $`\vec{v}`$ se indica : $`|\vec{v}|`$

Sea el vector $`\vec{v} = a\vec{i} + b\vec{j}`$

![Vector v en el plano con componentes a sobre el eje x y b sobre el eje y, que forma un triángulo rectángulo](../../../resources/2015/vectores-apunte/pag-04-modulo-en-el-plano.png)

Vemos en el gráfico que queda formado un triángulo, rectángulo en “a”. Aplicando
el Teorema de Pitágoras, podemos afirmar que:

```math
\left|\vec{v}\right|^2 = a^2 + b^2 \Rightarrow |\vec{v}| = \sqrt{a^2 + b^2}
```

<!-- Página 5 -->

En forma análoga se obtiene el módulo de un vector en R<sup>3</sup> y en
R<sup>n</sup>

Si
$`\vec{v} = a\vec{i} + b\vec{j} + c\vec{k} \Rightarrow |\vec{v}| = \sqrt{a^2 + b^2 + c^2}`$

Si
$`\overrightarrow{v} = (x_1, x_2, x_3, \ldots\ x_i \ldots x_n) \Longrightarrow |\vec{v}| = \sqrt{x_1^2 + x_2^2 + x_3^2 + \cdots + x_i^2 + \cdots x_n^2}`$

**Actividad 2**: Hallar el módulo del vector
$`\vec{A} = 2\vec{i} - 5\vec{j} + 3\vec{k}`$

### Distancia entre dos puntos

![Puntos P1 y P2 en el plano, con el triángulo rectángulo de catetos x2 − x1 e y2 − y1 y vértice recto en R](../../../resources/2015/vectores-apunte/pag-05-distancia-entre-dos-puntos.png)

La distancia entre los puntos P<sub>1</sub> y P<sub>2</sub> es igual al módulo
del vector P<sub>1</sub> P<sub>2</sub> :
$`\left|\overline{P_1P_2}\right| = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}`$
aplicando el Teorema de Pitágoras. Este concepto se generaliza para
R<sup>3</sup> y R<sup>n</sup>

**Actividad 3**: Hallar la distancia entre los puntos A(2, 3, 5) y B(4, -1, 2)
de R<sup>3</sup> y entre P(2;5;-4;0;-2) y Q(1;-3;2;0;6) de R<sup>5</sup>

### Vectores Paralelos

Dos vectores no nulos $`\vec{v}`$ y $`\vec{w}`$ , son paralelos si y sólo si
existe un escalar k, diferente de cero, tal que $`\vec{v}`$ = k$`\vec{w}`$.

Ejemplo: $`\vec{v}`$= (6; 4) y $`\vec{w}`$= (3; 2) Observa que sus componentes
son proporcionales

## Operaciones entre vectores

### Suma de vectores en forma gráfica

Dados dos o más vectores:

Ej.

![Tres vectores v1, v2 y v3 sueltos](../../../resources/2015/vectores-apunte/pag-05-suma-de-tres-vectores.png)

![Suma v1 + v2 + v3: los tres vectores colocados uno a continuación del otro y el vector suma desde el origen de v1 hasta el extremo de v3](../../../resources/2015/vectores-apunte/pag-05-regla-del-poligono.png)

Regla del polígono

<!-- Página 6 -->

![Regla del paralelogramo (2 vectores): v1 y v2 con origen común y su suma v1 + v2 como diagonal del paralelogramo](../../../resources/2015/vectores-apunte/pag-06-regla-del-paralelogramo.png)

Para 3 vectores se repite el procedimiento considerando el vector
$`\vec{v}_1 + \vec{v}_2`$ y $`\vec{v}_3`$ .

**Actividad 4**:

a) Dibujar tres vectores cualesquiera.

b) Con regla y escuadra calcular las sumas, luego comparar los resultados
obtenidos:

$`\overrightarrow{v_1} + \overrightarrow{v_2}`$ y
$`\overrightarrow{v_2} + \overrightarrow{v_1}`$

$`(\overrightarrow{v_1}+\overrightarrow{v_2}) + \overrightarrow{v_3}`$ y
$`\overrightarrow{v_1}+ (\overrightarrow{v_2} + \overrightarrow{v_3})`$

**Vector nulo**: Cuando la suma de vectores conduce a un polígono cerrado, su
resultante es un vector de módulo cero, llamado vector nulo.

### Suma de vectores en forma analítica

Si conocemos las componentes de los vectores, podemos resolver la suma
analíticamente.

Sean los vectores del plano R<sup>2</sup> :
$`\overrightarrow{v_1} = (x_1, y_1)`$ y $`\overrightarrow{v_2} = (x_2, y_2)`$

$`\overrightarrow{v_1} + \overrightarrow{v_2} = (x_1 + x_2, y_1 + y_2)`$

Esta definición se extiende para el espacio R<sup>3</sup> Sean los vectores del
espacio R<sup>3</sup>

$`\overrightarrow{v_1} = (x_1, y_1 , z_1,)`$ y
$`\overrightarrow{v_2} = (x_2, y_2 , z_2,)`$

$`\overrightarrow{v_1} + \overrightarrow{v_2} = (x_1 + x_2, y_1 + y_2 , z_1 + z_2)`$

**Ejemplo**:

Sumamos los vectores $`\overrightarrow{v_1} = (3; -2)`$ y
$`\overrightarrow{v_2} = (1; 4)`$
$`\overrightarrow{v_1} + \overrightarrow{v_2} = (3 + 1, -2 + 4) = (4; 2)`$

**Actividad 5**: Representa en un sistema de ejes coordenados los vectores del
ejemplo anterior y resuelve la suma en forma gráfica

### Vector Opuesto

Sea el vector $`\vec{v}`$ , llamaremos vector opuesto al vector $`-\vec{v}`$ ,
que tiene el mismo módulo y dirección que $`\vec{v}`$ , pero sentido contrario.

<!-- Página 7 -->

### Diferencia de vectores en forma gráfica

![Diferencia de vectores: u y −v dispuestos uno a continuación del otro y la diferencia u − v como diagonal; v y u dibujados con trazos](../../../resources/2015/vectores-apunte/pag-07-diferencia-de-vectores.png)

La diferencia entre dos vectores $`\vec{u}`$ y $`\vec{v}`$ es igual a otro
vector $`\vec{d}`$ , tal que:
$`\vec{u} - \vec{v} = \vec{u} + (\overline{-\vec{v}}) = \vec{d}`$ También
podemos decir que
$`\vec{u} - \vec{v} = \overrightarrow{d} \Rightarrow \vec{u} = \vec{v} + \vec{d}`$

**Actividad 6**: Dibujar dos vectores, luego con regla y escuadra calcular

$`\overrightarrow{v_1}-\overrightarrow{v_2}`$ y
$`\overrightarrow{v_2}-\overrightarrow{v_1}`$

### Diferencia de vectores en forma analitica

Si conocemos las componentes de los vectores, podemos resolver la resta
analíticamente.

Sean los vectores del plano R<sup>2</sup> :
$`\overrightarrow{v_1} = (x_1, y_1)`$ y $`\overrightarrow{v_2} = (x_2, y_2)`$

$`\overrightarrow{v_1} - \overrightarrow{v_2} = \overrightarrow{v_1} + (- \overrightarrow{v_2}) = (x_1, y_1) + (-x_2, -y_2) = (x_1 - x_2, y_1 - y_2)`$

Esta definición se extiende para el espacio R<sup>3</sup>

Sean los vectores del espacio R<sup>3</sup>

$`\overrightarrow{v_1} = (x_1, y_1 , z_1,)`$ y
$`\overrightarrow{v_2} = (x_2, y_2 , z_2,)`$

$`\overrightarrow{v_1} - \overrightarrow{v_2} = (x_1 - x_2, y_1 - y_2 , z_1 - z_2)`$

### Producto de un vector por un escalar

Dados el vector $`\vec{v}_1`$ y el escalar $`\lambda`$ $`\in`$ R

![Vector v1 y, a continuación, el vector λv1 dibujado con trazos](../../../resources/2015/vectores-apunte/pag-07-producto-por-un-escalar.png)

El producto de un vector por un número real es otro vector.

```math
\boxed{\forall \vec{v} \in V \wedge \forall \lambda \in R : \vec{v}.\lambda \in V}
```

<!-- Página 8 -->

### Conociendo las componentes del vector

Sea el vector: $`\overrightarrow{v_1} = (x_1, y_1)`$ y el número real
$`\lambda \Longrightarrow \lambda.\overrightarrow{v_1} = (\lambda.x_1; \lambda.y_1)`$

Ejemplo: Si $`\vec{v} = (-4; 3)`$ $`y`$ $`\lambda = -5`$
$`\Rightarrow \lambda.\vec{v} = -5.(-4; 3) = (20; -15)`$

**Actividad 7**: Dibujar un vector, luego multiplicarlo por: 2, -2 y
$`\frac{1}{2}`$ ¿En qué se diferencia el vector original y el que se obtiene al
multiplicarlo por un número real positivo? Y si el número es negativo?

## Propiedades de la suma vectorial y el producto de un vector por un escalar

Vamos a enunciar las propiedades algebraicas de estas dos operaciones, aclarando
que son válidas en R<sup>2</sup> , R<sup>3</sup> y R<sup>n</sup> . En forma
genérica llamamos V al conjunto de vectores.

### Propiedades de la suma

1. Ley interna:

   $`\displaystyle \forall \vec{v}_1, \vec{v}_2 \in V \Rightarrow \vec{v}_1 + \vec{v}_2 \in V`$

1. La suma es asociativa:

   $`\displaystyle \forall \vec{v}_1, \vec{v}_2, \vec{v}_3 \in V : (\vec{v}_1 + \vec{v}_2) + \vec{v}_3 = \vec{v}_1 + (\vec{v}_2 + \vec{v}_3)`$

1. La suma es conmutativa:

   $`\displaystyle \forall \vec{v}_1, \vec{v}_2 \in V \Rightarrow \vec{v}_1 + \vec{v}_2 = \vec{v}_2 + \vec{v}_1`$

1. Existencia del vector nulo: $`\vec{o}`$ (neutro)

   $`\displaystyle \exists \vec{o} \in V / \forall \vec{v} \in V : \vec{v} + \vec{o} = \vec{o} + \vec{v} = \vec{v}`$

1. Existencia del elemento opuesto o simétrico: $`-\vec{v}`$

   $`\displaystyle \forall \vec{v} \in V \ \exists (-\vec{v}) \in V / \vec{v} + (-\vec{v}) = \vec{o}`$

$`\Rightarrow`$ el par (V;+) es Grupo Abeliano

### Propiedades del producto de un vector por un escalar

1. Ley externa:

   $`\displaystyle \forall \vec{v}_1 \in V \wedge \forall \lambda \in R : \vec{v}_1 . \lambda \in V`$

1. Distributividad del producto respecto a la suma de vectores:

   $`\displaystyle \forall \vec{v}_1, \vec{v}_2 \in V \wedge \forall \lambda \in R \Rightarrow \lambda . (\vec{v}_1 + \vec{v}_2) = \lambda . \vec{v}_1 + \lambda . \vec{v}_2`$

1. Distributividad del producto respecto a la suma de escalares:

   $`\displaystyle \forall \vec{v} \in V \wedge \forall \lambda_1, \lambda_2 \in R \Rightarrow \vec{v} . (\lambda_1 + \lambda_2) = \vec{v}.\lambda_1 + \vec{v}.\lambda_2`$

1. Asociatividad

   $`\displaystyle \forall \vec{v} \in V \wedge \forall \lambda_1, \lambda_2 \in R \Rightarrow \lambda_1 . (\lambda_2 . \vec{v}) = (\lambda_1 . \lambda_2) . \vec{v}`$

1. Elemento neutro para el producto:

   $`\displaystyle \forall \vec{v} \in V, 1 \in R : 1.\vec{v} = \vec{v}`$

<!-- Página 9 -->

## Producto escalar o Producto Punto

Dados los vectores $`\vec{A}`$ y $`\vec{B}`$ cuyos módulos son $`|\vec{A}|`$ y
$`|\vec{B}|`$, $`\hat{\omega}`$ es el ángulo comprendido entre ellos.

**Definición**: El **producto escalar** de dos vectores ( $`\vec{A}`$ y
$`\vec{B}`$ ) es el **número real** que se obtiene multiplicando sus módulos por
el coseno del ángulo $`\hat{\omega}`$ que forman. (Aclaración:
$`0^{\circ} \le \hat{\omega} \le 180^{\circ}`$)

![Vectores A y B con origen común y ángulo ω entre ellos](../../../resources/2015/vectores-apunte/pag-09-angulo-entre-dos-vectores.png)

Notación: $`\vec{A} . \vec{B}`$ ( $`\vec{A}`$ escalar $`\vec{B}`$ )

```math
\boxed{\vec{A} . \vec{B} = |\vec{A}| . |\vec{B}| . \cos \omega}
```

si $`\hat{\omega} \lt 90^{\circ} \Rightarrow \cos \omega \gt 0 \Rightarrow`$ El
producto escalar es positivo\
si $`\hat{\omega} \gt 90^{\circ} \Rightarrow \cos \omega \lt 0 \Rightarrow`$ El
producto escalar es negativo\
si $`\hat{\omega} = 90^{\circ} \Rightarrow \cos \omega = 0 \Rightarrow`$ El
producto escalar es nulo

**Vectores perpendiculares**: Dos vectores no nulos son perpendiculares si su
producto escalar es nulo. Si
$`\vec{A} \perp \vec{B} \Rightarrow \cos 90^{\circ} = 0 \Rightarrow \vec{A} . \vec{B} = 0`$

**Actividad 8**: Sean los vectores $`\vec{A}`$ y $`\vec{B}`$ cuyos módulos son 5
y 4 respectivamente, $`\hat{\omega}`$ = 60 es el ángulo que forman. Calcular el
producto escalar $`\vec{A}`$ . $`\vec{B}`$

### Producto de un vector por si mismo

El producto escalar de un vector por sí mismo es igual al cuadrado del módulo.

```math
\vec{A} . \vec{A} = |\vec{A}| . |\vec{A}| . \underbrace{\cos 0^{\circ}}_{1} = |\vec{A}| . |\vec{A}| = |\vec{A}|^2
```

### Propiedades del producto escalar

1. Conmutativa:

   $`\displaystyle \left.\begin{array}{l} \vec{A} . \vec{B} = |\vec{A}| . |\vec{B}| . \cos \omega \\ \vec{B} . \vec{A} = |\vec{B}| . |\vec{A}| . \cos (-\omega) \end{array}\right\} \cos \omega = \cos (-\omega) \Rightarrow \vec{A} . \vec{B} = \vec{B} . \vec{A}`$

1. Asociativa de la multiplicación por un escalar:

   $`\displaystyle \lambda(\vec{A} . \vec{B}) = (\lambda\vec{A}) . \vec{B} = \vec{A} . (\lambda\vec{B})`$

1. Distributiva respecto a la suma de vectores:

   $`\displaystyle \vec{A} . (\vec{B} + \vec{C}) = \vec{A} . \vec{B} + \vec{A} . \vec{C}`$

<!-- Página 10 -->

### Expresión en coordenadas

**Producto de versores**: multiplicamos escalarmente los versores

![Ejes x, y y z con los versores i, j y k](../../../resources/2015/vectores-apunte/pag-10-versores-en-el-espacio.png)

```math
\begin{aligned}
\vec{i} . \vec{i} &= |\vec{i}| . |\vec{i}| . \cos 0^{\circ} = 1.1.1 = 1
\\ \vec{i} . \vec{j} &= |\vec{i}| . |\vec{j}| . \cos 90^{\circ} = 1.1.0 = 0
\\ \vec{i} . \vec{k} &= |\vec{i}| . |\vec{k}| . \cos 90^{\circ} = 1.1.0 = 0
\end{aligned}
```

| . | $`\vec{i}`$ | $`\vec{j}`$ | $`\vec{k}`$ |
| -- | -- | -- | -- |
| $`\vec{i}`$ | 1 | 0 | 0 |
| $`\vec{j}`$ | 0 | 1 | 0 |
| $`\vec{k}`$ | 0 | 0 | 1 |

Dados los vectores $`\vec{A}`$ y $`\vec{B}`$ en función de sus componentes

```math
\begin{aligned}
\vec{A} &= x_1\vec{i} + y_1\vec{j} + z_1\vec{k}
\\ \vec{B} &= x_2\vec{i} + y_2\vec{j} + z_2\vec{k}
\end{aligned}
```

```math
\vec{A} . \vec{B} = x_1x_2\vec{i}^{\,2} + x_1y_2\underbrace{\vec{i}.\vec{j}}_{0} + x_1z_2\underbrace{\vec{i}.\vec{k}}_{0} + y_1x_2\underbrace{\vec{j}.\vec{i}}_{0} + y_1y_2\vec{j}^{\,2} + y_1z_2\underbrace{\vec{j}.\vec{k}}_{0} + z_1x_2\underbrace{\vec{k}.\vec{i}}_{0} + z_1y_2\underbrace{\vec{k}.\vec{j}}_{0} + z_1z_2\vec{k}^{\,2}
```

```math
\boxed{\vec{A} . \vec{B} = x_1x_2 + y_1y_2 + z_1z_2}
```

El producto escalar de dos vectores dados en coordenadas cartesianas es igual a
la suma de los productos de las componentes homólogas.

Ejemplo:

```math
\left.\begin{array}{l} \vec{A} = 2\vec{i} + 3\vec{j} - 5\vec{k} \\ \vec{B} = \vec{i} - 2\vec{j} - 2\vec{k} \end{array}\right\} \Rightarrow \vec{A} . \vec{B} = 2 - 6 + 10 = 6
```

**Actividad 9** : Hallar el producto escalar $`\vec{A}.\vec{B}`$ , siendo
$`\vec{A}=3\vec{i}-2\vec{j}`$ y $`\vec{B}=5\vec{i}+3\vec{j} - 4\vec{k}`$

<!-- Página 11 -->

### Interpretación geométrica del producto escalar

![Vector B con proyección sobre A: vectores A y B con ángulo α y la proyección de B sobre A indicada con una flecha hacia abajo](../../../resources/2015/vectores-apunte/pag-11-proyeccion-de-b-sobre-a.png)

```math
\vec{A} . \vec{B} = |\vec{A}| . |\vec{B}| . \cos \alpha \wedge \cos \alpha = \frac{\text{proy de } \vec{B}/\vec{A}}{|\vec{B}|}
```

```math
\Rightarrow \vec{A} . \vec{B} = |\vec{A}| . |\vec{B}| . \frac{\text{proy de } \vec{B}/\vec{A}}{|\vec{B}|} = |\vec{A}| . \text{proy de } \vec{B}/\vec{A}
```

![Proyección de A sobre B: vectores A y B con ángulo α y la proyección de A sobre B señalada sobre la recta de B](../../../resources/2015/vectores-apunte/pag-11-proyeccion-de-a-sobre-b.png)

```math
\vec{B} . \vec{A} = |\vec{B}| . |\vec{A}| . \cos (-\alpha) \wedge \cos (-\alpha) = \frac{\text{proy de } \vec{A}/\vec{B}}{|\vec{A}|}
```

```math
\Rightarrow \vec{B} . \vec{A} = |\vec{B}| . |\vec{A}| . \frac{\text{proy de } \vec{A}/\vec{B}}{|\vec{A}|} = |\vec{B}| . \text{proy de } \vec{A}/\vec{B}
```

$`\therefore`$ El producto escalar de dos vectores es igual al módulo de uno de
ellos por la proyección del otro sobre él.

## Producto vectorial o Producto Cruz

**Definición**: El producto vectorial de dos vectores es el vector C con las
siguientes características:

![Vectores A y B con origen común y ángulo ω, el paralelogramo que determinan trazado con líneas de puntos y el vector C perpendicular a su plano](../../../resources/2015/vectores-apunte/pag-11-producto-vectorial-definicion.png)

Notación : $`\vec{A} \times \vec{B} = \vec{C}`$\
O también $`\vec{A} \wedge \vec{B} = \vec{C}`$

a) Dirección: perpendicular al plano determinado por $`\vec{A}`$ y $`\vec{B}`$ .

b) Sentido: el determinado por el triedro directo o regla del tirabuzón.

c) Módulo:
$`|\vec{C}| = |\vec{A}| . |\vec{B}| . \mathop{\mathrm{sen}}\nolimits \omega`$

![Triedro directo: ejes x, y y z con una flecha curva que indica el sentido de giro](../../../resources/2015/vectores-apunte/pag-11-triedro-directo.png)

<!-- Página 12 -->

### Interpretación geométrica del módulo del producto vectorial

El módulo de $`\vec{A} \times \vec{B}`$ está representado geométricamente por el
área del paralelogramo determinado por los mismos vectores.

```math
\begin{aligned}
|\vec{A} \times \vec{B}| &= |\vec{A}| . |\vec{B}| . \mathop{\mathrm{sen}}\nolimits \omega
\\ \mathop{\mathrm{sen}}\nolimits \omega = \frac{h}{|\vec{B}|} &\Rightarrow h = |\vec{B}| . \mathop{\mathrm{sen}}\nolimits \omega
\\ \therefore |\vec{A} \times \vec{B}| &= |\vec{A}| . h
\end{aligned}
```

$`|\vec{A}| . h`$ = área del paralelogramo

![Paralelogramo determinado por A y B, con ángulo ω, altura h y el vector C perpendicular a su plano](../../../resources/2015/vectores-apunte/pag-12-area-del-paralelogramo.png)

### Anulación del producto vectorial

¿Cuando $`\vec{A} \times \vec{B} = \vec{0}`$ (vector nulo)? El producto
vectorial será igual al vector nulo si se cumple alguna de las siguientes
situaciones:

1. $`\vec{A} = \vec{0} \Rightarrow |\vec{A}| = 0`$
1. $`\vec{B} = \vec{0} \Rightarrow |\vec{B}| = 0`$
1. $`\mathop{\mathrm{sen}}\nolimits \omega = 0 \Rightarrow \hat{\omega} = 0^{\circ} \text{ o } \hat{\omega} = 180^{\circ}`$

### Propiedades del producto vectorial

1. Propiedad no conmutativa:
   $`\vec{A} \times \vec{B} \neq \vec{B} \times \vec{A}`$

![Los paralelogramos de A × B, con el vector C hacia arriba, y de B × A, con el vector −C hacia abajo](../../../resources/2015/vectores-apunte/pag-12-producto-vectorial-no-conmutativo.png)

```math
\begin{aligned}
\vec{A} \times \vec{B} &= \vec{C}
\\ \vec{B} \times \vec{A} &= -\vec{C}
\end{aligned}
```

1. Propiedad distributiva:
   $`\vec{A} \times (\vec{B} + \vec{C}) = (\vec{A} \times \vec{B}) + (\vec{A} \times \vec{C})`$
1. Propiedad no asociativa:
   $`\vec{A} \times (\vec{B} \times \vec{C}) \neq (\vec{A} \times \vec{B}) \times \vec{C}`$

<!-- Página 13 -->

### Expresión en coordenadas

#### Producto de versores

![Ejes x, y y z con los versores i, j y k](../../../resources/2015/vectores-apunte/pag-13-versores-del-producto-vectorial.png)

```math
\begin{aligned}
\vec{i} \times \vec{i} &= \text{vector nulo porque } |\vec{i}| . |\vec{i}| . \mathop{\mathrm{sen}}\nolimits 0^{\circ} = 0
\\ \vec{j} \times \vec{j} &= \text{vector nulo porque } |\vec{j}| . |\vec{j}| . \mathop{\mathrm{sen}}\nolimits 0^{\circ} = 0
\\ \vec{k} \times \vec{k} &= \text{vector nulo porque } |\vec{k}| . |\vec{k}| . \mathop{\mathrm{sen}}\nolimits 0^{\circ} = 0
\end{aligned}
```

```math
\vec{i} \times \vec{i} = \vec{j} \wedge \vec{j} = \vec{k} \wedge \vec{k} = \vec{0}
```

Como cada versor es perpendicular a los otros dos

```math
\begin{aligned}
\vec{i} \times \vec{j} &= \vec{k} \text{ , además } |\vec{i}| . |\vec{j}| . \mathop{\mathrm{sen}}\nolimits 90^{\circ} = |\vec{i}| . |\vec{j}| . 1 = 1
\\ \vec{j} \times \vec{k} &= \vec{i} \text{ además } |\vec{j}| . |\vec{k}| . \mathop{\mathrm{sen}}\nolimits 90^{\circ} = 1
\\ \vec{k} \times \vec{i} &= \vec{j} \text{ , además } |\vec{k}| . |\vec{i}| . \mathop{\mathrm{sen}}\nolimits 90^{\circ} = 1
\end{aligned}
```

```math
\vec{i} \times \vec{k} = -\vec{j} \ ; \ \vec{k} \times \vec{j} = -\vec{i} \ ; \ \vec{j} \times \vec{i} = -\vec{k}
```

| x | $`\vec{i}`$ | $`\vec{j}`$ | $`\vec{k}`$ |
| -- | -- | -- | -- |
| $`\vec{i}`$ | $`\vec{0}`$ | $`\vec{k}`$ | $`-\vec{j}`$ |
| $`\vec{j}`$ | $`-\vec{k}`$ | $`\vec{0}`$ | $`\vec{i}`$ |
| $`\vec{k}`$ | $`\vec{j}`$ | $`-\vec{i}`$ | $`\vec{0}`$ |

Dados los vectores:

```math
\begin{aligned}
\vec{A} &= a_1\vec{i} + a_2\vec{j} + a_3\vec{k}
\\ \vec{B} &= b_1\vec{i} + b_2\vec{j} + b_3\vec{k}
\end{aligned}
```

```math
\vec{A} \times \vec{B} = a_1b_1.\vec{0} + a_1b_2.\vec{k} + a_1b_3.(-\vec{j}) + a_2b_1\left(-\vec{k}\right) + a_2b_2.\vec{0} + a_2b_3.\vec{i} + a_3b_1.\vec{j} + a_3b_2.\left(-\vec{i}\right) + a_3b_3.\vec{0}
```

```math
\vec{A} \times \vec{B} = a_1b_2\vec{k} - a_1b_3\vec{j} - a_2b_1\vec{k} + a_2b_3\vec{i} + a_3b_1\vec{j} - a_3b_2\vec{i}
```

```math
\vec{A} \times \vec{B} = \vec{i}(a_2b_3 - a_3b_2) + \underbrace{\vec{j}(a_3b_1 - a_1b_3)}_{-\vec{j}(a_1b_3 - a_3b_1)} + \vec{k}(a_1b_2 - a_2b_1)
```

```math
\vec{A} \times \vec{B} = \vec{i}\begin{vmatrix} a_2 & a_3 \\ b_2 & b_3 \end{vmatrix} - \vec{j}\begin{vmatrix} a_1 & a_3 \\ b_1 & b_3 \end{vmatrix} + \vec{k}\begin{vmatrix} a_1 & a_2 \\ b_1 & b_2 \end{vmatrix} = \begin{vmatrix} \vec{i} & \vec{j} & \vec{k} \\ a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \end{vmatrix}
```

Obteniendo un determinante simbólico, si lo desarrollamos por la primera fila
obtendremos el paso anterior.

#### Ejemplo

```math
\begin{aligned}
\vec{A} &= 2\vec{i} - 3\vec{j} + \vec{k}
\\ \vec{B} &= 3\vec{i} + 2\vec{j} + 4\vec{k}
\end{aligned}
```

```math
\vec{A} \times \vec{B} = \begin{vmatrix} \vec{i} & \vec{j} & \vec{k} \\ 2 & -3 & 1 \\ 3 & 2 & 4 \end{vmatrix} = \vec{i}\begin{vmatrix} -3 & 1 \\ 2 & 4 \end{vmatrix} - \vec{j}\begin{vmatrix} 2 & 1 \\ 3 & 4 \end{vmatrix} + \vec{k}\begin{vmatrix} 2 & -3 \\ 3 & 2 \end{vmatrix} = -14\vec{i} - 5\vec{j} + 13\vec{k}
```

**Actividad 10** : Hallar el producto vectorial $`\vec{A}X\vec{B}`$ , siendo
$`\vec{A}=2\vec{i}-4\vec{k}`$ y $`\vec{B}=3\vec{i}+2\vec{j} + \vec{k}`$

<!-- Página 14 -->

## Producto mixto

Se llama producto mixto de 3 vectores $`\vec{A}`$ ; $`\vec{B}`$ y $`\vec{C}`$ al
escalar que resulta de resolver $`\vec{A} . (\vec{B} \times \vec{C})`$ . Dados:

```math
\begin{aligned}
\vec{A} &= x_1\vec{i} + y_1\vec{j} + z_1\vec{k}
\\ \vec{B} &= x_2\vec{i} + y_2\vec{j} + z_2\vec{k}
\\ \vec{C} &= x_3\vec{i} + y_3\vec{j} + z_3\vec{k}
\end{aligned}
```

```math
\vec{B} \times \vec{C} = \begin{vmatrix} \vec{i} & \vec{j} & \vec{k} \\ x_2 & y_2 & z_2 \\ x_3 & y_3 & z_3 \end{vmatrix}
```

```math
\vec{B} \times \vec{C} = \begin{vmatrix} y_2 & z_2 \\ y_3 & z_3 \end{vmatrix}\vec{i} - \begin{vmatrix} x_2 & z_2 \\ x_3 & z_3 \end{vmatrix}\vec{j} + \begin{vmatrix} x_2 & y_2 \\ x_3 & y_3 \end{vmatrix}\vec{k}
```

Realizando el producto escalar:

```math
\vec{A} . (\vec{B} \times \vec{C}) = x_1\begin{vmatrix} y_2 & z_2 \\ y_3 & z_3 \end{vmatrix} - y_1\begin{vmatrix} x_2 & z_2 \\ x_3 & z_3 \end{vmatrix} + z_1\begin{vmatrix} x_2 & y_2 \\ x_3 & y_3 \end{vmatrix} = \begin{vmatrix} x_1 & y_1 & z_1 \\ x_2 & y_2 & z_2 \\ x_3 & y_3 & z_3 \end{vmatrix}
```

$`\vec{A} \times (\vec{B} . \vec{C})`$ carece de sentido por ser
$`\vec{B} . \vec{C}`$ un escalar entonces puede omitirse los paréntesis y
escribir $`\vec{A} \times \vec{B} . \vec{C}`$

**Actividad 11**: Dados los vectores ·

```math
\begin{aligned}
\vec{A} &= 2\vec{i} + 3\vec{j} - 3\vec{k}
\\ \vec{B} &= \vec{i} - 2\vec{j} + \vec{k}
\\ \vec{C} &= -\vec{i} + 3\vec{j} - 2\vec{k}
\end{aligned}
```

Calcular y comparar los resultados obtenidos : $`\vec{A}.(\vec{B}X\vec{C})`$,
$`\vec{B}.(\vec{A}X\vec{C})`$ $`\vec{A}.\left(\vec{C}XB\right)`$ $`y`$
$`\vec{C}.(\vec{B}X\vec{A})`$,

### Interpretación geométrica del producto mixto

Sean tres vectores A, B y C que no están en el mismo plano y forman un
paralelepípedo. El valor absoluto del producto mixto de A, B y C es igual al
volumen del paralelepípedo formado por dichos vectores.

<!-- Página 15 -->

### Demostración

![Paralelepípedo construido sobre los vectores A, B y C, con el vector P perpendicular a la base](../../../resources/2015/vectores-apunte/pag-15-paralelepipedo.png)

El producto vectorial entre A y B es igual a un vector perpendicular a la base
del paralelepípedo, llamaremos P a dicho vector. Además sabemos que el módulo de
P es igual al área del paralelogramo formado por los vectores A y B, que es la
base de dicho cuerpo geométrico. El Producto mixto entre A, B y C es :
$`(A \times B).C = P.C = |P| . |C| . \cos \alpha`$ (a)

$`\alpha`$ es el ángulo que forman los vectores P y C

$`\cos \alpha = \dfrac{h}{|C|} \Rightarrow |C| . \cos \alpha = h`$ (b)

Observemos que h es la altura del paralelepípedo

Reemplazando en (a) lo obtenido en (b) y considerando el valor absoluto del
producto mixto

$`\left|(A \times B).C\right| = \left|\,|P|.h\,\right|`$ = área de la base por
la altura = Volumen del paralelepípedo.

### Condición de coplanaridad de tres vectores

Tres vectores del espacio R<sup>3</sup> se denominan coplanares si, considerados
con un origen común, sus direcciones quedan incluidas en un mismo plano. Para
comprobar si tres vectores no nulos son o no coplanares podemos aplicar el
producto mixto, ya que se cumple lo siguiente:

Si tres vectores son coplanares, el producto mixto es nulo.

<!-- Página 16 -->

## Bibliografía

Para profundizar estos temas y ejercitar consulta la siguiente bibliografía
existente en la Biblioteca de la facultad:

- Álgebra Lineal – Stanley I. Grossman- Editorial Mc Graw Hill.
- Nociones de Geometría Analítica y Álgebra Lineal – Ana María Kozak y otros-
  Editorial Mc Graw Hill.
- Álgebra Lineal – Harvey Gerber – Grupo Editorial Iberoamérica
- Álgebra Lineal una Introducción Moderna - Poole, David –Editorial Thomson.

**Otro libro muy interesante para consultar**:

Álgebra Lineal – Ron Larson y David F. Falvo – Editorial CENGAGE Learning.

**Sitio muy interesante para consultar**:

<http://www.fra.utn.edu.ar/catedras/algebra/lecturas/>

## Notas sobre el original

Estas notas señalan particularidades del original que se conservaron tal como
figuran; no son correcciones.

- Página 1: «Lamamos sentido del vector…» (el original omite una «l»).
- Páginas 6 y 7: en R<sup>3</sup> los vectores se escriben con una coma final,
  $`(x_1, y_1 , z_1,)`$ y $`(x_2, y_2 , z_2,)`$.
- Página 9, Actividad 8: el ángulo se da como «ω̂ = 60» sin unidad.
- Página 13: la igualdad
  $`\vec{i} \times \vec{i} = \vec{j} \wedge \vec{j} = \vec{k} \wedge \vec{k} = \vec{0}`$
  mezcla los símbolos × y ∧; la página 11 presenta ∧ como notación alternativa
  del producto vectorial. En la Actividad 10 (página 13) y en la Actividad 11
  (página 14) el producto vectorial se escribe con la letra X; en la Actividad
  11 el tercer producto, $`\vec{A}.\left(\vec{C}XB\right)`$, no lleva flecha
  sobre B.
- Página 14: el texto dice que $`\vec{A} \times (\vec{B} . \vec{C})`$ carece de
  sentido y que pueden omitirse los paréntesis y escribir
  $`\vec{A} \times \vec{B} . \vec{C}`$, mientras que el producto mixto se define
  como $`\vec{A} . (\vec{B} \times \vec{C})`$. Se transcribió tal como está
  impreso, sin corregirlo.
- Página 14, Actividad 11: el enunciado «Dados los vectores ·» termina con un
  punto medio suelto.
- Página 15: en la demostración las letras A, B, C y P se imprimen sin flecha de
  vector.
- Las ecuaciones del original combinan Cambria Math y objetos de Equation
  Editor. En ambos casos el versor se transcribió como $`\vec{i}`$, $`\vec{j}`$
  y $`\vec{k}`$; el original dibuja la flecha sobre una i sin punto.
