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

Este año reúne dos originales del lote AGA-a (programa de la cátedra). El año
sale del texto: la planificación dice «Ciclo Lectivo: 2014» y el cronograma,
«CRONOGRAMA DE CLASES 2014».

| Original | SHA-256 | Extensión | Destino |
| -- | -- | -- | -- |
| `Planificacion_Alg_y_G_A_2014_2_1_.docx` | `e157ef44962dbd869291565ce4c12becd1ed0276b95e4758d3d61fc24daf5645` | 40733 bytes, 13 páginas según Word y LibreOffice | [planificación de la cátedra](../../notes/2014/teoria/planificacion-de-la-catedra.md) |
| `Cronograma_alg_y_g.a._2014_2_.docx` | `c994ca48c733c4ffe4fcf8581a3a78b1cfc24f2f5eee6d062dcc8e2b1767f549` | 13738 bytes, 2 páginas según Word y LibreOffice | [cronograma de clases](../../notes/2014/teoria/cronograma-de-clases.md) |

Autoría: ninguno de los dos documentos imprime un autor. La planificación nombra
al director del área y al equipo docente (profesores y auxiliares, con sus
horarios) y esos nombres se publican como constan; ver las decisiones pendientes
de la cola. Los metadatos de los DOCX traen nombres de usuario de Windows y
fechas de creación (2014-03-06); no se publican los nombres.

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
