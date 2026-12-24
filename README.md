<div align="center">

<img src="img/readme/banner.jpg" alt="GhostNet version 1.5, by S2 Underground. A5 edition in English and Spanish. Unofficial re-edition by @sqtactical." width="100%">

# GhostNet 1.5 — A5 edition

**S2 Underground’s emergency radio guide, ready to print on A5.**<br>
*La guía de radio para emergencias de S2 Underground, lista para imprimir en A5.*

![Version 1.5](https://img.shields.io/badge/GhostNet-v1.5-22A947?style=flat-square)
![52 A5 pages](https://img.shields.io/badge/A5-52_pages-0072B2?style=flat-square)
![English and Spanish](https://img.shields.io/badge/languages-EN_|_ES-F45D04?style=flat-square)
[![Content CC BY-NC-SA 4.0](https://img.shields.io/badge/content-CC_BY--NC--SA_4.0-939598?style=flat-square)](LICENSE)
[![Code AGPL-3.0](https://img.shields.io/badge/code-AGPL--3.0-939598?style=flat-square)](LICENSE-CODE)

### [English](#english) · [Castellano](#castellano)

</div>

> [!IMPORTANT]
> **Unofficial re-edition.** GhostNet is written and published by **S2 Underground**: **<https://github.com/s2underground/GhostNet>**. All the content and ideas are theirs. This project is not affiliated with or endorsed by them. If anything differs, the original prevails.
>
> **Reedición no oficial.** GhostNet es obra de **S2 Underground**; todo el contenido y las ideas son suyos. Este proyecto no tiene relación con ellos ni cuenta con su respaldo. Si algo no coincide, prevalece el original.

---

# English

[**Download**](#download) · [**What’s inside**](#whats-inside) · [**Printing**](#printing) · [**What changed**](#what-changed-from-the-original) · [**Building**](#building) · [**Licence**](#licence)

## Download

The content is the same in all four: **pick your camouflage**.

<table>
  <tr>
    <td align="center" width="25%"><a href="pdf/GhostNet_EN_original.pdf"><img src="img/readme/cover_en_original.jpg" alt="Original cover"></a><br><b><a href="pdf/GhostNet_EN_original.pdf">Original</a></b></td>
    <td align="center" width="25%"><a href="pdf/GhostNet_EN_woodland.pdf"><img src="img/readme/cover_en_woodland.jpg" alt="Woodland cover"></a><br><b><a href="pdf/GhostNet_EN_woodland.pdf">Woodland</a></b></td>
    <td align="center" width="25%"><a href="pdf/GhostNet_EN_desert.pdf"><img src="img/readme/cover_en_desert.jpg" alt="Desert cover"></a><br><b><a href="pdf/GhostNet_EN_desert.pdf">Desert</a></b></td>
    <td align="center" width="25%"><a href="pdf/GhostNet_EN_multicam.pdf"><img src="img/readme/cover_en_multicam.jpg" alt="Multicam-style cover"></a><br><b><a href="pdf/GhostNet_EN_multicam.pdf">Multicam</a></b></td>
  </tr>
</table>

**Printing at home?** Get the **[A4 booklet](pdf/GhostNet_EN_booklet.pdf)** (original cover): print, fold and staple.

## What’s inside

How to stay in touch when phones and the internet are down, using radio.

| Topic | What it covers |
|---|---|
| **The plan** | Home plan, trusted contacts, what GhostNet is and why |
| **The nets** | Weekly schedule, frequencies for North America, Europe and Australia, data bridges between regions |
| **Operating safely** | Best practices, emissions control (EMCON), readiness levels, incident response |
| **The tools** | JS8Call, Ion2G ALE, Winlink, Meshtastic (GhostMesh), receive-only options |
| **Local comms** | VHF/UHF frequencies and when each tool makes sense |
| **In a crisis** | CrisisNet, and STRADCON to decide when to set up the radio |
| **Gear and templates** | Recommended HF equipment and blank pages to fill in |

### A look inside

<table>
  <tr>
    <td align="center" width="50%"><img src="img/readme/page_en_schedule.png" alt="Weekly schedule page"><br><b>When each net is on the air</b></td>
    <td align="center" width="50%"><img src="img/readme/page_en_soi.png" alt="VHF and UHF frequency tables"><br><b>Local frequencies at a glance</b></td>
  </tr>
  <tr>
    <td align="center"><img src="img/readme/page_en_emcon.png" alt="The four emissions control levels"><br><b>Four levels of emissions control</b></td>
    <td align="center"><img src="img/readme/page_en_matrix.png" alt="Table of tools allowed at each EMCON level"><br><b>What you can use at each level</b></td>
  </tr>
  <tr>
    <td align="center"><img src="img/readme/page_en_platforms.png" alt="Overview of JS8Call, Ion2G and Winlink"><br><b>Which platform does what</b></td>
    <td align="center"><img src="img/readme/page_en_homeplan.png" alt="Home plan page to fill in"><br><b>A family plan to fill in</b></td>
  </tr>
</table>

> [!WARNING]
> **Check your local rules before transmitting.** The amateur bands require a licence, and many frequencies and rules in the guide are US-specific. This is not legal advice.

## Printing

| File | Paper | Double-sided, flip on | Then |
|---|---|:---:|---|
| **A5 guide** | 26 A5 sheets | long edge | Laminate or punch, and bind |
| **A4 booklet** | 13 A4 sheets | **short edge** | Fold in half and staple |

Print the A5 guide at actual size.

## What changed from the original

The text, frequencies, schedules, tables and procedures are those of GhostNet v1.5. Only the format and presentation change:

- **Size:** from 4 × 6 in to A5, keeping the original look.
- **Covers:** the original plus woodland, desert and multicam-style (our own drawing, not the commercial pattern).
- **Editor’s note** explaining the military acronyms on the EMCON pages.
- **Spanish translation**, with notes for readers in Europe.

<details>
<summary><b>Full list of changes</b></summary>
<br>

- **Page size:** every page was re-laid out by hand in LaTeX (cut frame, titles, colour boxes, tables). On a few pages the text is slightly smaller so that each original page still fits on one A5 page.
- **Fonts:** the original fonts are commercial, so the PDFs use free look-alikes.
- **Printing instructions** (page 2) adapted to A5 and to the booklet files.
- **Blank notes pages** added at the end so the page count is a multiple of 4 for booklet printing.
- **Editor’s note** with the meaning of ES, EA, IDF, PED, PACE, NVIS, LPD and others.
- **Order:** a few blocks are arranged differently within their page (for example on “Malign Actors” and the STRADCON concept).
- **Errors of the original corrected:**
  - The Winlink handshakes of the Australia net start at **0735Z** (the original says 2035Z, outside its 0730–0800 window).
  - The usual connector is **PL-259** (the original says PL-239).
  - The blank UHF template reads “ENCRYPTED UHF” (the original repeats “ENCRYPTED VHF”).
  - Typos, such as “Xeigu” (Xiegu), “piece of mind”, “assertations” or “CoTs data”.

The Spanish edition also adds:

- A full **translation into Spanish** (Spain), with decimal commas in frequencies.
- **Translator’s notes** (*N. del T.*) where the original is US-specific: e.g. IARU Region 1 band plan, Meshtastic EU_868 region, no NOAA weather radio in Europe, and the Spanish equivalents of US emergency planning documents. US frequencies and rules are kept as in the original.

</details>

## Building

<details>
<summary><b>LaTeX source, files and fonts</b></summary>
<br>

The source is included so anyone can fix, update or adapt it:

| File | What it is |
|---|---|
| `GhostNet_EN_original.tex`, `_woodland`, `_desert`, `_multicam` | English edition, four covers |
| `GhostNet_original.tex`, `_boscoso`, `_desierto`, `_multicam` | Spanish edition, four covers |
| `GhostNet_EN_booklet.tex`, `GhostNet_cuadernillo.tex` | A4 booklet imposition |
| `ghostnet_estilo.tex` | Shared style: frame, fonts, colours, boxes, covers, language |
| `sections_en/`, `secciones/` | The text (original pages 2–50) |
| `img/`, `portadas/` | Images from the original and the cover camouflages |
| `img/readme/` | Images for this page |

Compile the edition files with **XeLaTeX** (in Overleaf: *Menu → Compiler → XeLaTeX*). Compile the booklets with **pdfLaTeX** once the A5 PDF is in the same folder.

| Original font (commercial, not included) | Used here (free, in TeX Live and Overleaf) |
|---|---|
| Bahnschrift SemiCondensed | IBM Plex Sans Condensed |
| Minion Pro small caps | EB Garamond small caps |
| Impact | Roboto Condensed Bold |
| Consolas | Inconsolata |

If you own the original fonts, put them in a `fuentes/` folder (`Bahnschrift-*.ttf`, `MinionPro-Regular.otf`, `Impact.ttf`, `Consolas*.ttf`) and they are used automatically. Never commit that folder.

</details>

## Licence

| | Licence | In short |
|---|---|---|
| **Content:** text, images and PDFs, including the text inside the `.tex` files | [CC BY-NC-SA 4.0](LICENSE) | Share and adapt with attribution, not commercially, under the same licence |
| **LaTeX code** written for this edition: style, macros, templates | [AGPL-3.0](LICENSE-CODE) | Use and modify it, sharing your changes |

GhostNet © 2024 by S2 Underground, licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). This re-edition and translation are adaptations of that work, shared under the same licence.

---

# Castellano

[**Descargar**](#descargar) · [**Qué trae**](#qué-trae) · [**Imprimir**](#imprimir) · [**Qué ha cambiado**](#qué-ha-cambiado) · [**Compilar**](#compilar) · [**Licencia**](#licencia)

## Descargar

El contenido es el mismo en las cuatro: **elige tu camuflaje**.

<table>
  <tr>
    <td align="center" width="25%"><a href="pdf/GhostNet_original.pdf"><img src="img/readme/cover_es_original.jpg" alt="Portada original"></a><br><b><a href="pdf/GhostNet_original.pdf">Original</a></b></td>
    <td align="center" width="25%"><a href="pdf/GhostNet_boscoso.pdf"><img src="img/readme/cover_es_woodland.jpg" alt="Portada boscoso"></a><br><b><a href="pdf/GhostNet_boscoso.pdf">Boscoso</a></b></td>
    <td align="center" width="25%"><a href="pdf/GhostNet_desierto.pdf"><img src="img/readme/cover_es_desert.jpg" alt="Portada desierto"></a><br><b><a href="pdf/GhostNet_desierto.pdf">Desierto</a></b></td>
    <td align="center" width="25%"><a href="pdf/GhostNet_multicam.pdf"><img src="img/readme/cover_es_multicam.jpg" alt="Portada multicam"></a><br><b><a href="pdf/GhostNet_multicam.pdf">Multicam</a></b></td>
  </tr>
</table>

**¿Vas a imprimir en casa?** Descarga el **[cuadernillo A4](pdf/GhostNet_cuadernillo.pdf)** (portada original): imprime, dobla y grapa.

## Qué trae

Cómo seguir en contacto por radio cuando no hay teléfono ni internet.

| Tema | Qué encuentras |
|---|---|
| **El plan** | Plan familiar, contactos de confianza, qué es GhostNet y para qué sirve |
| **Las redes** | Horario semanal, frecuencias para Norteamérica, Europa y Australia, puentes de datos entre regiones |
| **Operar con seguridad** | Buenas prácticas, control de emisiones (EMCON), niveles de alistamiento, respuesta a incidentes |
| **Las herramientas** | JS8Call, Ion2G ALE, Winlink, Meshtastic (GhostMesh), opciones de solo recepción |
| **Comunicación local** | Frecuencias VHF/UHF y cuándo conviene cada herramienta |
| **En una crisis** | CrisisNet, y STRADCON para decidir cuándo montar la radio |
| **Equipo y plantillas** | Equipo de HF recomendado y páginas en blanco para rellenar |

### Un vistazo por dentro

<table>
  <tr>
    <td align="center" width="50%"><img src="img/readme/page_es_schedule.png" alt="Página con el horario semanal"><br><b>Cuándo emite cada red</b></td>
    <td align="center" width="50%"><img src="img/readme/page_es_europe.png" alt="Horas y frecuencias de la red GhostNet Europa"><br><b>La red europea, hora a hora</b></td>
  </tr>
  <tr>
    <td align="center"><img src="img/readme/page_es_emcon.png" alt="Los cuatro niveles de control de emisiones"><br><b>Cuatro niveles de emisiones</b></td>
    <td align="center"><img src="img/readme/page_es_matrix.png" alt="Tabla de herramientas permitidas en cada nivel EMCON"><br><b>Qué puedes usar en cada nivel</b></td>
  </tr>
  <tr>
    <td align="center"><img src="img/readme/page_es_platforms.png" alt="Resumen de JS8Call, Ion2G y Winlink"><br><b>Para qué sirve cada plataforma</b></td>
    <td align="center"><img src="img/readme/page_es_homeplan.png" alt="Plan familiar para rellenar"><br><b>Un plan familiar para rellenar</b></td>
  </tr>
</table>

> [!WARNING]
> **Consulta la normativa de tu país antes de transmitir.** Las bandas de radioaficionado exigen licencia, y muchas frecuencias y normas de la guía son las de EE. UU. Esto no es asesoramiento legal.

## Imprimir

| Archivo | Papel | A doble cara, voltear por el borde | Después |
|---|---|:---:|---|
| **Guía A5** | 26 hojas A5 | largo | Plastifica o perfora, y encuaderna |
| **Cuadernillo A4** | 13 hojas A4 | **corto** | Dobla por la mitad y grapa |

Imprime la guía A5 a tamaño real.

## Qué ha cambiado

El texto, las frecuencias, los horarios, las tablas y los procedimientos son los de GhostNet v1.5. Solo cambian el formato y la presentación:

- **Tamaño:** de 4 × 6 pulgadas a A5, con el aspecto del original.
- **Portadas:** la original y tres nuevas: boscoso, desierto y estilo multicam (dibujo propio, no el patrón comercial).
- **Traducción completa al castellano** de España, con coma decimal en las frecuencias.
- **Notas del traductor** donde el original es específico de EE. UU.

<details>
<summary><b>Lista completa de cambios</b></summary>
<br>

- **Tamaño:** maquetado a mano en LaTeX imitando el original (marco de corte, títulos, cajas de colores, tablas). En alguna página el texto es algo más pequeño para que cada página original quepa en una A5.
- **Fuentes:** las originales son comerciales; los PDF usan equivalentes libres.
- **Instrucciones de impresión** (página 2) adaptadas a A5 y al cuadernillo.
- **Páginas de notas** al final para que el total sea múltiplo de 4.
- **Nota del editor/traductor** con el significado de las siglas militares de las páginas EMCON (ES, EA, IDF, PED, PACE, NVIS, LPD…).
- **Orden:** algunos bloques están colocados de otra forma dentro de su página (por ejemplo, en «Actores malintencionados» y el concepto STRADCON).
- **Errores del original corregidos:**
  - Los *handshakes* de Winlink de la red de Australia empiezan a las **0735Z** (el original dice 2035Z, fuera de su ventana de 0730–0800).
  - El conector habitual es el **PL-259** (el original dice PL-239).
  - La plantilla UHF en blanco dice «UHF CIFRADO» / «ENCRYPTED UHF» (en el original repite «VHF»).
  - Erratas, como «Xeigu» (Xiegu).
- **Notas del traductor** (*N. del T.*): plan de bandas de la IARU Región 1, región EU_868 de Meshtastic, ausencia de radio meteorológica NOAA en Europa, equivalentes españoles de los planes de emergencia, etc. Las frecuencias y normas de EE. UU. se mantienen como en el original.

</details>

## Compilar

<details>
<summary><b>Para quien quiera tocar el código LaTeX</b></summary>
<br>

`GhostNet_original.tex` (o `_boscoso`, `_desierto`, `_multicam`) con **XeLaTeX**; el cuadernillo con **pdfLaTeX** cuando el PDF A5 ya está en la misma carpeta. Los archivos y las fuentes se explican en [*Building*](#building).

Por defecto se usan fuentes libres; si tienes las originales, ponlas en `fuentes/` y se usarán solas. No subas esa carpeta.

</details>

## Licencia

| | Licencia | En corto |
|---|---|---|
| **Contenido:** textos, imágenes y PDF, también el texto de los `.tex` | [CC BY-NC-SA 4.0](LICENSE) | Compártelo y adáptalo citando la fuente, sin venderlo y con la misma licencia |
| **Código LaTeX** escrito para esta edición: estilo, macros y plantillas | [AGPL-3.0](LICENSE-CODE) | Úsalo y modifícalo compartiendo tus cambios |

GhostNet © 2024 S2 Underground, con licencia [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Esta reedición y su traducción son adaptaciones de esa obra y se comparten con la misma licencia.

<div align="center">
<br>

A5 adaptation and Spanish translation by · Adaptación a A5 y traducción por [**@sqtactical**](https://github.com/sqtactical)<br>
[More radio projects · Más proyectos de radio](https://sqtactical.github.io/)

</div>
