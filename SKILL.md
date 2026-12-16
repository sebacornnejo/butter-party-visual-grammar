---
name: butter-party-visual-grammar
description: Generate or evaluate new airy, hand-drawn illustrations using the visual grammar of Bread & Butter's 1981 Butter Party album cover and a user-approved boat illustration. Use for requests to transfer this particular aesthetic to new subjects (architecture, islands, marine equipment, people, objects) without copying the original composition. Also use for visual fidelity audits and prompt construction when generation is unavailable.
metadata:
  version: "1.1.0"
  languages: "es, en; follow user language"
---

# Butter Party Visual Grammar

## Mission
Translate the *drawing grammar*, not the pictured content or a generic retro style. The original cover is the source of inspiration; the boat is the positive calibration target explicitly approved by the user. Treat later scene examples as candidates, not equally authoritative. The two user-endorsed design boards are authoritative for pedagogical decomposition, not a mandate to reproduce a collage or every pictured object. Never claim the exact original generation prompt or seed is known: this workflow is a reconstruction from observable input, output and user feedback.

## 1. Load references before writing a prompt
- A: the user-provided original cover, or `references/private/00-original-cover.webp` if present and permitted. If absent, ask the user to attach it or consult the official release link in `references/PROVENANCE.md` when network access is allowed. Do not claim to have seen an image if you only read its text description.
- B: `references/images/01-boat.png` — **user-approved**, the main target for transferable visual fidelity. Read it as an image, not just the filename.
- C: select only the most relevant of `02-pavilion-uba.png`, `03-island.png`, `04-ctd-rosette.png`. These are generated, unapproved candidates. The last two are extracted panels, not independent full-size generations.
- D: read `references/DESIGN-MANUAL.md` and inspect the actual relevant files in `references/design-boards/` when present; D2/D4 are the strongest stroke/color teaching samples. Inspect the three original schematic SVGs in `references/design-atlas/` as supplemental aids. Do not report a missing or unviewed asset as inspected. Full composite boards are analytical material, not default inputs for standalone image generation.
- Read `references/VISUAL-GRAMMAR.md` and `references/WORKFLOW.md` for detailed execution and evaluation. Use a real-world subject photo or technical reference if identity matters; use it for geometry only, never for rendering style.

If visual inputs cannot be inspected, state the limitation and provide a text prompt only. Do not substitute unrelated artists or use their names as style shortcuts. Do not send images to external services without authorization when that is not already inherent in the user's selected generation tool.

## 2. Extract the invariant grammar
- **Line first:** fine dark charcoal/brown-black ink, variable pressure and slight wobble; long economical contour gestures, occasional open ends, loosely looped coils, interrupted interior marks. Not monoline vector, thick cartoon ink or dense sketching.
- **Form as shorthand:** keep the subject's most recognizable 3–5 structural features. Reduce repetition to representative marks. Preserve meaningful geometry, but allow subtle non-mechanical irregularity. Do not turn things into faces or mascots.
- **Color as a separate drawing:** a few broad, flat, softly textured, semi-opaque brush/marker-like shapes, slightly misregistered from the outlines. Let them cross, undershoot or overlap lines selectively; do not fill every enclosed shape. Pale butter yellow, muted olive, turquoise/seafoam, powder blue and optional warm beige/peach; charcoal for line only.
- **Air:** near-white warm paper, generous untouched regions, a light asymmetrical composition, one focal motif and at most a few contextual signs. No illustrated border, text or panels unless explicitly requested.
- **Mood:** mature, elegant, playful, casual, poetic. Not childish, kawaii, luxury clipart, generic mid-century geometry or polished watercolor realism.

## 3. Translate to the requested subject
Choose the output mode: Scene (default), Atlas (only if a design guide is requested), Audit, or Prompt. For Scene, use the manual's L1–L6 stroke families and C1–C5 color operations: select 2–3 relevant stroke families and 1–2 color operations, plus an optional contextual motif. Do not mechanically copy the SVG paths, force motifs, or draw the manual's headings. For Atlas, separate examples into labeled modules; credit the original cover without embedding it unless authorized.
1. Determine the subject, intended use, crop/aspect ratio and any real-world geometry requirements. Default to a square standalone scene only if no other format is requested.
2. Write 3–5 recognition anchors and 1–2 optional contextual marks; explicitly identify what to omit. See the subject recipes in `references/WORKFLOW.md`.
3. Convert the selected L/C operations into subject-specific affirmative prose, not unexplained IDs. Build the generator brief using `references/PROMPTS.md`. Specify ONE standalone illustration of the requested subject per output. A and B are style inputs, not source material to reproduce or collage. Never embed the references, palette, headings, labels or explanatory text into the new image unless the user explicitly asks for a style guide.
4. If an image tool is available, pass A and B as visual references where supported, and the relevant subject reference separately if needed. Use a relevant D detail crop only if additional image inputs are supported; keep full boards and layout references out of standalone generation conditioning. Do not claim text-only generation used images. Generate a new image, not a recreation of the album cover. If no generator is available, return the ready-to-run prompt, and say no image was produced.
5. Inspect the generated result, compare side by side with A and B, and use the rubric below. If the system supports iteration, revise the weakest criteria and preserve the successful parts; otherwise explain what remains deficient. Do not silently substitute a collage for a standalone request.
6. Deliver the image without overexplaining unless requested. If factual accuracy is relevant, label it as stylized, not a scientific diagram or measured survey. Mark approval status honestly.

## 4. Fidelity gate (0–2 per criterion)
Use `references/WORKFLOW.md` for scoring anchors. Line, color independence, negative space, subject recognizability, economy of detail, and mood/composition: target at least 10/12, with no zero for line, color or subject. This is a qualitative agent heuristic, not a validated numerical similarity metric. Reject unrequested labels/panels, literal copied cover content or an incoherent subject. Identify specific failed L/C operations using the design manual when relevant. Record the reason for any revision; never infer user approval from the score.

## 5. Language, attribution and safety
Use the user's language for dialogue (neutral Latin American Spanish by default when requested); prompts may be English or Spanish depending on tool. Credit *Butter Party* / *Bread & Butter Party*, Bread & Butter, ALFA, 1981, ALR-25003, as inspiration when documenting the work. Illustrator credit is not verified. Do not claim affiliation, exact authorship, legal clearance, reproducible pixels or guaranteed fidelity across models. Do not redistribute third-party cover imagery publicly without appropriate rights; keep the optional local cover outside version control. Generated examples are AI-created references, not album artwork or technical specifications.
