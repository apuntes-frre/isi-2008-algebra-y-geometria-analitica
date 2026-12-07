# Fuentes 2005

## Origen e inventario

Carpeta canónica en OneDrive:
`Facultad/Materias Homogeneas/Algebra y Geometria Analitica` (mapeo pendiente en
el repo de control: se identificó por el contenido). El inventario completo de
la carpeta está en [inventario-de-fuentes](../common/inventario-de-fuentes.md).
Las copias de trabajo se verificaron por SHA-256 con
`.github/transcription/preflight.py`; los originales no se modificaron.

**Año asignado por metadatos.** Estos tres documentos no imprimen año ni autor.
Se ubicaron en 2005 por sus metadatos: creados entre el 2005-08-16 y el
2005-08-24 y revisados el 2005-09-01. Queda pendiente que el propietario lo
confirme.

| Original | SHA-256 | Extensión | Destino |
| -- | -- | -- | -- |
| `4-Ecuac hoja 7-8.rtf` | `4d13c1ba613fe882e2bde2fcd8295a1c1e10a281787c67cb2383fd6bb6c842f4` | 163077 bytes, 3 páginas según LibreOffice | [ecuaciones con una y dos incógnitas](../../notes/2005/practica/ecuaciones-con-mathcad.md) |
| `5-Sist-ec hoja 9,10,11.rtf` | `970e9d70cd47e450fd338e9f44925801bcc851cd7e52c9582fc21c8896443367` | 207673 bytes, 4 páginas según LibreOffice | [sistemas de ecuaciones con Mathcad](../../notes/2005/practica/sistemas-de-ecuaciones-con-mathcad.md) |
| `7-vect hoja 14,15.rtf` | `6593cda6d8942ba4dc8f564f969b50087aa080d94fdc592b890ebe205ed3b619` | 95538 bytes, 2 páginas según LibreOffice | [vectores con Mathcad](../../notes/2005/practica/vectores-con-mathcad.md) |

Autoría: ningún original imprime un autor. Los metadatos traen nombres de
usuario; no se publican.

## Herramientas y método comunes

- LibreOffice 26.8.0.0.alpha0, con un perfil temporal, para convertir a PDF y
  DOCX; `pdftoppm` y `pdftotext` (Poppler 26.12.0) para revisar las páginas.
- LibreOffice convierte mal los objetos de Equation 3.0: esas fórmulas se
  leyeron de sus vistas previas WMF originales (registros de texto, scripts
  propios y hojas de contacto).
- Lectura visual hecha por el modelo; sin revisión humana.
- Los títulos en mayúsculas del original pasaron a minúscula con mayúscula
  inicial.

## Ecuaciones con una y dos incógnitas en Mathcad

### Comprobaciones

- Revisadas las 3 páginas y cada gráfico de fórmula.
- Comparación de palabras: no falta texto (las potencias escritas como x², z²,
  a³ y b² quedaron dentro de fórmulas).
- 2 figuras, recortadas del render:
  [gráfico de la ecuación cuadrática](ecuaciones-con-mathcad/grafico-ecuacion-cuadratica.png)
  y
  [gráfico de la ecuación exponencial](ecuaciones-con-mathcad/grafico-ecuacion-exponencial.png).
  Los rótulos de sus ejes solo están en la imagen.

### Pérdidas y pendientes

- Sin pérdidas de texto ni de fórmulas.

## Sistemas de ecuaciones con Mathcad

### Comprobaciones

- Revisadas las 4 páginas.
- Cada gráfico con cifras corresponde a una fórmula de la nota.
- Comparación de palabras: no falta texto.

### Pérdidas y pendientes

- Se omitió un objeto de Equation 3.0 vacío.
- Las inconsistencias del original están en la sección «Notas sobre el
  original».

## Vectores con Mathcad

### Comprobaciones

- Revisadas las 2 páginas.
- Cada gráfico con cifras corresponde a una fórmula de la nota.
- Comparación de palabras: no falta texto (x<sub>n</sub> y x<sub>i</sub>
  quedaron con subíndice).

### Pérdidas y pendientes

- Sin pérdidas de texto ni de fórmulas.
