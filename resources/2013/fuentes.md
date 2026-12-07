# Fuentes 2013

## Origen e inventario

Carpeta canónica en OneDrive:
`Facultad/Materias Homogeneas/Algebra y Geometria Analitica` (mapeo pendiente en
el repo de control: se identificó por el contenido). El inventario completo de
la carpeta está en [inventario-de-fuentes](../common/inventario-de-fuentes.md).
Las copias de trabajo se verificaron por SHA-256 con
`.github/transcription/preflight.py`; los originales no se modificaron. El año
de esta carpeta es el que imprime el pie de página de los tres documentos: «Ing.
Mattei – V 2013 - Mathcad 14».

Los tres originales son guías del lote AGA-b (taller de informática con
Mathcad).

| Original | SHA-256 | Extensión | Destino |
| -- | -- | -- | -- |
| `1-Mat-Hoja1,2,3.rtf` | `c4f371cfaf11bcc83c63390906f9de4b121c0e57f50a5c2f433e35f9d5f4bd5b` | 517128 bytes, 4 páginas según LibreOffice | [matrices y determinantes con Mathcad](../../notes/2013/practica/matrices-y-determinantes-con-mathcad.md) |
| `2-Mat_hoja_3_4_5_6.rtf` | `a0ee34078b38c3da328c10b55f55ff8d96da68306aac475ebfeedfd315c22041` | 194160 bytes, 3 páginas según LibreOffice | [submatrices, determinante y rango](../../notes/2013/practica/submatrices-determinante-y-rango-con-mathcad.md) |
| `4-Sist_Ecuacion_Hoja_1_2_3_.doc` | `822e25638eb22dde50c5e20b0beb79019ee48c5c99cf2ad88ecd5c154aaea2ce` | 188416 bytes, 3 páginas según LibreOffice | [sistemas de ecuaciones con Mathcad](../../notes/2013/practica/sistemas-de-ecuaciones-con-mathcad.md) |

Autoría: el pie de los tres documentos dice «Ing. Mattei» y se publica como
consta. Los metadatos traen además nombres de usuario; no se publican. Fechas de
revisión según los metadatos: 2013-03-08, 2013-03-13 y 2013-04-19,
respectivamente.

## Herramientas y método comunes

- LibreOffice 26.8.0.0.alpha0, con un perfil temporal, para convertir a PDF y
  DOCX; `pdftoppm` y `pdftotext` (Poppler 26.12.0) para revisar las páginas.
- LibreOffice convierte mal los objetos de Equation 3.0 y superpone los cuadros
  flotantes. Por eso las fórmulas se leyeron de los gráficos incrustados
  originales (vistas previas WMF, con sus registros de texto, mediante scripts
  propios y hojas de contacto) y el orden de lectura se reconstruyó con las
  posiciones guardadas en el RTF o el DOC.
- Lectura visual hecha por el modelo; sin revisión humana.
- Los títulos en mayúsculas del original pasaron a minúscula con mayúscula
  inicial. Los subrayados que Mathcad pone en nombres y variables no se
  reproducen.

## Matrices y determinantes con Mathcad

### Comprobaciones

- Revisadas las 4 páginas.
- Las 268 cifras de los gráficos de fórmulas coinciden, dígito por dígito en
  total, con las de las fórmulas de la nota.
- Comparación de palabras con el texto del RTF: las diferencias son el pie de
  página (citado en la nota), «también» (dentro de una fórmula) y
  «X<sup>y</sup>» (con superíndice).
- 1 figura: barra de herramientas y paletas de Mathcad, recortada del render a
  [barra-de-herramientas-y-paletas](matrices-y-determinantes-con-mathcad/barra-de-herramientas-y-paletas.png).

### Pérdidas y pendientes

- Sin pérdidas de texto ni de fórmulas. Las inconsistencias del original están
  en la sección «Notas sobre el original».

## Submatrices, determinante y rango con Mathcad

### Comprobaciones

- Revisadas las 3 páginas.
- Las 297 cifras de los gráficos de fórmulas están en la nota; las 9 restantes
  de la nota son los valores de |F|, |G| y |H|, escritos como texto en el
  original.
- Comparación de palabras: no falta texto (solo el código de campo del número de
  página).

### Pérdidas y pendientes

- Se omitieron un objeto de Equation 3.0 vacío y un párrafo que solo contiene un
  punto.

## Sistemas de ecuaciones con Mathcad

### Comprobaciones

- Revisadas las 3 páginas.
- Cada gráfico con cifras corresponde a una fórmula de la nota; los dos sistemas
  entre llaves están escritos como texto en el original.
- Comparación de palabras: no falta texto («Matriz coeficientes» y «Matriz
  ampliada» quedaron dentro de una fórmula).

### Pérdidas y pendientes

- El primer objeto de Mathcad «resolver» tiene la vista previa en blanco y no se
  pudo leer su contenido incrustado. La nota lo marca en su lugar.
