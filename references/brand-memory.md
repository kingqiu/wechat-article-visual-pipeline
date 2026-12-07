# WeChat Brand Memory

## Purpose

Brand memory is the reusable part of the visual system. It keeps every article from restarting from zero.

Write or update a brand memory block for each user or project when repeated WeChat production is likely.

## Brand Memory Fields

```text
Brand/project name:
Audience:
Default tone:
Visual modes:
Palette:
Typography:
Cover rules:
Inline illustration rules:
Annotation language:
Signature/watermark:
Forbidden styles:
Reusable motifs:
```

## Default Modes

### tech-editorial

Use for AI, product, engineering, strategy, and serious analysis.

- Palette: off-white, near-black, one strong accent such as Klein blue, signal red, or peacock green.
- Type: restrained sans or Songti/sans pairing.
- Visual language: systems, grids, panels, signal lines, controlled whitespace.
- Avoid: cute mascots, glossy 3D AI, over-decorated tech backgrounds.

### whiteboard-explainer

Use for frameworks, workflows, tutorials, and conceptual methods.

- Palette: white or light grid paper, black marker, limited red/blue/orange annotations.
- Type: handwritten-style labels, short Chinese phrases.
- Visual language: arrows, boxes, small scenes, simple diagrams.
- Avoid: dense PPT, full architecture diagrams, long paragraphs inside the image.

### xiaoxiaoke-signal

Use when the user wants a more distinctive strange-handdrawn image language.

- Palette: pure white, near-black character/line, wine-red signal marks, tiny orange/blue secondary cues.
- Character: small black Xiaoxiaoke-like figure must participate in the core action.
- Visual language: odd but meaningful metaphors, not cute decoration.
- Avoid: using the character as a sticker, making it a pet, or turning the page into a mascot ad.

When using this mode, read the Xiaoxiaoke skill references needed for IP and QA.

### magazine-cover

Use for opinion essays, cultural/industry commentary, or articles that need a stronger editorial feel.

- Palette: paper/ink base, low-saturation accent, quiet texture.
- Type: strong title hierarchy, controlled subtitle, optional marginalia.
- Visual language: one central metaphor, photo/illustration well, editorial spacing.
- Avoid: busy collage, luxury-magazine imitation, flat beige page with no atmosphere.

### dan-koe-etching

Optional pure-image mode for business reflections and philosophical/editorial essays. Read [dan-koe-etching.md](dan-koe-etching.md) for the reusable prompt template. Use black-and-white engraving, varied line density and one content-specific metaphor. No typography, brand signature or watermark; this overrides the generic text suggestions below. Reconsider the subject and composition for every article.

## Cover Brand Rules

- The 21:9 cover should carry the full meaning of the title and one visual relationship.
- The 1:1 cover should use a shorter title and a simpler composition.
- Do not crop the 21:9 cover into 1:1 without recomposition.
- Keep brand signature small and stable.
- Use one dominant visual idea, not a collection of unrelated icons.

## Inline Illustration Brand Rules

- Each image explains one idea.
- Keep the article's illustration style consistent across all inline images.
- Use Chinese labels as keywords, not explanatory paragraphs.
- Leave enough white space for WeChat mobile reading.
- Make the image useful even if the reader skims.

## Anti-Patterns

- Generic AI robot/brain/circuit imagery, glowing blue sci-fi globes, and stock-like mechanical hands.
- Q-version/chibi cartoon mascots, comic speech bubbles, sticky-note clutter, and candy-colored cartoon scenes (retired).
- Sterile CAD folder/ruler line diagrams posing as magazine covers.
- Stock-like people staring at laptops.
- Decorative diagrams that do not explain the text.
- Screenshot text too small to read on mobile.
- Ten illustrations with ten unrelated styles.
- Overusing brand colors until every page feels the same.
- Overloaded covers that include every metaphor from the article.
- Defaulting to HTML/CSS Chinese title overlays for WeChat covers; use only when explicitly requested or when exact text fidelity outweighs visual quality.
