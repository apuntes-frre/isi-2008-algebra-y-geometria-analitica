# Fuentes 2007

## Origen e inventario

Carpeta canónica en OneDrive:
`Facultad/Materias Homogeneas/Algebra y Geometria Analitica` (mapeo pendiente en
el repo de control: se identificó por el contenido). El inventario completo de
la carpeta está en [inventario-de-fuentes](../common/inventario-de-fuentes.md).
La copia de trabajo se verificó por SHA-256 con
`.github/transcription/preflight.py`; el original no se modificó. El año de esta
carpeta es el que imprime el pie de página: «Ing. Mattei – V 2007 - Mathcad 14».

| Original | SHA-256 | Extensión | Destino |
| -- | -- | -- | -- |
| `2-matriz hoja 3,4,5.rtf` | `59c4a3096fe48c7258e930d43ef28e2e7412a6bb287f0709bdf2febd536743b6` | 275355 bytes, 4 páginas según LibreOffice | [generación de matrices y rango](../../notes/2007/practica/generacion-de-matrices-y-rango-con-mathcad.md) |

Autoría: el pie dice «Ing. Mattei» y se publica como consta. Los metadatos traen
además nombres de usuario; no se publican. Creado y revisado el 2007-10-12 según
los metadatos.

## Generación de matrices y rango con Mathcad

### Herramientas

- LibreOffice 26.8.0.0.alpha0, con un perfil temporal, para convertir a PDF y
  DOCX; `pdftoppm` y `pdftotext` (Poppler 26.12.0) para revisar las páginas.
- LibreOffice superpone los cuadros flotantes: el texto y las fórmulas se
  leyeron de los gráficos WMF originales (registros de texto, scripts propios y
  hojas de contacto) y el orden, de las posiciones y saltos de página del RTF.
- Lectura visual hecha por el modelo; sin revisión humana.
- Los títulos en mayúsculas del original pasaron a minúscula con mayúscula
  inicial.

### Comprobaciones

- Revisadas las 4 páginas.
- Las 966 cifras de los gráficos están en la nota; las 4 restantes de la nota
  son los ceros de |F|, |H|, |M| y |N|, escritos como texto en el original.
- La matriz G (18 × 15, 270 valores) se reconstruyó con las posiciones del texto
  del gráfico y se comprobó por programa contra su ley e·(d−1): sin diferencias.
- Comparación de palabras: no falta texto («X<sub>n</sub>» quedó con subíndice).

### Pérdidas y pendientes

- No se reproducen los subrayados ondulados verdes de Mathcad.
- Sin pérdidas de texto ni de fórmulas.
