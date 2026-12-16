# Butter Party Visual Grammar

**ES · EN** | v1.1.0 | Reference-guided image generation skill

Una gramática visual para crear nuevas escenas a partir de una estética específica, sin copiar el contenido original. / A visual grammar for creating new scenes in a particular aesthetic without copying the original content.

## Galería de referencia / Reference gallery

| Barco aprobado / Approved boat | Pabellón II, UBA — candidato / candidate |
|---|---|
| ![Approved boat](references/images/01-boat.png) | ![UBA pavilion](references/images/02-pavilion-uba.png) |
| **Isla / Island — candidato / candidate** | **CTD / rosette — candidato / candidate** |
| ![Island crop](references/images/03-island.png) | ![CTD crop](references/images/04-ctd-rosette.png) |

Los dos últimos son recortes de láminas generadas; no son generaciones independientes ni ejemplos aprobados. / The last two are crops from generated sheets, not independent generations or approved examples.

## Manual gráfico / Graphic design manual

En la versión 1.1.0, las dos láminas exploratorias que el usuario valoró como páginas de un libro de diseño gráfico pasan a ser evidencia metodológica: muestran cómo se separan y recombinan trazo, color, motivos y composición. / In v1.1.0, the two exploratory boards praised by the user as graphic-design handbook pages become methodological evidence: they show how stroke, color, motifs and composition are separated and recombined.

[**Abrir el manual / Open the design manual**](references/DESIGN-MANUAL.md)

![Trazo / Linework](references/design-atlas/01-linework.svg)

![Color autónomo / Autonomous color](references/design-atlas/02-color.svg)

![Motivos y composición / Motifs and composition](references/design-atlas/03-composition.svg)

Estos SVG son diagramas didácticos originales, no muestras exactas de tinta ni plantillas de dibujo. / These original SVGs are teaching diagrams, not exact ink samples or drawing templates.

**Láminas raster / Raster boards:** [índice y procedencia / index and provenance](references/design-boards/README.md). Los cuatro recortes conservan el contenido visual de las láminas sin el panel de la portada. Se incorporan al directorio `references/design-boards/` mediante la carga de los archivos WebP; si no están disponibles, el manual y el atlas ya funcionan. / Four crops retain the visual content of the boards without the cover panel. Add the WebP files to `references/design-boards/`; if unavailable, the manual and atlas already work.

**Jerarquía / Hierarchy:** portada (origen) → barco aprobado (calibración) → láminas (descomposición pedagógica) → otros ejemplos (transferencia). / Cover (origin) → approved boat (calibration) → boards (pedagogical decomposition) → other examples (transfer). La geometría del objeto nuevo se obtiene de una referencia independiente si es necesaria. / Use an independent geometry reference when necessary.

## Español

### Qué es
Un skill para agentes multimodales que transforma la gramática gráfica de la portada de *Butter Party* (1981) de Bread & Butter en nuevas ilustraciones. Nació de un intercambio en el que las referencias a estilos retro y otros artistas no lograron la semejanza buscada, pero una ilustración de un pequeño barco sí fue aprobada explícitamente. La portada y el barco son los anclajes principales; los demás ejemplos exploran la transferencia a otros motivos.

La fórmula combina **línea fina y gestual + síntesis de formas + manchas cromáticas autónomas + mucho aire + elegancia espontánea**. No es un preset de city pop, un filtro de acuarela ni una solicitud para copiar la portada. El método conserva lo esencial del motivo nuevo y transforma el modo de dibujarlo.

### Instalación y uso
1. Descarga o clona el repositorio. Conserva juntos `SKILL.md` y `references/` en la carpeta `butter-party-visual-grammar`.
2. En un agente con soporte para Agent Skills, copia la carpeta al directorio de skills que use ese agente. En otros chats multimodales, adjunta `SKILL.md`, los documentos de referencia y las dos imágenes principales; no presupongas que un agente puede leer una carpeta o generar imágenes automáticamente.
3. Adjunta la portada que tengas autorización para usar (A), y `references/images/01-boat.png` (B). El paquete personal puede contener A en `references/private/`; la distribución pública no la incluye. Consulta las fuentes más abajo.
4. Lee el manual gráfico y selecciona las operaciones de trazo y color pertinentes; consulta las láminas disponibles como apoyo. Pide una nueva escena y, si corresponde, aporta una referencia de la geometría real. El agente debe leer las imágenes, construir el prompt, generar una escena independiente y auditarla si tiene acceso visual al resultado.

Ejemplo: «Usa butter-party-visual-grammar. A es la portada, B es el barco aprobado. Crea una ilustración independiente de una boya oceanográfica, conservando el lenguaje de línea, manchas cromáticas y espacio negativo. No copies la composición ni hagas una infografía».

### Contenido y límites
- `SKILL.md`: activación y flujo operativo.
- `references/DESIGN-MANUAL.md`: manual de diseño con operaciones visuales, jerarquía de evidencia y modos de salida.
- `references/design-atlas/`: tres SVG didácticos; `references/design-boards/`: índice de recortes raster.
- `references/VISUAL-GRAMMAR.md`: análisis de la línea, color, forma, atmósfera y antiejemplos.
- `references/PROMPTS.md`: prompts reconstruidos en español e inglés y correcciones específicas.
- `references/WORKFLOW.md`: recetas por tema, auditoría 0–12 y escenarios de evaluación.
- `references/PROVENANCE.md`: fuentes, procedencia y estado de aprobación.
- `references/images/`: cuatro imágenes generadas, una aprobada y tres candidatas.

Requiere un agente capaz de inspeccionar imágenes y, para producirlas, un generador compatible. No es un modelo entrenado ni garantiza resultados idénticos. No se dispone del prompt interno exacto que originó el barco; la receta se reconstruye a partir de la evidencia visual y de la aprobación del usuario. Los candidatos nuevos aún requieren revisión humana. No es una herramienta de dibujo técnico.

## English

### What it is
A multimodal agent skill translating the graphic grammar of Bread & Butter's 1981 *Butter Party* cover into new illustrations. It emerged from a conversation where generic retro references and other artists failed to match the intended aesthetic, whereas a newly generated small boat received explicit user approval. The cover and boat are the primary anchors; the other examples explore transfer to new subjects.

The formula combines **fine gestural lines + economical shapes + autonomous color patches + generous negative space + spontaneous elegance**. It is not a city-pop preset, a watercolor filter or an instruction to copy the album art. It preserves the new subject's identity while transforming how it is drawn.

### Installation and usage
1. Download or clone the repository. Keep `SKILL.md` and `references/` together inside the `butter-party-visual-grammar` folder.
2. For agents supporting Agent Skills, place the folder in the agent's configured skills directory. For other multimodal chats, attach `SKILL.md`, the reference documents and the two main images; do not assume folder or image-generation support.
3. Attach a cover image you are authorized to use (A) and `references/images/01-boat.png` (B). The personal package may contain A under `references/private/`; the public distribution excludes it. See sources below.
4. Read the design manual and select relevant stroke and color operations; consult available boards as supporting evidence. Request a new scene and supply a subject geometry reference when needed. The agent should inspect the references, build a prompt, generate a standalone scene and audit the output when visual access is available.

Example: “Use butter-party-visual-grammar. A is the cover, B is the approved boat. Create a standalone illustration of an oceanographic buoy, preserving the linework, color patches and negative space. Do not copy the original composition or produce an infographic.”

### Contents and limitations
- `SKILL.md`: activation and operational workflow.
- `references/DESIGN-MANUAL.md`: graphic design manual with visual operations, evidence hierarchy and output modes.
- `references/design-atlas/`: three teaching SVGs; `references/design-boards/`: raster crop index.
- `references/VISUAL-GRAMMAR.md`: line, color, form, mood and negative criteria.
- `references/PROMPTS.md`: reconstructed English and Spanish prompts and targeted revisions.
- `references/WORKFLOW.md`: subject recipes, 0–12 qualitative rubric and evaluation scenarios.
- `references/PROVENANCE.md`: sources, provenance and approval status.
- `references/images/`: four AI-generated images, one approved and three candidates.

Requires an agent able to inspect images and, for image output, a compatible generator. This is not a trained model and cannot guarantee identical outputs. The exact hidden prompt behind the original boat is unavailable; the recipe is reconstructed from visual evidence and user feedback. New candidates still need human review. Not a technical drawing tool.

## Inspiración, créditos y derechos / Inspiration, credits and rights

**Bread & Butter — *Butter Party* / *Bread & Butter Party***. ALFA, 21 November 1981, ALR-25003. Special acknowledgment to the original cover as the essential visual source. The illustrator's identity has not been verified. This independent skill is not affiliated with or endorsed by the band or label.

- [ALFA MUSIC — official release](https://www.alfamusic.co.jp/releases/bread-butter%E3%80%80butter-party/)
- [Bread & Butter — official discography](https://bread-n-butter.jp/discography/)
- [Original pressing and cover reference](https://lightnup-records.com/products/bread-butter-bread-butter-party-original-press)
- [Detailed provenance / Procedencia detallada](references/PROVENANCE.md)

ES: Las imágenes nuevas fueron generadas mediante el modelo de imágenes de ChatGPT. La portada original no es parte del material publicable ni queda licenciada por el skill. No se ha elegido una licencia de redistribución para el repositorio en nombre de su propietario.

EN: The new images were generated with ChatGPT's image model. The original cover is not part of the publication-ready materials and is not licensed by this skill. No redistribution license has been chosen on the repository owner's behalf.
