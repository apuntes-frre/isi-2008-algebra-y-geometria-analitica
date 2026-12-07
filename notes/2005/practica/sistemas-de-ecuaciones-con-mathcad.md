# Sistemas de ecuaciones con Mathcad

> Transcripción de `5-Sist-ec hoja 9,10,11.rtf` (4 páginas según LibreOffice),
> guía de la cátedra de Álgebra y Geometría Analítica sobre el uso del programa
> Mathcad. El encabezado de las páginas dice «U.T.N.– F.R. Resistencia — CATEDRA
> ALGEBRA Y GEOMETRIA ANALITICA — Uso de la Herramienta informática - Programa
> Mathcad». No imprime autor ni año.
> [Procedencia y revisión](../../../resources/2005/fuentes.md).

Hay una versión posterior de la misma guía:
[sistemas de ecuaciones, 2013](../../2013/practica/sistemas-de-ecuaciones-con-mathcad.md).

## Tema: sistemas de ecuaciones

Como indicamos anteriormente existen varias opciones resolver estos sistemas.
Aplicaremos la función **solve** la encontramos abriendo en el menú toolbars --
symbolic -- solve.

Resolvemos el siguiente Sistema:

```math
\begin{cases}
x + y + z = 3 \\
-y + 6z = 2 \\
x + 3y - z = -1
\end{cases}
```

Previamente analizamos el Sistema por el teorema de Rouche Fobenius. Para ello
con el menú Matriz creamos las matrices:

```math
B := \begin{pmatrix}
1 & 1 & 1 \\
0 & -1 & 6 \\
1 & 3 & -1
\end{pmatrix}
\qquad
B1 := \begin{pmatrix}
1 & 1 & 1 & 3 \\
0 & -1 & 6 & 2 \\
1 & 3 & -1 & -1
\end{pmatrix}
```

Matriz ampliada    Matriz coeficientes

```math
\mathrm{rank}(B) = 3
\qquad
\mathrm{rank}(B1) = 3
```

recuerde que con esa función obtengo el rango

Rango B= Rango B1 = Nº incog: 3   →   **S.C.D** (solución única)

**Nota:** Una forma rápida de crear la Matriz Ampliada es usando de base a B y
posicionándonos en el elementos $`a_{3,3}`$ hacer clic en la tabla de Matriz
como si fuéramos a crear una y poner **Rows=0 y Columns=1 y Clic en Insert**
luego le cambiamos el nombre y la llamamos B1

Ahora resolvemos el Sistema que sabemos que tiene solución y es única

Primeramente creamos una Matriz de tantas filas como ecuaciones y una columna,
le asignamos el nombre de un vector **v:= ,** dentro de cada fila escribimos la
ecuaciones tener en cuenta que el signo **”=” , lo hacemos con ctrl +** , luego
tipeamos **solve y** cargamos en el guarda espacio cargamos las **variables
x,y,z. Haciendo clic fuera del cuadro aparece la solución:**

```math
v := \begin{pmatrix}
x + y + z = 3 \\
-y + 6z = 2 \\
x + 3y - z = -1
\end{pmatrix}
\mathrm{solve},
\begin{pmatrix}
x \\
y \\
z
\end{pmatrix}
\rightarrow
\begin{pmatrix}
5 & -2 & 0
\end{pmatrix}
```

Solución del sistema **{ 5 ; -2 ; 0 }**

Verificamos:

**1ºEcuac.** $`5 - 2 \cdot 3 = -1`$   **2º Ecuac** $`2 + 0 = 2`$   **3º Ecuac**
5 – 2 + 0 = 3   Verifican

## Resolvemos un Sistema de 4x4. Este Sistema lo resolvemos por varios métodos

```math
\begin{cases}
-x + 3y + z + 6w = -5 \\
9x - y + 5z + 12w = -1 \\
3x - 2y - 4z + 3w = -2 \\
-x + 12y - 6z + 9w = -10
\end{cases}
```

Previamente analizamos por el teorema de Rouche --Frobenius, para lo cual
creamos la matriz de los coeficientes A y la matris ampliada A1

```math
A := \begin{pmatrix}
-1 & 3 & 1 & 6 \\
9 & -1 & 5 & 12 \\
3 & -2 & -4 & 3 \\
-1 & 12 & -6 & 9
\end{pmatrix}
\qquad
A1 := \begin{pmatrix}
-1 & 3 & 1 & 6 & -5 \\
9 & -1 & 5 & 12 & -1 \\
3 & -2 & -4 & 3 & -2 \\
-1 & 12 & -6 & 9 & 10
\end{pmatrix}
```

Analizamos el valor del Rango de la matriz de los coficientes y la ampliada

```math
\mathrm{rank}(A) = 4
\qquad
\mathrm{rank}(A1) = 4
```

**Rango A**= **Rango A´**=Nº incog   ⇒   **S.C.D Sol única**

### Resolvemos con la sentencia solve

```math
u := \begin{pmatrix}
-x + 3y + z + 6w = -5 \\
9x - y + 5z + 12w = -1 \\
3x - 2y - 4z + 3w = -2 \\
-x + 12y - 6z + 9w = 10
\end{pmatrix}
\mathrm{solve},
\begin{pmatrix}
x \\
y \\
z \\
w
\end{pmatrix}
\rightarrow
\begin{pmatrix}
\dfrac{35}{16} & \dfrac{17}{8} & \dfrac{-1}{16} & \dfrac{-73}{48}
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

### Resolvemos el mismo Sistema de Ecuaciones por el Teorema de SARRUS

```math
AX := \begin{pmatrix}
-5 & 3 & 1 & 6 \\
-1 & -1 & 5 & 12 \\
-2 & -2 & -4 & 3 \\
10 & 12 & -6 & 9
\end{pmatrix}
\qquad
|AX| = -7.56 \times 10^{3}
```

```math
AY := \begin{pmatrix}
-1 & -5 & 1 & 6 \\
9 & -1 & 5 & 12 \\
3 & -2 & -4 & 3 \\
-1 & 10 & -6 & 9
\end{pmatrix}
\qquad
|AY| = -7.344 \times 10^{3}
```

```math
AZ := \begin{pmatrix}
-1 & 3 & -5 & 6 \\
9 & -1 & -1 & 12 \\
3 & -2 & -2 & 3 \\
-1 & 12 & 10 & 9
\end{pmatrix}
\qquad
|AZ| = 216
```

```math
AW := \begin{pmatrix}
-1 & 3 & 1 & -5 \\
9 & -1 & 5 & -1 \\
3 & -2 & -4 & -2 \\
-1 & 12 & -6 & 10
\end{pmatrix}
\qquad
|AW| = 5.256 \times 10^{3}
```

Recordamos que ya teníamos definida la matriz de los coeficientes A

```math
|A| = -3.456 \times 10^{3}
```

Aplicando **SARRUS**

```math
x := \frac{|AX|}{|A|}
\qquad
x = 2.188
\qquad\qquad
y := \frac{|AY|}{|A|}
\qquad
y = 2.125
```

```math
w := \frac{|AW|}{|A|}
\qquad
w = -1.521
\qquad\qquad
z := \frac{|AZ|}{|A|}
\qquad
z = -0.063
```

### Resolucion Reduciendo el Sistema por Gauss-Jordan

Recordando que mediante operaciones elementales **triagulamos la Matriz
ampliada** de manera de despejar directamenta cada incognita, esta operación el
progama MatCad como ya vimos la realiza con la función **rref(matriz).**

Matriz Triangulada:

```math
\mathrm{rref}(A1) = \begin{pmatrix}
1 & 0 & 0 & 0 & 2.188 \\
0 & 1 & 0 & 0 & 2.125 \\
0 & 0 & 1 & 0 & -0.063 \\
0 & 0 & 0 & 1 & -1.521
\end{pmatrix}
```

De aquí despejamos directamente los valores.

Solución: { 2,188 ; 2,125 ; -0,063 ; -1,521 }

Como vemos son iguales los valores a los determinados con los otros sistemas.

## Notas sobre el original

- Los rótulos de las dos primeras matrices están cambiados: B es la de los
  coeficientes y B1, la ampliada.
- En la primera verificación, las cuentas bajo «1ºEcuac.» y «3º Ecuac» están
  cruzadas: `5 - 2·3 = -1` corresponde a la tercera ecuación y `5 – 2 + 0 = 3`,
  a la primera.
- El sistema de 4x4 se enuncia con término independiente −10 en la cuarta
  ecuación, pero las matrices, la sentencia `solve` y las verificaciones usan
  10\.
- Lo que la guía llama «Teorema de SARRUS» es el cociente de determinantes que
  la versión 2013 llama «Regla de Cramer».
- Se conservan las erratas «Fobenius», «el elementos», «la ecuaciones»,
  «matris», «coficientes», «triagulamos», «directamenta», «incognita»,
  «progama», «MatCad» y «Resolucion».
- Las ecuaciones de los dos sistemas son objetos de Equation 3.0 que LibreOffice
  convierte mal; se leyeron de sus vistas previas originales.
