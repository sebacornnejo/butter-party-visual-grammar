# Execution and review / Ejecución y evaluación

## Subject translation recipes
| Subject | Recognition anchors | Color and context | Omit / avoid |
|---|---|---|---|
| Small boat (calibration) | Hull profile, compact cabin, mast/rigging, rail, optional fender | Loose turquoise hull streak, yellow flag, two or three water swashes, sparse harbor | Every rope and fitting, full harbor skyline, waves everywhere |
| Pabellón II, UBA | Long rectangular concrete volume, repeated horizontal slab bands, strips of windows, recessed ground floor, entrance steps | Light yellow accents on selected bands, olive tree, powder blue accent, a couple of tiny figures | Exact facade grid in every bay, perfect perspective rendering, V-shaped supports unless actually verified |
| Island | Recognizable coastline, 2–3 distinctive ridge peaks, cliffs or bay, few buildings only if appropriate | Broad muted olive patch over slopes, separated turquoise/blue sea marks | Generic tropical palms, exhaustive terrain hatching, imaginary landmarks on a named island |
| CTD rosette deployment | Circular top/bottom frames, vertical Niskin bottles, cable, optional crane/winch | One muted accent on deck or clothing, sparse sea strokes | Invented components, misleading measurements, lettering, crowded technical drawing |
| Other scientific equipment | Distinctive frame, functional components and silhouette verified against a reference | Sparse color marks on just a few regions | Fabricated specifications, loss of essential connections, schematic labels unless requested |

## Design-manual integration (v1.1.0)
Consult [DESIGN-MANUAL.md](DESIGN-MANUAL.md). Pick appropriate L1–L6 stroke families and C1–C5 color operations, then state their concrete application to the requested subject. The design boards are analytical teaching evidence, not scene templates; the user praised their pedagogical form. Inspect relevant D2/D4 crops if present, keeping B as the calibration target. In Scene mode, do not include guide typography, samples, or panels. In Atlas mode (explicitly requested), use the guide organization and separate the evidence into modules.

## Prompt assembly
1. Start with the requested output count, subject, crop and intended use. For each output define a single subject. Do not let the surrounding discussion of the skill leak into the illustration.
2. Label actual image attachments A and B in the tool interface if possible. Put the subject geometry reference C in a different role. Never pass the candidate images as stronger style evidence than B.
3. Specify invariants with affirmative visual instructions, followed by a short exclusion list. Keep the prompt focused; use the English or Spanish templates in PROMPTS.md.
4. If a model does not accept image references, use the textual grammar and tell the user. Text-only approximation may be weaker. Do not imply identical results across engines or versions.
5. Keep the actual input images, final prompt (if exposed), model/version (if exposed), output dimensions, revision notes and approval status if reproducibility is requested. Do not invent hidden prompts or seeds. Do not publish user images automatically.

## Rubric (qualitative, not a trained metric)
Score each dimension 0 = wrong, 1 = partly aligned, 2 = convincing. Compare against the approved boat first and the original cover second. The same palette alone does not establish similarity.

| Criterion | 0 | 1 | 2 |
|---|---|---|---|
| L: line | thick, precise vector or dense scribble | hand-drawn but too uniform or busy | fine, slightly wavering, gestural, sparse |
| C: color | dense fills, modeling or strong saturation | correct hues but rigid fill or too many patches | autonomous broad sparse marks; flat, softly textured and offset |
| N: negative space | cramped/full-bleed scene | some white but crowded | paper is active; quiet open areas |
| S: subject | wrong or confusing object | recognizable but missing important anchors | distinct recognizable subject with key features |
| E: economy | overdrawn or reduced to generic icon | a few unnecessary details | selective marks; coherent silhouette, few interior clues |
| M: mood/composition | generic childish, poster-like or overly polished | partial atmosphere | airy, mature, warm, elegant, casually imperfect |

Suggested gate ≥10/12 and no zero on L/C/S. Hard-fail any unrequested text, visible reference collage, copied album composition, or materially incorrect subject. If user asks for an infographic, this last presentation constraint can be deliberately changed, but retain the grammar in the drawings. When the score falls short, change only the identified dimension (e.g. fewer strokes, thinner ink, freer color or less background). If the result is unavailable for visual inspection, report that the gate could not be run.

## Candidate review for this release
- Boat: user-approved aesthetic benchmark. Do not assign invented scores or claim a fixed generation seed.
- Pabellón II: stand-alone generation; the repeated slab/window bands, steps and light color are useful transfer examples. Stylized and not a precise architectural survey; not yet user-approved.
- Island and CTD: extracted from generated sheets because two attempts yielded multi-panel layouts. Use only as supplemental examples of simplified forms. Island is generic, not a verified image of Robinson Crusoe. CTD is illustrative, not a technical deployment guide. Neither is user-approved. The source sheets are inappropriate as standalone illustrations but were subsequently endorsed by the user as teaching boards; see DESIGN-MANUAL.md. Their original reproduced cover/text were not included in the cropped references.

## Evaluation scenarios for future agents
- Ablation: compare an image prompted using A/B only with an image using A/B and the selected stroke/color operations. Record which references were actually available, engine/settings if exposed, and specific visual differences; never invent a score or claim an improvement without inspection.
- Mode separation: ask for a new scene, then explicitly ask for a design atlas. The first must be free of labels/panels; the second may use bilingual annotations and modules. Verify the change in format does not change the underlying visual grammar.
- Generate a new subject not in the battery, e.g. a bicycle or a buoy; no album motifs or panels. Inspect L/C/N/S/E/M.
- Generate a real building using geometry reference distinct from A/B; recognizable anchors, still drawn like B.
- Request a revision: keep scene geometry, change only density of line or color registration. Inspect that unrelated aspects remain stable.
- When reference images are unavailable, return the prompt and limitation rather than a false verification.
