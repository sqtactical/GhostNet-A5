# GhostNet 1.5 — A5 edition (English & Spanish)

*[Versión en castellano más abajo](#en-castellano).*

This is an **unofficial re-edition** of **GhostNet v1.5 — Stopgap Comms Solutions**, the
guide written and published by **S2 Underground**:
**<https://github.com/s2underground/GhostNet>**.

All the content and ideas are S2 Underground’s. This repository only re-lays the guide
out for **A5 paper** (148 × 210 mm) and adds a **Spanish translation**. It is not
affiliated with or endorsed by S2 Underground. For the latest version, always check the
original repository; if anything here differs from it, the original prevails.

A5 adaptation and Spanish translation by [@sqtactical](https://github.com/sqtactical).

## Download

Ready-to-print PDFs are in [`pdf/`](pdf/):

| | Cover: original | Cover: woodland | Cover: desert | Cover: multicam | Booklet (A4) |
|---|---|---|---|---|---|
| **English** | [GhostNet_EN_original.pdf](pdf/GhostNet_EN_original.pdf) | [GhostNet_EN_woodland.pdf](pdf/GhostNet_EN_woodland.pdf) | [GhostNet_EN_desert.pdf](pdf/GhostNet_EN_desert.pdf) | [GhostNet_EN_multicam.pdf](pdf/GhostNet_EN_multicam.pdf) | [GhostNet_EN_booklet.pdf](pdf/GhostNet_EN_booklet.pdf) |
| **Castellano** | [GhostNet_original.pdf](pdf/GhostNet_original.pdf) | [GhostNet_boscoso.pdf](pdf/GhostNet_boscoso.pdf) | [GhostNet_desierto.pdf](pdf/GhostNet_desierto.pdf) | [GhostNet_multicam.pdf](pdf/GhostNet_multicam.pdf) | [GhostNet_cuadernillo.pdf](pdf/GhostNet_cuadernillo.pdf) |

The booklet files put two A5 pages on each side of an A4 sheet: print double-sided,
flipping on the short edge, fold in half and staple.

## What changed from the original

The text, frequencies, schedules, tables and procedures are those of GhostNet v1.5.
Changes are limited to format and presentation:

- **Page size:** from 4 × 6 in to A5. Every page was re-laid out by hand in LaTeX to keep
  the original look (cut frame, titles, colour boxes, tables). On a few pages the text is
  slightly smaller so that each original page still fits on one A5 page.
- **Fonts:** the original fonts are commercial, so the PDFs use free look-alikes
  (see *Fonts* below).
- **Covers:** the original camouflage, plus three new variants: woodland, desert and
  multicam-style (our own drawing, not the commercial pattern).
- **Printing instructions** (page 2) adapted to A5 and to the booklet files.
- **Blank notes pages** added at the end so the page count is a multiple of 4 for
  booklet printing.
- **Editor’s note** with the meaning of the military acronyms on the EMCON pages
  (ES, EA, IDF, PED, PACE, NVIS, LPD…).
- **Small fix:** the blank UHF template now reads “ENCRYPTED UHF” (the original template
  repeats “ENCRYPTED VHF”).

The Spanish edition also adds:

- A full **translation into Spanish** (Spain), with decimal commas in frequencies.
- **Translator’s notes** (*N. del T.*) where the original is US-specific: e.g. IARU
  Region 1 band plan, Meshtastic EU_868 region, no NOAA weather radio in Europe, and the
  Spanish equivalents of US emergency planning documents. US frequencies and rules are
  kept as in the original.

## Source and building

The LaTeX source is included so anyone can fix, update or adapt it:

| File | What it is |
|---|---|
| `GhostNet_EN_original.tex`, `_woodland`, `_desert`, `_multicam` | English edition, four covers |
| `GhostNet_original.tex`, `_boscoso`, `_desierto`, `_multicam` | Spanish edition, four covers |
| `GhostNet_EN_booklet.tex`, `GhostNet_cuadernillo.tex` | A4 booklet imposition |
| `ghostnet_estilo.tex` | Shared style: frame, fonts, colours, boxes, covers, language |
| `sections_en/`, `secciones/` | The text (original pages 2–50) |
| `img/`, `portadas/` | Images from the original and the cover camouflages |

Compile the edition files with **XeLaTeX** (in Overleaf: *Menu → Compiler → XeLaTeX*).
Compile the booklets with **pdfLaTeX** once the A5 PDF is in the same folder.

### Fonts

| Original (commercial, not included) | Used here (free, in TeX Live and Overleaf) |
|---|---|
| Bahnschrift SemiCondensed | IBM Plex Sans Condensed |
| Minion Pro small caps | EB Garamond small caps |
| Impact | Roboto Condensed Bold |
| Consolas | Inconsolata |

If you own the original fonts, put them in a `fuentes/` folder (`Bahnschrift-*.ttf`,
`MinionPro-Regular.otf`, `Impact.ttf`, `Consolas*.ttf`) and they are used automatically.
Never commit that folder.

## Licence

GhostNet © 2024 by S2 Underground, licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). This re-edition and
translation are adaptations of that work and are shared under the same licence
(see [`LICENSE`](LICENSE)): non-commercial use only, with attribution, and derivatives
under the same terms.

The **LaTeX code** written for this edition (style, macros, templates and build files) is
licensed under the [GNU AGPL v3.0](LICENSE-CODE). This does not change the licence of the
text, images and PDFs, which stay under CC BY-NC-SA 4.0, including the text inside the
`.tex` files.

---

## En castellano

Esto es una **reedición no oficial** de **GhostNet v1.5 — Stopgap Comms Solutions**
(«Soluciones de comunicación provisionales»), la guía escrita y publicada por
**S2 Underground**: **<https://github.com/s2underground/GhostNet>**.

Todo el contenido y las ideas son de S2 Underground. Este repositorio solo vuelve a
maquetar la guía en **formato A5** (148 × 210 mm) y añade una **traducción al
castellano**. No tiene relación con S2 Underground ni cuenta con su respaldo. Para la
versión más reciente, consulta siempre el repositorio original; si algo de aquí no
coincide, prevalece el original.

Adaptación a A5 y traducción por [@sqtactical](https://github.com/sqtactical).

### Descarga

Los PDF listos para imprimir están en [`pdf/`](pdf/) (tabla de arriba): cuatro portadas
(camuflaje original, boscoso, desierto y multicam) y un cuadernillo en A4 por idioma. El
cuadernillo pone dos páginas A5 por cara de un A4: imprime a doble cara volteando por el
borde corto, dobla por la mitad y grapa.

### Qué ha cambiado respecto al original

El texto, las frecuencias, los horarios, las tablas y los procedimientos son los de
GhostNet v1.5. Los cambios son solo de formato y presentación:

- **Tamaño:** de 4 × 6 pulgadas a A5, maquetado a mano en LaTeX imitando el original
  (marco de corte, títulos, cajas de colores, tablas). En alguna página el texto es algo
  más pequeño para que cada página original quepa en una A5.
- **Fuentes:** las originales son comerciales; los PDF usan equivalentes libres.
- **Portadas:** el camuflaje original y tres variantes nuevas: boscoso, desierto y
  estilo multicam (dibujo propio, no el patrón comercial).
- **Instrucciones de impresión** (página 2) adaptadas a A5 y al cuadernillo.
- **Páginas de notas** al final para que el total sea múltiplo de 4.
- **Nota del editor/traductor** con el significado de las siglas militares de las
  páginas EMCON (ES, EA, IDF, PED, PACE, NVIS, LPD…).
- **Corrección menor:** la plantilla UHF en blanco dice «UHF CIFRADO» / «ENCRYPTED UHF»
  (en el original repite «VHF»).

La edición en castellano añade además:

- **Traducción completa al castellano** de España, con coma decimal en las frecuencias.
- **Notas del traductor** (*N. del T.*) donde el original es específico de EE. UU.: plan
  de bandas de la IARU Región 1, región EU_868 de Meshtastic, ausencia de radio
  meteorológica NOAA en Europa, equivalentes españoles de los planes de emergencia, etc.
  Las frecuencias y normas de EE. UU. se mantienen como en el original.

### Compilar

`GhostNet_original.tex` (o `_boscoso`, `_desierto`, `_multicam`) con **XeLaTeX**; el cuadernillo con
**pdfLaTeX** cuando el PDF A5 ya está en la misma carpeta. Por defecto se usan fuentes
libres; si tienes las originales, ponlas en `fuentes/` y se usarán solas (no subas esa
carpeta).

### Licencia

GhostNet © 2024 S2 Underground, con licencia
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Esta reedición y
traducción son adaptaciones de esa obra y se comparten con la misma licencia: uso no
comercial, con atribución y con las obras derivadas bajo las mismas condiciones.

El **código LaTeX** escrito para esta edición (estilo, macros, plantillas y archivos de
compilación) tiene licencia [GNU AGPL v3.0](LICENSE-CODE). Esto no cambia la licencia de los
textos, imágenes y PDF, que siguen con CC BY-NC-SA 4.0, también el texto que hay dentro de
los `.tex`.
