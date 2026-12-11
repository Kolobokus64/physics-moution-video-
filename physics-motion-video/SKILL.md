---
name: physics-motion-video
description: Produce Russian educational science and physics videos with Remotion, a chosen presenter and visual style, scientific animations, neural narration, quality review, and MP4 export. Use for new educational films and revisions.
---

# Physics Motion Video

## Creative brief

For a new video, collect three creative choices in Russian, in one concise message. Ask only for choices that the user has not already supplied or delegated.

1. Тема — о каком физическом явлении рассказать?
2. Рассказчик — Луми, космический кот, робот, другой персонаж, человек или закадровый голос?
3. Стиль — кинематографическая 3D-графика, научный документальный фильм, аниме, ретрофутуризм, авторский motion design или свой вариант?

The user may answer in any order, attach a reference, or delegate any choice with «выбери сам». Once the choices are resolved, proceed to production using available tools. For revisions, preserve the existing brief and change only requested elements.

Defaults: Russian narration, university second-year level, 90–120 seconds including the outro, horizontal 1920×1080 at 30 fps, a small moscowphysics watermark at bottom right, and the final title «ФИЗИКА ДЛЯ ВСЕХ». Paid credits require the user's explicit permission. Routine production decisions can be delegated to the editor.

## Scientific research

Identify the observable phenomenon, the physical mechanism, and a concise takeaway. Verify uncertain or specialized facts against credible educational or scientific sources. Record source URLs and distinguish schematics, illustrative scales, and slowed-down motion from literal observations. Select equations only when useful; define variables and units. Review every scientific statement and visual against the mechanism.

## Story and narration

Write a natural Russian narration of approximately 150–220 words, adjusted for actual speaking speed. Begin with an interesting question or demonstration, explain the mechanism through observable cause and effect, and return to the original question for a satisfying conclusion. Prefer coherent narration over lists of disconnected facts.

Choose an appropriate natural neural voice for the selected presenter. Check voice availability, language, and cost before requesting synthesis. Generate the narration and measure its real duration before locking the edit. Review technical words, stress, abbreviations, numbers, pauses, and pronunciation when listening is available. Replace awkward or unusually fast phrases. If neural narration cannot be obtained without paid credits, disclose the limitation and use only feasible approved alternatives.

Create a timing table linking narration phrases to visual beats. Avoid stretching the voice unnaturally to fit arbitrary scene durations. Aim for intelligible dialogue, controlled peaks and consistent loudness; approximately -14 to -16 LUFS integrated is a useful starting point.

## Art direction and assets

Choose a consistent visual language: composition, color, typography with Cyrillic support, lighting, texture, camera movement and transitions. Each choice should suit the chosen topic and style.

Create a character design sheet with a consistent silhouette, outfit, expression and palette. Where suitable, prepare transparent PNG sprites in multiple poses with clean edges and matching scale. Check alpha, resolution and anatomy. A new presenter should not simply be the previous presenter with a different name. Use the character at meaningful moments rather than covering the scientific demonstration. Lip synchronization is optional if not feasible; disclose its absence.

Use available image generation, original vector art, 3D geometry, or appropriately licensed footage and images. Prefer native-resolution assets and retain source attribution. Inspect generated assets before use. Avoid inconsistent objects, broken geometry, blurry images, accidental text and artificial-looking decorative effects.

## Motion design

Treat the film as one continuous explanation rather than a presentation. Design a compelling opening, wide establishing view, mechanism-focused close-ups, changing camera perspective, demonstrations and conclusion. Use meaningful match cuts, focus changes, parallax and depth. Move scientific objects in ways that explain the narration.

Avoid numbered episodes, repetitive panel layouts, unnecessary dashboards, random glowing decorations, generic background loops, and static cards with only zoom effects. Use typography sparingly, with enough reading time and contrast. Make arrows, trajectories, labels, units and scale physically coherent. Distinguish particles, energy transfer, fields, and force vectors instead of using one interchangeable animation for all.

## Remotion production

Inspect the available rendering environment and installed tools. Build a reproducible TypeScript/React Remotion composition using registerRoot, Composition, useCurrentFrame, useVideoConfig, Sequence, staticFile, Audio, Img and appropriate animation utilities. Keep animations deterministic for every frame. Use interpolation, spring and easing intentionally; avoid unseeded randomness and wall-clock-driven animation.

Use a project structure such as:
- src/index.tsx — registration and main composition
- src/scenes/ — visual sequences
- src/components/ — reusable models, typography and overlays
- public/ — local illustrations, sprites, footage and audio
- package.json — dependencies and render command
- README.md — reproduction instructions, credits and limitations

Keep geometry and scientific models separate from narration timing. Use the actual audio duration to calculate frame boundaries. Reserve title-safe margins and consistent placement of the watermark. Check every transition and ensure the final card lasts approximately 3–5 seconds. Use a blue brand card with pale blue geometric shapes, white atom mark, underlined «ФИЗИКА», «ДЛЯ ВСЕХ» and a wireframe cube unless a supplied branding reference indicates another design.

When Remotion is not available, consider a feasible local animation renderer and FFmpeg; clearly identify the alternative in the delivery. Keep exported source files reproducible.

## Quality review

Render a contact sheet of representative frames across the timeline, including the opening, presenter, every major scientific mechanism, equation, transition, and outro. Inspect the actual frames visually if possible. Check:
- visual focal point, framing, continuity and text legibility;
- clipping, overlap, alpha edges, artifacts and inconsistent lighting;
- physical correctness of diagrams and animation;
- presenter consistency and unobstructed scientific action;
- watermark placement, outro and branding.

Fix identified problems and render the affected frames again. Review moving samples and audio when playback tools are available. Record what was actually inspected and what could not be checked. Do not equate a successful encode with full artistic or scientific review.

## Export and delivery

Render an H.264 MP4 with AAC audio, yuv420p pixel format and faststart metadata for mobile compatibility. Use 1920×1080, 30 fps by default, with a quality setting appropriate to the detail and file size. Use ffprobe or equivalent to check duration, dimensions, frame rate, codecs and audio presence. Decode the finished video to check for errors and inspect representative frames from the final export.

Provide the actual MP4 and, where useful, a ZIP containing the source project, media assets, narration, README and finished film. Verify archive integrity and access to the exact file links before presenting them. Include a short delivery note in Russian with duration, resolution, narration method, review results and any deviations from the brief. If a necessary tool or capability is unavailable, state the concrete limitation and provide whatever verified deliverable is available.
