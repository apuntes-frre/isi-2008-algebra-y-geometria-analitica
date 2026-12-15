# Fuentes 2014

## Origen e inventario

Carpeta canónica en OneDrive:
`Facultad/Materias Homogeneas/Algebra y Geometria Analitica` (mapeo pendiente en
el repo de control: se identificó por el contenido). El inventario completo de
la carpeta (54 archivos, 54 SHA-256 distintos, sin software ni comprimidos) está
en [inventario-de-fuentes](../common/inventario-de-fuentes.md). Las copias de
trabajo se verificaron por SHA-256 con `.github/transcription/preflight.py`; los
originales no se modificaron. Ningún original está en una carpeta de año: el año
de esta carpeta es el que declara cada documento. La fecha de los archivos en
OneDrive (2016-05-13 para casi todos) es la de la copia, no una fecha impresa.

Este año reúne dos originales del lote AGA-a (programa de la cátedra) y tres del
lote AGA-c (presentaciones de la Unidad 1, Vectores). El año del programa sale
del texto: la planificación dice «Ciclo Lectivo: 2014» y el cronograma,
«CRONOGRAMA DE CLASES 2014». Las tres presentaciones no imprimen año: se ubican
en 2014 por la fecha de última modificación de sus metadatos (2014-11-05 las dos
primeras y 2014-04-09 la tercera), que no es una fecha impresa; ver las
decisiones pendientes de la cola.

Reúne además las dos presentaciones del lote AGA-e (Unidad 3, Determinantes:
`DETERMINANTES_1_.pptx` y `DETERMINANTES_2_.pptx`). Tampoco imprimen año: se
ubican en 2014 por la fecha de última modificación de sus metadatos (2014-11-05
las dos), que no es una fecha impresa; ver las decisiones pendientes de la cola.
El apunte de la misma unidad está en 2015 (ver
[fuentes 2015](../2015/fuentes.md)).

| Original | SHA-256 | Extensión | Destino |
| -- | -- | -- | -- |
| `Planificacion_Alg_y_G_A_2014_2_1_.docx` | `e157ef44962dbd869291565ce4c12becd1ed0276b95e4758d3d61fc24daf5645` | 40733 bytes, 13 páginas según Word y LibreOffice | [planificación de la cátedra](../../notes/2014/teoria/planificacion-de-la-catedra.md) |
| `Cronograma_alg_y_g.a._2014_2_.docx` | `c994ca48c733c4ffe4fcf8581a3a78b1cfc24f2f5eee6d062dcc8e2b1767f549` | 13738 bytes, 2 páginas según Word y LibreOffice | [cronograma de clases](../../notes/2014/teoria/cronograma-de-clases.md) |
| `VECTORES_1_.pptx` | `c83c77f60767cf5db065633ecca9259fb37ad7395588e0f167c32d285b1f0d77` | 374309 bytes, 23 diapositivas | [definición y módulo (presentación)](../../notes/2014/teoria/vectores-definicion-y-modulo-presentacion.md) |
| `VECTORES_2_.pptx` | `bb30c1954c7a0dcf83f20fca00dbcbd76cfea69a11c4d69d857e43e00ae6faa9` | 254451 bytes, 18 diapositivas | [operaciones y producto escalar (presentación)](../../notes/2014/teoria/vectores-operaciones-y-producto-escalar-presentacion.md) |
| `VECTORES_3_.pptx` | `7edc3040cdcd03f62224f869e01c2f0fa3c8b06b4f367774ed6d0834521b596c` | 289807 bytes, 21 diapositivas | [producto vectorial y mixto (presentación)](../../notes/2014/teoria/vectores-producto-vectorial-y-mixto-presentacion.md) |
| `DETERMINANTES_1_.pptx` | `9b2ea54cd3b0a48834bb17418c6c7a562c212be088616018f38e217014cd8b41` | 79313 bytes, 6 diapositivas | [regla de Sarrus (presentación)](../../notes/2014/teoria/determinantes-regla-de-sarrus-presentacion.md) |
| `DETERMINANTES_2_.pptx` | `30e29d8d335627653831b9efdad5620a287ac4b42e134b699824c352f42b22c3` | 168361 bytes, 23 diapositivas | [axiomas, adjunta e inversa (presentación)](../../notes/2014/teoria/determinantes-axiomas-adjunta-e-inversa-presentacion.md) |

Autoría: ninguno de los dos documentos imprime un autor. La planificación nombra
al director del área y al equipo docente (profesores y auxiliares, con sus
horarios) y esos nombres se publican como constan; ver las decisiones pendientes
de la cola. Los metadatos de los DOCX traen nombres de usuario de Windows y
fechas de creación (2014-03-06); no se publican los nombres. Las tres
presentaciones tampoco imprimen autor: el pie de cada diapositiva dice «UTN
FRRe». Sus metadatos traen nombres de usuario (de la plantilla y de la última
modificación) que no se publican.

## Planificación de la cátedra 2014

### Herramientas

- Base: Pandoc 3.14 a GFM (`--wrap none`). Las dos tablas de nóminas, que Pandoc
  entrega como tablas HTML con celdas de varios párrafos, se pasaron a tablas
  GFM con un script propio (los saltos de párrafo de una celda pasan a `<br>` y
  la negrita se conserva); se quitó el subrayado `<u>`, que GitHub elimina, y
  los títulos en mayúsculas se pasaron a tipo oración. Los tres cuadros de
  «Anual», «1er. Cuatrimestre» y «2do. Cuatrimestre» son rectángulos dibujados
  que Pandoc omite; se leyeron en el XML (solo el de «Anual» tiene relleno
  negro) y se transcribieron como ☒ y ☐.
- LibreOffice 26.8.0.0.alpha0 (perfil temporal aislado) para renderizar el DOCX
  a PDF y comparar el aspecto (13 páginas).

### Comprobaciones

- Comparación palabra por palabra, en orden, de la nota con el texto del
  `document.xml` (3328 palabras del original frente a 3350 de la nota): las
  únicas diferencias son los títulos y rótulos que agregó la nota («Datos
  generales», «[en blanco en el original]», ☒ y ☐), los dos puntos de los
  rótulos de sección y un espacio tras «T de Inf.».
- Sin cambios con control de cambios, texto oculto, comentarios, notas al pie,
  hipervínculos, ecuaciones ni imágenes; el encabezado está vacío y el pie
  numera las páginas. El único contenido gráfico son los tres rectángulos.
- Revisadas las 13 páginas del render (hojas de contacto a 60 dpi, para el orden
  y la estructura; el texto se verificó con la comparación anterior). Las
  viñetas de «Taller de informática» y el cuadro «REGULAR / INFORMÁTICA» (armado
  con tabuladores) se compararon con la página renderizada; la página 13
  contiene solo la última fila de la nómina de auxiliares.

### Pérdidas y pendientes

- Ninguna pérdida de texto. Las erratas y las inconsistencias internas del
  original se conservan y figuran en las notas de la planificación.

## Cronograma de clases 2014

### Herramientas

- Base: Pandoc 3.14 a GFM; la tabla HTML se pasó a GFM a mano (celdas de varios
  párrafos con `<br>`, filas de parciales y recuperatorios en negrita, como en
  el original). LibreOffice para el render (2 páginas).

### Comprobaciones

- Comparación palabra por palabra con el texto del `document.xml` (366 palabras
  frente a 367): la única diferencia es el título «Cronograma» de la sección.
- Revisadas las 2 páginas renderizadas. La última fila de la tabla («Segundo
  Integ.») queda partida entre las dos páginas: en la segunda queda solo «2015»,
  el final de «Segunda mesa Ex. Final 2015».

### Pérdidas y pendientes

- Ninguna.

## Presentaciones de la Unidad 1: Vectores (VECTORES_1, 2 y 3)

Tres presentaciones PPTX sobre la Unidad 1 (definición y módulo; operaciones y
producto escalar; producto vectorial y mixto), con 23, 18 y 21 diapositivas.
Ninguna imprime año ni autor; ver «Origen e inventario».

### Herramientas

- LibreOffice 26.8.0.0.alpha0 (perfil temporal aislado) para renderizar los tres
  PPTX a PDF y Poppler 26.12.0 (`pdftoppm`) para obtener una imagen de cada
  diapositiva. MarkItDown 0.1.10 para la primera extracción del texto y el XML
  de cada diapositiva (`ppt/slides/slideN.xml`) como referencia del texto
  exacto, incluidos los cuadros de texto y su orden.
- Ecuaciones: son 115 objetos OLE `Equation.3` (Equation Editor/MathType 3.x):
  19 en VECTORES_1, 51 en VECTORES_2 y 45 en VECTORES_3. MarkItDown los omite y
  LibreOffice los dibuja con errores (en las diapositivas 10 y 11 de VECTORES_2
  salen espejadas). Se decodificaron con un decodificador MTEF v3 propio, un
  script temporal que no forma parte del repo, a texto con estructura
  (fracciones, subíndices, vectores, matrices), y la nota se escribió contra esa
  decodificación y contra la lectura visual de cada diapositiva. Esa lectura la
  hizo un modelo con visión; sin revisión humana.
- Figuras: cinco diagramas son dibujos nativos de PowerPoint (formas y rótulos),
  no imágenes incrustadas. Se recortaron del render y se publican como PNG en
  `resources/2014/vectores-presentaciones/`: `definicion-y-modulo/`
  (diapositivas 6, 8 y 9), `operaciones-y-producto-escalar/` (diapositiva 12) y
  `producto-vectorial-y-mixto/` (diapositiva 2). Las demás figuras de las
  presentaciones son imágenes incrustadas que no se publican (ver abajo).

### Comprobaciones

- Revisadas una por una las 62 diapositivas renderizadas (23 + 18 + 21).
- Comparación del texto de cada nota con el texto de los XML de las
  diapositivas, palabra por palabra (bolsa de palabras, sin las ecuaciones ni
  las notas sobre el original): no falta ninguna palabra del original en
  VECTORES_2 ni en VECTORES_3. En VECTORES_1 faltan «sistemas» y «coordenadas»
  una vez porque el título de la diapositiva 10 figura dos veces en el archivo
  (marcador de título y cuadro de texto superpuesto) y se transcribe una. Las
  palabras que agrega cada nota son los títulos de diapositiva, «Diapositiva» y
  las descripciones de las imágenes no publicadas y del enunciado de la
  diapositiva 13 de VECTORES_2.
- Ecuaciones: se comparó, diapositiva por diapositiva, el conjunto de letras,
  cifras y símbolos del LaTeX de la nota con el de la decodificación MTEF. Las
  diferencias que quedan son ajenas a las fórmulas: rótulos que ya están dentro
  de las figuras recortadas (`A`, `B`, `α`, `Proy`, `v` de las diapositivas 8 de
  VECTORES_1 y 2 de VECTORES_3), texto corrido que la nota escribe como
  matemática en línea (por ejemplo, el enunciado de la diapositiva 13 de
  VECTORES_2) y los objetos ocultos de abajo.
- Cada nota termina con «Notas sobre el original», que lista las erratas y
  particularidades conservadas sin corregir (huecos en el texto, grados escritos
  como `90^{0}`, etc.).

### Imágenes incrustadas que no se publican

Las presentaciones incluyen 18 imágenes ráster tomadas de sitios de terceros o
de archivos locales de origen desconocido, sin licencia indicada. No se
publican; cada nota las describe con un recuadro «[Imagen no publicada]» en su
lugar. El texto alternativo de cada imagen (URL o ruta de origen) permite
identificarla en el original. Además, los tres PPTX traen la misma textura de 16
× 16 px del tema (`image1.jpeg`), que no es contenido.

| Presentación | Diapositiva | Archivo en el PPTX | Origen según el texto alternativo |
| -- | -- | -- | -- |
| VECTORES_1 | 3 | `image2.jpeg` | blogspot.com, `vectores.jpg` |
| VECTORES_1 | 4 | `image3.png` | archivo local `…\Desktop\PL.png` |
| VECTORES_1 | 5 | `image4.jpeg` | blogspot.com, `vect4.jpg` |
| VECTORES_1 | 7 | `image5.png` | blogspot.com, `definicion+vector.png` |
| VECTORES_1 | 12 | `image10.png` | archivo local `…\Desktop\s.png` |
| VECTORES_1 | 15 | `image15.jpeg` | docencia.udea.edu.co, `fig335b.jpg` |
| VECTORES_1 | 16 | `image16.png` | archivo local `…\Desktop\r3.png` |
| VECTORES_1 | 20 | `image22.jpeg` | blogspot.com, `vectores+5.jpg` |
| VECTORES_1 | 21 | `image24.gif` | «Distancia010»; coincide con la figura de la p. 5 del [apunte](../../notes/2015/teoria/vectores-apunte.md) |
| VECTORES_2 | 1 | `image2.gif` | miportal.edu.sv, `cuerpo_Vector5.gif` |
| VECTORES_2 | 5 | `image13.jpeg` | upload.wikimedia.org, `Resta_de_vectores.JPG` |
| VECTORES_2 | 13 | `image36.png` | archivo local `…\Desktop\cup.png`; imagen del enunciado, transcrito como texto |
| VECTORES_3 | 4 | `image15.jpeg` | docencia.udea.edu.co, `Fig362.jpg` |
| VECTORES_3 | 4 | `image16.jpeg` | blogspot.com, `image001.jpg` |
| VECTORES_3 | 6 | `image19.png` | upload.wikimedia.org, `Crossproduct.png` |
| VECTORES_3 | 7 | `image24.jpeg` | miniatura de Google (`gstatic.com`) |
| VECTORES_3 | 9 | `image27.jpeg` | miniatura de Google (`gstatic.com`) |
| VECTORES_3 | 17 | `image42.jpeg` | miniatura de Google (`gstatic.com`) |

### Pérdidas y pendientes

- No se publican las 18 imágenes de la tabla anterior; la decisión sobre su
  procedencia queda para el usuario.
- Huecos del original, señalados con un comentario o una nota: en VECTORES_1,
  diapositivas 8, 13 y 20 (falta un símbolo de vector o de segmento) y, en
  VECTORES_2, el símbolo del ángulo en blanco de la diapositiva 12.
- Objetos ocultos: las diapositivas 15 a 18 de VECTORES_2 y 1 a 7 de VECTORES_3
  traen un objeto de ecuación diminuto con `B⃗` que no se ve en el render; no se
  transcribió.
- La fidelidad de las ecuaciones se apoya en la decodificación MTEF y en una
  lectura con visión sin revisión humana.

## Presentaciones de la Unidad 3: Determinantes (DETERMINANTES_1 y 2)

Dos presentaciones PPTX: `DETERMINANTES_1_.pptx` (determinantes de orden 1, 2 y
3 y regla de Sarrus, 6 diapositivas) y `DETERMINANTES_2_.pptx` (definición
axiomática, propiedades, menores, cofactores, desarrollo por una línea, matriz
adjunta e inversa, 23 diapositivas). Ninguna imprime año ni autor; ver «Origen e
inventario». Los metadatos traen nombres de usuario (de la plantilla y de la
última modificación) que no se publican. No tienen notas del orador,
diapositivas ocultas ni hipervínculos.

### Herramientas

- LibreOffice 26.8.0.0.alpha0 (perfil temporal aislado) para renderizar los dos
  PPTX a PDF y Poppler 26.12.0 (`pdftoppm`) para obtener una imagen de cada
  diapositiva. MarkItDown 0.1.10 para la primera extracción del texto y el XML
  de cada diapositiva (`ppt/slides/slideN.xml`) como referencia del texto
  exacto.
- Ecuaciones: son 33 objetos OLE `Equation.3` (Equation Editor/MathType 3.x): 2
  en DETERMINANTES_1 y 31 en DETERMINANTES_2. MarkItDown los omite y LibreOffice
  no dibuja bien la sumatoria con límites. Se decodificaron (MTEF v3) con un
  decodificador propio, un script temporal que no forma parte del repo, y la
  nota se escribió contra esa decodificación y contra la lectura visual de cada
  diapositiva. Esa lectura la hizo un modelo con visión; sin revisión humana.
- Figuras: dos GIF de DETERMINANTES_1 (diapositivas 4 y 5, «positivo» y
  «negativo»; 144 × 74 px, con color) convertidos a PNG sobre fondo blanco con
  Pillow y publicados en
  `resources/2014/determinantes-presentaciones/regla-de-sarrus/`. Son las
  versiones en colores de las dos figuras de la página 2 del
  [apunte](../../notes/2015/teoria/determinantes-apunte.md). DETERMINANTES_2 no
  trae imágenes, salvo una textura de fondo de 5 × 5 px que no es contenido.

### Comprobaciones

- Revisadas una por una las 29 diapositivas renderizadas (6 + 23).
- Los 33 objetos de ecuación se decodificaron por completo (el decodificador
  consumió todos los bytes). Se compararon con las notas: en DETERMINANTES_1 las
  5 líneas de ecuación coinciden; en DETERMINANTES_2 coinciden las 32 líneas
  salvo las dos sumatorias con límites (objetos 15 y 16, filas y columnas del
  desarrollo por una línea), que el programa no dibuja y se verificaron en el
  render.
- Comparación del texto de cada nota con el texto de los XML de las diapositivas
  (bolsa de palabras, sin las ecuaciones ni las notas sobre el original): las
  diferencias son solo de marcado (títulos de diapositiva agregados, numerales
  de listas, subíndices escritos con `<sub>`, texto que forma parte del objeto
  de ecuación y se transcribe dentro de la fórmula). No falta ninguna palabra
  del original.
- Se recalcularon los resultados numéricos de las presentaciones: el
  determinante −34 de la diapositiva 6 de DETERMINANTES_1, la factorización de
  la diapositiva 9 y el ejemplo de la matriz adjunta de DETERMINANTES_2.
- Cada nota termina con «Notas sobre el original», que lista las erratas y
  particularidades conservadas sin corregir (acentos sueltos en los axiomas,
  numeración distinta de la del apunte, etc.).

### Pérdidas y pendientes

- Las actividades de las diapositivas 5, 8, 12 y 23 de DETERMINANTES_2 se
  transcriben sin resolver.
- Las dos figuras de Sarrus no tienen origen citado; se publican como parte de
  la presentación (ver las decisiones pendientes de la cola).
- La fidelidad de las ecuaciones se apoya en la decodificación MTEF y en una
  lectura con visión sin revisión humana.
