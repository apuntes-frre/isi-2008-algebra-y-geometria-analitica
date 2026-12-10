# Vectores: ángulo, producto vectorial y producto mixto (presentación)

> Transcripción de `VECTORES_3_.pptx` (21 diapositivas), presentación de la
> Unidad 1 de Álgebra y Geometría Analítica de la UTN FRRe. El archivo no
> imprime autor y su fecha de última modificación es 2014-04-09. Cada
> diapositiva lleva el pie «UTN FRRe» y su número; los títulos se ven en
> mayúsculas por el estilo del tema y se transcriben con mayúscula inicial. Las
> imágenes de la presentación que provienen de otros sitios no se publican: se
> reemplazan por una descripción entre corchetes y se registran en la
> [procedencia](../../../resources/2014/fuentes.md). El diagrama dibujado dentro
> de la presentación (diapositiva 2) se recortó de ella.
> [Procedencia y revisión](../../../resources/2014/fuentes.md).

## Diapositiva 1. Ángulo entre dos vectores

### Hallar el ángulo entre los vectores

```math
\vec{A} = (x_1;y_1;z_1) \text{ y } \vec{B} = (x_2;y_2;z_2)
```

```math
\vec{A}.\vec{B} = |\vec{A}|.|\vec{B}|.\cos \alpha
```

```math
\cos \alpha = \frac{\vec{A}.\vec{B}}{|\vec{A}|.|\vec{B}|} = \frac{x_1.x_2 + y_1y_2 + z_1z_2}{\sqrt{x_1^2 + y_1^2 + z_1^2}.\sqrt{x_2^2 + y_2^2 + z_2^2}}
```

## Diapositiva 2. Interpretación geométrica del producto escalar

Sean los vectores $`\vec{A}`$ y $`\vec{B}`$

![Vectores A y B con el ángulo α entre ellos y la proyección de B sobre A](../../../resources/2014/vectores-presentaciones/producto-vectorial-y-mixto/diap-02-proyeccion-de-b-sobre-a.png)

```math
\vec{A}.\vec{B} = |\vec{A}|.|\vec{B}|.\cos \alpha \wedge \cos \alpha = \frac{\mathrm{Proy}_{\vec{B}/\vec{A}}}{|\vec{B}|}
```

```math
\Rightarrow \vec{A}.\vec{B} = |\vec{A}|.|\vec{B}|.\frac{\mathrm{Proy}_{\vec{B}/\vec{A}}}{|\vec{B}|} = |\vec{A}|.\mathrm{Proy}_{\vec{B}/\vec{A}}
```

## Diapositiva 3. Interpretación geométrica del producto escalar

```math
\vec{B}.\vec{A} = |\vec{B}|.|\vec{A}|.\cos(-\alpha) \wedge \cos(-\alpha) = \frac{\mathrm{Proy}_{\vec{A}/\vec{B}}}{|\vec{A}|}
```

```math
\Rightarrow \vec{B}.\vec{A} = |\vec{B}|.|\vec{A}|.\frac{\mathrm{Proy}_{\vec{A}/\vec{B}}}{|\vec{A}|} = |\vec{B}|.\mathrm{Proy}_{\vec{A}/\vec{B}}
```

$`\therefore`$ **El producto escalar de dos vectores es igual al módulo de uno
de ellos por la proyección del otro sobre él.**

## Diapositiva 4. Producto vectorial

El producto vectorial de dos vectores A y B de R<sup>3</sup> es el vector AxB
con las siguientes características:

> **[Imagen no publicada]** Dos figuras. La primera muestra, con origen en 0,
> los vectores A y B con marcas de ángulo recto y el vector AxB perpendicular a
> ambos. La segunda es una fotografía de una mano derecha con el pulgar hacia
> arriba, una recta vertical rotulada «I» y curvas azules en espiral alrededor
> de ella.

## Diapositiva 5. Producto vectorial

**Dirección**: perpendicular al plano determinado por A y B .

**Sentido**: el determinado por el triedro directo, regla de la mano derecha ó
del tirabuzón.

**Módulo**:

```math
|\vec{A} \times \vec{B}| = |\vec{A}|.|\vec{B}|.\mathop{\mathrm{sen}}\nolimits \alpha
```

**Observación**: el producto vectorial también llamado producto cruz se puede
indicar :

```math
\vec{A} \times \vec{B} \ \text{ó} \ \vec{A} \wedge \vec{B}
```

## Diapositiva 6. Producto vectorial

### El producto vectorial no es conmutativo

> **[Imagen no publicada]** Un vector azul «a×b» hacia arriba y otro verde hacia
> abajo, rotulado «b×a =−a×b»; los vectores «a» (violeta) y «b» (verde) con el
> ángulo θ entre ellos, el versor «n̂» (rojo) y una marca de ángulo recto.

## Diapositiva 7. Interpretación geométrica del módulo del producto vectorial

El módulo de $`\vec{a} \times \vec{b}`$ está representado geométricamente por el
área del paralelogramo determinado por los mismos vectores.

> **[Imagen no publicada]** Un paralelogramo determinado por los vectores a y b
> con el ángulo θ; se leen los rótulos «a×b», «b», «a», «θ» y «|a×b|».

```math
|\vec{a} \times \vec{b}| = |\vec{a}|.|\vec{b}|.\mathop{\mathrm{sen}}\nolimits \theta
```

```math
\mathop{\mathrm{sen}}\nolimits \theta = \frac{h}{|\vec{b}|}
```

```math
|\vec{a} \times \vec{b}| = |\vec{a}|.|\vec{b}|.\frac{h}{|\vec{b}|} = |\vec{a}|.h =
```

área del paralelogramo

## Diapositiva 8. Propiedades

Si *u*, $`\vec{v}`$ y $`\vec{w}`$ son vectores en R<sup>3</sup> y c es un
escalar, entonces las siguientes propiedades son verdaderas

1. $`\vec{u} \times \vec{v} = -(\vec{v} \times \vec{u})`$
1. $`\vec{u} \times (\vec{v} + \vec{w}) = \vec{u} \times \vec{v} + \vec{u} \times \vec{w}`$
1. $`c(\vec{u} \times \vec{v}) = c\vec{u} \times \vec{v} = \vec{u} \times c\vec{v}`$
1. $`\vec{u} \times \vec{0} = \vec{0} \times \vec{u} = \vec{0}`$ ( $`\vec{0}`$ :
   vector nulo)
1. $`\vec{u} \times \vec{u} = \vec{0}`$

**Observación**:

El producto vectorial es **no asociativo**

## Diapositiva 9. Producto vectorial de vectores expresados en coordenadas cartesianas

Producto de versores:

> **[Imagen no publicada]** Ejes z+, y+ y x+ con los versores i, j y k dibujados
> con flechas azules y la igualdad «i × j = k».

```math
\vec{i} \times \vec{i} = \vec{0} \ \textit{¿Por qué?}
```

```math
\vec{i} \times \vec{j} = \vec{k}
```

| x | i | j | k |
| -- | -- | -- | -- |
| i | 0 | k | -j |
| j | -k | 0 | i |
| k | j | -i | 0 |

## Diapositiva 10. Producto vectorial de vectores expresados en coordenadas cartesianas

**Actividad**: Dados los vectores en función de sus coordenadas, hallar el
producto vectorial.

```math
\begin{aligned}
\vec{A} &= x_1\vec{i} + y_1\vec{j} + z_1\vec{k}
\\ \vec{B} &= x_2\vec{i} + y_2\vec{j} + z_2\vec{k}
\end{aligned}
```

## Diapositiva 11. Producto vectorial de vectores expresados en coordenadas cartesianas

El producto vectorial de dos vectores dados en función de sus coordenadas es
igual al vector que se obtiene desarrollando el siguiente determinante simbólico

```math
\vec{A} \times \vec{B} = \begin{vmatrix} \vec{i} & \vec{j} & \vec{k} \\ x_1 & y_1 & z_1 \\ x_2 & y_2 & z_2 \end{vmatrix}
```

## Diapositiva 12. Producto vectorial de vectores expresados en coordenadas cartesianas

**Actividad**: Dados los vectores en función de sus coordenadas, hallar
$`\vec{A} \times \vec{B}`$ y $`\vec{B} \times \vec{A}`$

```math
\begin{aligned}
\vec{A} &= 2\vec{i} - 3\vec{j} + \vec{k}
\\ \vec{B} &= 3\vec{i} + 2\vec{j} + 4\vec{k}
\end{aligned}
```

## Diapositiva 13. Producto mixto

**Se llama Producto Mixto de tres vectores** $`\vec{A}`$; $`\vec{B}`$ y
$`\vec{C}`$ **al escalar que resulta de la siguiente operación :**

```math
\vec{A}.(\vec{B} \times \vec{C})
```

**¿Es posible resolver** $`(\vec{A}.\vec{B}) \times \vec{C}`$ **?**

## Diapositiva 14. Producto mixto de vectores expresados en coordenadas cartesianas

Sean los vectores:

```math
\begin{aligned}
\vec{A} &= x_1\vec{i} + y_1\vec{j} + z_1\vec{k}
\\ \vec{B} &= x_2\vec{i} + y_2\vec{j} + z_2\vec{k}
\\ \vec{C} &= x_3\vec{i} + y_3\vec{j} + z_3\vec{k}
\end{aligned}
```

Calcular:

```math
\vec{A}.(\vec{B} \times \vec{C})
```

## Diapositiva 15. Producto mixto de vectores expresados en coordenadas cartesianas

```math
\vec{A}.(\vec{B} \times \vec{C}) = \begin{vmatrix} x_1 & y_1 & z_1 \\ x_2 & y_2 & z_2 \\ x_3 & y_3 & z_3 \end{vmatrix}
```

Observación:

```math
\vec{A}.(\vec{B} \times \vec{C}) = (\vec{A} \times \vec{B}).\vec{C} = (\vec{A}, \vec{B}, \vec{C})
```

## Diapositiva 16. Actividad

Sean los vectores:

```math
\begin{aligned}
\vec{A} &= \vec{i} + 2\vec{j} + 3\vec{k}
\\ \vec{B} &= \vec{j} + 2\vec{k}
\\ \vec{C} &= \vec{i} + \vec{k}
\end{aligned}
```

Calcular:

```math
\vec{A}.(\vec{B} \times \vec{C})
```

## Diapositiva 17. Interpretación geométrica del producto mixto

**Consideremos tres vectores de R<sup>3</sup> que no estén en el mismo plano**

> **[Imagen no publicada]** Un paralelepípedo trazado en rojo sobre los vectores
> U, V y W, con el vector U×V perpendicular a la base y el ángulo α entre U×V y
> W; el rótulo superior dice «[U,V,W]».

## Diapositiva 18. Interpretación geométrica del producto mixto

**Sabemos que** $`|\vec{U} \times \vec{V}|`$ **= área del paralelogramo formado
por estos vectores .**

```math
(\vec{U} \times \vec{V}).\vec{W} = |\vec{U} \times \vec{V}|.|\vec{W}|.\cos \alpha
```

```math
\cos \alpha = \frac{h}{|\vec{W}|}
```

```math
(\vec{U} \times \vec{V}).\vec{W} = |\vec{U} \times \vec{V}|.|\vec{W}|.\frac{h}{|\vec{W}|} = |\vec{U} \times \vec{V}|.h =
```

### Área del paralelog. por altura= Volumen del paralelepípedo

## Diapositiva 19. Interpretación geométrica del producto mixto

**El volumen del paralelepípedo determinado por los tres vectores** $`\vec{U}`$,
$`\vec{V}`$ y $`\vec{W}`$ **es igual al valor absoluto del producto mixto de
estos tres vectores**

## Diapositiva 20. Interpretación geométrica del producto mixto

¿ Si tres vectores son coplanares, cual será el valor de su producto mixto?

## Diapositiva 21. Actividad

### Determinar si los vectores son coplanares

```math
\begin{aligned}
\vec{A} &= 2\vec{i} + 3\vec{j}
\\ \vec{B} &= -\vec{i} + \vec{j} + \vec{k}
\\ \vec{C} &= \vec{i} + 4\vec{j} - \vec{k}
\end{aligned}
```

## Notas sobre el original

Estas notas señalan particularidades del original que se conservaron tal como
figuran; no son correcciones.

- Diapositivas 4, 8 y 9: el texto escribe el producto vectorial con la letra x
  («AxB», «u x v» y el encabezado «x» de la tabla de versores). En las
  diapositivas 4 y 9 se conservó la letra; en las fórmulas de la diapositiva 8
  se transcribió con el símbolo ×.
- Diapositiva 8: los vectores se marcan con flechas dibujadas como líneas
  sueltas sobre las letras; en la frase inicial falta la flecha sobre la u. La
  tabla de la diapositiva 9 no lleva flechas.
- Diapositiva 2: los objetos de ecuación $`\vec{A}`$ y $`\vec{B}`$ de la frase
  «Sean los vectores … y …» están colocados a la derecha de la «y»; se
  transcribió como «Sean los vectores A y B».
- Diapositivas 5 y 7: el ángulo entre los vectores se llama α en la diapositiva
  5 y θ en la diapositiva 7.
- Diapositiva 9: el texto «¿Por qué?» es parte de la ecuación de la fila de
  arriba.
- Diapositivas 1 a 7: cada una contiene un objeto de ecuación diminuto (4 × 24
  puntos) con el contenido « . $`\vec{B}`$ » que no se ve en la diapositiva; no
  se transcribe como contenido.
- Diapositiva 3: el símbolo ∴ que precede al texto es un carácter de la fuente
  Symbol (código privado U+F05C) y se transcribió como ∴.
