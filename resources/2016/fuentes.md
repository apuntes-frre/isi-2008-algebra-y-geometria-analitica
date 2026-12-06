# Fuentes 2016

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

Este año reúne un original del lote AGA-a (modelo de examen). El año sale del
texto impreso («EXAMEN FINAL MARZO 2016») y del nombre del archivo (2016-03-02
10.51.20).

| Original | SHA-256 | Extensión | Destino |
| -- | -- | -- | -- |
| `2016-03-02 10.51.20.jpg` | `039fb3d27aae64a2b73a3e7f7e589d941d53aa65639feb326e67915d56c204b0` | 2131279 bytes, JPEG de 2121 × 3771 px | [examen final integrador de marzo de 2016](../../notes/2016/practica/examen-final-integrador-2016-03.md) |

Autoría: el enunciado es una hoja impresa de la cátedra («U.T.N. F.R.R – ALGEBRA
Y GEOMETRIA ANALITICA») que no imprime autores; el fotógrafo no consta. En la
foto están tapados con tinta el apellido y nombre, la carrera y el legajo, y
junto al nombre y al legajo asoman restos de escritura azul a mano; nada de eso
se transcribe ni se publica, y la foto tampoco. Solo se transcribe la palabra
«Integrador», escrita a mano en azul junto a «EXAMEN FINAL MARZO 2016». Los
metadatos EXIF (modelo de teléfono, fecha y hora) no se publican salvo la fecha
y hora del nombre del archivo.

## Examen final integrador de marzo de 2016

### Herramientas

- Lectura de la foto completa, de recortes del encabezado y de cada grupo de
  ejercicios y de los márgenes ampliados (Pillow 13.0.0), hecha por un modelo
  con visión; sin revisión humana.

### Comprobaciones

- Seis ejercicios (1 a 6); tres llevan incisos (3: a y b; 4: a, b y c; 6: a y
  b). Cada fórmula se comparó con el recorte ampliado: las matrices del
  ejercicio 1, los datos del ejercicio 3, los vectores del ejercicio 4, las
  rectas con parámetro `k` del ejercicio 5 y las ecuaciones del ejercicio 6. Sin
  figuras.

### Pérdidas y pendientes

- El superíndice de «R³» del ejercicio 2 y los de «R²» del ejercicio 3 están
  borrosos en la foto; se leyeron por el contexto (vectores de tres componentes,
  función de R² en R²).
- A la izquierda de cada número de ejercicio hay una marca manuscrita tenue a
  lápiz, de lectura dudosa (15, 20, 20, 15, 15 y 15, con suma 100); no se
  transcribe como parte del enunciado y queda anotada en la nota.
- Los campos tapados con tinta (apellido y nombre, carrera y legajo) figuran en
  la nota como `[tapado en la foto]`.
