# Design manual / Manual de diseño
v1.1.0 · ES / EN · Read together with VISUAL-GRAMMAR.md.

The two exploratory design boards were explicitly praised by the user as a graphic-design manual. They are now pedagogical evidence, not failed standalone scenes. The approved small boat remains the primary calibration of scene rendering; board approval does not imply that each individual building or instrument is factually accurate.

## Evidence register / Registro de evidencia
| ID | Evidence | Role |
|---|---|---|
| A | Original album cover (local, if permitted) | Source vocabulary; do not reproduce its layout or characters. |
| B | images/01-boat.png | User-approved transfer benchmark; strongest scene-level visual evidence. |
| D1 | design-boards/01-scene-comparisons.webp | Compare scale, subject reduction and supporting scenery across the four scene panels. |
| D2 | design-boards/02-line-color-motifs.webp | Actual examples of gesture, spot colors and shorthand motifs from board 1. |
| D3 | design-boards/03-subjects-and-palette.webp | Compare the second board's subjects and muted palette. |
| D4 | design-boards/04-style-elements.webp | Inspect board 2's line/color/space demonstrations and commentary. |
| C | images/02-pavilion-uba.png, 03-island.png, 04-ctd-rosette.png | Supplementary subject-transfer candidates, not exact geometry references. |
| G | A new subject's photo, map or instrument reference | Geometry only; never borrow its rendering style. |

D1–D4 are exact pixel crops of two user-endorsed, AI-generated exploratory boards, not redrawings. They exclude the album-cover panels. If absent, use the SVG diagrams and text below; mark the raster boards unavailable. Full boards may be supplied locally by the user, where authorized. Captions and layout are informative but do not belong in a requested standalone scene.

## 1. Anatomy of the stroke / Anatomía del trazo
![Stroke families](design-atlas/01-linework.svg)

| ID | Visual behavior | Application / Aplicación |
|---|---|---|
| L1 | Long, slightly wavering open contour; gentle pressure changes, tapered end | Hull, coastline, shoulder / casco, costa, hombro |
| L2 | Loose asymmetric loop; one or two overlapping turns, no repetitive scribble | Hair, rope, foliage / cabello, cuerda, follaje |
| L3 | Angular shorthand: uneven rises and interruptions, not ruler-perfect | Mast, port, roof, rigging / mástil, puerto, techo |
| L4 | Profile fragment: one line can express forehead, nose, lips and chin | Human gesture; do not copy the cover's characters / gesto humano |
| L5 | Broken interior mark: short indications with space between them | Windows, equipment, ribs / ventanas, equipo, costillas |
| L6 | Long sweep with a loose return or changing amplitude | Sea surface, breeze, cloud / superficie marina, brisa, nube |

ES: El trazo comunica estructura antes que textura. Alterna un contorno largo y pocas marcas interiores; no repases todos los bordes. Variación de presión y pequeñas discontinuidades aportan vida, no ruido. Las líneas delgadas oscuras dominan sobre las gruesas. No fuerces bucles si la forma no los necesita.
EN: Stroke conveys structure before texture. Alternate a long contour and a few interior marks; do not trace every edge. Pressure variation and small discontinuities add life, not noise. Thin dark lines dominate. Do not force loops where the form does not need them.

## 2. Autonomous chromatic marks / Manchas cromáticas autónomas
![Color families and registration](design-atlas/02-color.svg)

Six interpretive hues (not measured color samples): butter yellow #F4E4A2, yellow-olive #D3D480, seafoam #76B9B1, powder blue #C2DEEE, apricot #E9A676, beige #E8DFD2. Near-white #FBF9F7 and charcoal #49433D are ground and line. Choose a small subset, usually 2–4 chromatic hues; do not require every swatch. Use irregular, broad, mostly flat matte patches with softly textured edges, not rounded rectangles as final shapes.

| Operation | Meaning |
|---|---|
| C1 Underfill | Color stops short of the contour / deja papel dentro del contorno. |
| C2 Overrun | A broad patch extends past a line / desborda ligeramente la línea. |
| C3 Offset | A mark is displaced or adjacent to ink / desplazamiento parcial. |
| C4 Layer | Two water or sky marks overlap selectively; no modeled volume / superposición selectiva. |
| C5 Unpainted | Entire areas stay uncolored / el blanco construye la forma. |

ES: Primero imagina el dibujo sin color: debe leerse. Después imagina las manchas sin líneas: deben organizar la escena sin convertirse en siluetas completas. Juntas mantienen una relación libre; no impongas desregistro a cada borde. No sombras volumétricas, degradados ni acuarela ornamental.
EN: Imagine the drawing without color: it must read. Imagine the patches without lines: they organize the scene without becoming complete silhouettes. Together they remain independent; do not force misregistration on every edge. No volumetric shadows, gradients or decorative watercolor.

## 3. Motifs and composition / Motivos y composición
![Motifs and composition](design-atlas/03-composition.svg)

The boards show: sparse port silhouette, boat shorthand, organic canopy, cloud loop, sea swashes, tiny figures and social objects. These are examples of reduction, not required motifs or clipart. Select only those useful to the new subject. Do not add cocktails, gulls, boats or foliage automatically. A strong silhouette + one quiet contextual fragment + broad open paper typically works. Use asymmetric placement, vary the scale of marks, and leave real quiet zones; the subject must not compete with an equally detailed background.

ES: Transfiere la **operación gráfica** (cómo se reduce y dibuja una forma), no el objeto que aparece en la lámina. Una boya puede recibir un arco abierto y una pequeña mancha marina; un edificio puede recibir ritmos discontinuos de ventana; un perfil puede recibir una masa cromática independiente. La escala y la forma reales se conservan cuando importan.
EN: Transfer the **graphic operation** (how a form is reduced and drawn), not the object pictured on the board. A buoy may use an open arc and small marine patch; a building may use interrupted window rhythms; a profile may receive an independent color mass. Retain real scale relationships and identity where relevant.

## 4. Output modes / Modos de salida
- Scene / Escena (default): one new illustration, no source images, captions, swatches, panel boundaries or explanatory layout.
- Atlas / Manual: only when explicitly requested; bilingual labels if appropriate, separated examples of stroke, color and motifs, examples arranged for learning, no mandatory reproduction of third-party art.
- Audit / Auditoría: compare the result with B, then A and relevant D panels; identify specific L/C operations that succeed or fail and suggest targeted revisions.
- Prompt / Prompt: if generation is not available, return a brief and identify which references were actually inspected.

## 5. Applying the manual / Aplicación
Before generation, select 2–3 useful L IDs, 1–2 C operations and a contextual motif (optional), and list the subject's 3–5 recognition anchors. Use these as guidance, not literal SVG paths or checklist decoration. Pass B and A when available; if additional references are supported, pass only relevant D crops, preferably D2/D4 for stroke and color. Use D1/D3 primarily for analysis, not as a composition template. Never pass full composite boards as an undifferentiated image prompt for a standalone scene. If raster references cannot be attached, translate the chosen operations into affirmative prose. Keep the prompt short and subject-specific.

After generation, inspect actual image and apply the existing rubric in WORKFLOW.md. A similar palette cannot compensate for mechanical contour, precise fills, loss of subject or crowded layout. If only one dimension fails, revise that dimension, not the whole scene. Do not claim visual validation or user approval if not performed. The SVGs are authored schematic teaching aids, not exact copies of source strokes or model training data.
