# Vectores: operaciones y producto escalar (presentación)

> Transcripción de `VECTORES_2_.pptx` (18 diapositivas), presentación de la
> Unidad 1 de Álgebra y Geometría Analítica de la UTN FRRe. El archivo no
> imprime autor y su fecha de última modificación es 2014-11-05. Cada
> diapositiva lleva el pie «UTN FRRe» y su número; los títulos se ven en
> mayúsculas por el estilo del tema y se transcriben con mayúscula inicial. Las
> imágenes de la presentación que provienen de otros sitios no se publican: se
> reemplazan por una descripción entre corchetes y se registran en la
> [procedencia](../../../resources/2014/fuentes.md). El diagrama dibujado dentro
> de la presentación (diapositiva 12) se recortó de ella.
> [Procedencia y revisión](../../../resources/2014/fuentes.md).

## Diapositiva 1. Operaciones entre vectores

Suma de vectores en forma gráfica

> **[Imagen no publicada]** Ejes x e y con tres vectores dibujados desde el
> origen: A (con sus componentes A<sub>x</sub> y A<sub>y</sub>), B (con
> B<sub>x</sub> y B<sub>y</sub>) y la suma C (con C<sub>x</sub> y
> C<sub>y</sub>); líneas de trazos completan el paralelogramo.

## Diapositiva 2. Suma de vectores en forma analítica

- Si conocemos las componentes de los vectores, podemos resolver la suma
  analíticamente.
- Sean los vectores del plano R<sup>2</sup>

```math
\overrightarrow{u_1} = (x_1;y_1) \text{ y } \overrightarrow{u_2} = (x_2;y_2)
```

```math
\overrightarrow{u_1} + \overrightarrow{u_2} = (x_1+x_2;y_1+y_2)
```

- Esta definición se extiende para los espacios R<sup>3</sup> , R<sup>4</sup>
  ….. R<sup>n</sup>

## Diapositiva 3. Vector opuesto

Sea el vector $`\vec{v}`$ , llamaremos vector opuesto al vector $`-\vec{v}`$ ,
que tiene el mismo módulo y dirección que $`\vec{v}`$ , pero sentido contrario.

Ejemplo:

```math
\begin{aligned}
\vec{v} &= (4,-5)
\\ -\vec{v} &= (-4,5)
\end{aligned}
```

## Diapositiva 4. Diferencia de vectores

- Sean los vectores $`\vec{u}`$ y $`\vec{v}`$

```math
\vec{u} - \vec{v} = \vec{d} \Leftrightarrow \vec{u} = \vec{v} + \vec{d}
```

- O también:

```math
\vec{u} - \vec{v} = \vec{u} + (-\vec{v})
```

## Diapositiva 5. Diferencia de vectores en forma gráfica

> **[Imagen no publicada]** Ejes con los vectores u y v dibujados desde el
> origen, el vector −v y el vector u − v. La imagen rotula «-v», «u», «v» y «u -
> v» (dos veces); junto al segundo «u - v» se colocó, como objeto de ecuación
> sobre la imagen, $`= \vec{d}`$.

## Diapositiva 6. Diferencia de vectores en forma analítica

- Sean los vectores del plano

```math
\overrightarrow{u_1} = (x_1;y_1) \text{ y } \overrightarrow{u_2} = (x_2;y_2)
```

```math
\overrightarrow{u_1} - \overrightarrow{u_2} = \overrightarrow{u_1} + (-\overrightarrow{u_2}) = (x_1;y_1) + (-x_2;-y_2) = (x_1-x_2;y_1-y_2)
```

- Esta definición se extiende para los espacios R<sup>3</sup> , R<sup>4</sup>
  ….. R<sup>n</sup>

## Diapositiva 7. Actividad

- Sean los vectores del plano

```math
\overrightarrow{u_1} = (4;-2) \text{ y } \overrightarrow{u_2} = (-1;3)
```

- Resolver en forma analítica y gráfica

```math
\overrightarrow{u_1} - \overrightarrow{u_2}
```

## Diapositiva 8. Producto de un vector por un escalar

- Dado el vector $`\vec{v}`$ y el escalar $`\lambda \in R`$
- El producto de un vector por un número real es igual a otro vector

```math
\forall \vec{v} \in V \wedge \forall \lambda \in R : \lambda.\vec{v} \in V
```

- Conociendo las componentes del vector:

```math
\lambda.(x_1;y_1) = (\lambda.x_1;\lambda.y_1)
```

## Diapositiva 9. Actividad

Dibujar un vector, luego multiplicarlo por: 2, -2 y ½.

¿En qué se diferencia el vector original y el que se obtiene al multiplicarlo
por un número real positivo? Y si el número es negativo?

## Diapositiva 10. Propiedades de la suma vectorial

1. Ley interna:

   $`\displaystyle \forall \overrightarrow{v_1}, \overrightarrow{v_2} \in V : \overrightarrow{v_1} + \overrightarrow{v_2} \in V`$

1. Propiedad Asociativa:

   $`\displaystyle \forall \overrightarrow{v_1}, \overrightarrow{v_2}, \overrightarrow{v_3} \in V : (\overrightarrow{v_1} + \overrightarrow{v_2}) + \overrightarrow{v_3} = \overrightarrow{v_1} + (\overrightarrow{v_2} + \overrightarrow{v_3})`$

1. Propiedad conmutativa:

   $`\displaystyle \forall \overrightarrow{v_1}, \overrightarrow{v_2} \in V : \overrightarrow{v_1} + \overrightarrow{v_2} = \overrightarrow{v_2} + \overrightarrow{v_1}`$

1. Existencia de elemento neutro:

   $`\displaystyle \exists \vec{0} \in V / \forall \vec{v} \in V : \vec{v} + \vec{0} = \vec{0} + \vec{v} = \vec{v}`$

1. Existencia del elemento opuesto o simétrico:

   $`\displaystyle \forall \vec{v} \in V \ \exists -\vec{v} \in V / \vec{v} + (-\vec{v}) = -\vec{v} + \vec{v} = \vec{0}`$

El par (V,+) es Grupo Abeliano

## Diapositiva 11. Propiedades del producto de un vector por un escalar

1. Ley externa:

   $`\displaystyle \forall \vec{v} \in V, \forall \lambda \in R : \lambda.\vec{v} \in V`$

1. distributividad del producto respecto a la suma de vectores:

   $`\displaystyle \forall \overrightarrow{v_1}, \overrightarrow{v_2} \in V \wedge \forall \lambda \in R : \lambda.(\overrightarrow{v_1} + \overrightarrow{v_2}) = \lambda.\overrightarrow{v_1} + \lambda\overrightarrow{v_2}`$

1. distributividad del producto respecto a la suma de escalares:

   $`\displaystyle \forall \vec{v} \in V \wedge \forall \lambda_1, \lambda_2 \in R : (\lambda_1 + \lambda_2).\vec{v} = \lambda_1.\vec{v} + \lambda_2\vec{v}`$

1. Asociativa:

   $`\displaystyle \forall \vec{v} \in V \wedge \forall \lambda_1, \lambda_2 \in R : (\lambda_1.\lambda_2).\vec{v} = \lambda_1.(\lambda_2.\vec{v})`$

1. Elemento neutro para el producto:

   $`\displaystyle \forall \vec{v} \in V \wedge 1 \in R : 1.\vec{v} = \vec{v}`$

## Diapositiva 12. Producto escalar

- Dados los vectores $`\vec{A}`$ y $`\vec{B}`$ el ángulo comprendido entre ellos
  es $`\omega`$

![Dos flechas con origen común y el ángulo ω entre ellas](../../../resources/2014/vectores-presentaciones/operaciones-y-producto-escalar/diap-12-angulo-entre-dos-vectores.png)

- **Definición**:

- El **producto escalar** de dos vectores ( A y B ) es el **número real** que se
  obtiene multiplicando sus módulos por el coseno del ángulo

  <!-- hueco en el original --> que forman.

```math
\vec{A} . \vec{B} = |\vec{A}| . |\vec{B}| . \cos \omega
```

## Diapositiva 13. Actividad

El enunciado de esta diapositiva es una imagen; se transcribe como texto.

Obtener la incógnita que se pide en cada caso:

a) El módulo del vector $`\vec{u}`$ si: $`\vec{u}.\vec{v} = 12`$,
$`|\vec{v}| = 2`$ y θ = 30°

b) El ángulo θ entre los vectores $`\vec{u}`$ y $`\vec{v}`$ si:
$`\vec{u}.\vec{v} = 3`$ , $`|\vec{u}| = 2`$ y $`|\vec{v}| = 3`$

## Diapositiva 14. Producto escalar

*Si* $`\omega \lt 90^{0} \Rightarrow \cos \omega \gt 0 \Rightarrow`$ *El
producto escalar es positivo*\
*Si* $`\omega \gt 90^{0} \Rightarrow \cos \omega \lt 0 \Rightarrow`$ *El
producto escalar es negativo*\
*Si* $`\omega = 90^{0} \Rightarrow \cos \omega = 0 \Rightarrow`$ *El producto
escalar es nulo*

**Vectores perpendiculares**: Dos vectores no nulos son perpendiculares si su
producto escalar es nulo

## Diapositiva 15. Propiedades producto escalar

**Conmutativa**:

```math
\left.\begin{array}{l} \vec{A}.\vec{B} = |\vec{A}|.|\vec{B}|.\cos \omega \\ \vec{B}.\vec{A} = |\vec{B}|.|\vec{A}|.\cos(-\omega) \end{array}\right\} \cos \omega = \cos(-\omega) \Rightarrow \vec{A}.\vec{B} = \vec{B}.\vec{A}
```

**Asociativa de la multiplicación por un escalar**:

```math
\lambda.(\vec{A}.\vec{B}) = (\lambda.\vec{A}).\vec{B} = \vec{A}.(\lambda.\vec{B}) \quad \forall \lambda \in R
```

**Distributiva respecto a la suma de vectores**:

```math
\vec{A}.(\vec{B}+\vec{C}) = \vec{A}.\vec{B} + \vec{A}.\vec{C}
```

**Producto de un vector por si mismo**: El producto escalar de un vector por si
mismo es igual al cuadrado del módulo.

```math
\vec{A}.\vec{A} = |\vec{A}|.|\vec{A}|.\cos 0^{0} = |\vec{A}|.|\vec{A}|.1 = |\vec{A}|^2
```

## Diapositiva 16. Expresión en coordenadas cartesianas

**Producto de versores**: multiplicamos escalarmente los versores

```math
\begin{aligned}
\vec{i}.\vec{i} &= |\vec{i}|^2 = 1
\\ \vec{i}.\vec{j} &= |\vec{i}|.|\vec{j}|.\cos 90^{0} = 1.1.0 = 0
\end{aligned}
```

| . | $`\vec{i}`$ | $`\vec{j}`$ | $`\vec{k}`$ |
| -- | -- | -- | -- |
| $`\vec{i}`$ | 1 | 0 | 0 |
| $`\vec{j}`$ | 0 | 1 | 0 |
| $`\vec{k}`$ | 0 | 0 | 1 |

## Diapositiva 17. Expresión en coordenadas cartesianas

Actividad: Dados los vectores en función de sus coordenadas, hallar el producto
escalar.

```math
\begin{aligned}
\vec{A} &= x_1\vec{i} + y_1\vec{j} + z_1\vec{k}
\\ \vec{B} &= x_2\vec{i} + y_2\vec{j} + z_2\vec{k}
\end{aligned}
```

## Diapositiva 18. Expresión en coordenadas cartesianas

```math
\vec{A}.\vec{B} = x_1.x_2 + y_1y_2 + z_1z_2
```

El producto escalar de dos vectores dados en coordenadas cartesianas es igual a
la suma de los productos de las componentes homólogas.

## Notas sobre el original

Estas notas señalan particularidades del original que se conservaron tal como
figuran; no son correcciones.

- Diapositiva 1: el título «Operaciones entre vectores» aparece dos veces en el
  mismo recuadro. Las diapositivas 15 a 18 tienen un título con saltos de línea
  que el tema muestra en letra muy pequeña.
- Diapositiva 12: el texto deja un espacio en blanco donde iría el símbolo del
  ángulo; en el archivo no hay ningún objeto en esa posición.
- Diapositivas 14, 15 y 16: los grados se escriben con un exponente 0
  ($`90^{0}`$, $`0^{0}`$). En la diapositiva 14 el texto «Si … El producto
  escalar es positivo» forma parte de la misma ecuación.
- Diapositiva 16: la tabla de productos de versores tiene en el archivo las
  celdas del encabezado vacías; los versores de la fila y de la columna son
  objetos de ecuación colocados encima.
- Diapositivas 15 a 18: cada una contiene un objeto de ecuación diminuto (4 × 24
  puntos) con el contenido « . $`\vec{B}`$ » que no se ve en la diapositiva; no
  se transcribe como contenido.
