# Article Visual Planning

## Planning Goal

Convert an article into a visual argument. The visual plan should make the reader open the article, keep reading, and remember the structure.

## Article Digest

Extract these fields before designing:

```text
Title:
Core thesis:
Reader promise:
Audience:
Emotional temperature:
Main sections:
Best visual anchors:
Sections to leave text-only:
```

Use "visual anchor" only when a picture does real work:

- It makes an abstract judgment concrete.
- It compresses a process or system.
- It compares two states.
- It clarifies a decision or branching path.
- It gives the reader a pause after dense text.
- It turns a memorable sentence into a visual metaphor.

Avoid images for:

- Generic introduction paragraphs.
- Pure transitions.
- Lists where text is already clear.
- Paragraphs that would become a literal screenshot of bullet points.

## Cover Planning

Plan the cover as semantic metaphor plus type hierarchy:

```text
Full title:
Short title:
Reader hook:
Semantic metaphor:
Main visual object:
Forbidden cliches:
21:9 composition:
1:1 composition:
```

Good semantic metaphors for WeChat AI/product essays:

- Production line, console, cockpit, lab bench, signal scanner, memory cabinet, control panel.
- Map, lock, bridge, switchboard, archive, microscope, calibration scale.
- Split road, layered stack, pressure gauge, editing desk, assembly table.

Avoid:

- Robot head, glowing brain, random circuit board, magic portal, generic person staring at screen.
- Big decorative gradient with no relation to the article.
- A title pasted over a generic illustration.
- Covers that try to show every good visual anchor at once. Use one dominant metaphor plus at most 1-2 supporting details.
- HTML/CSS title overlays by default. For this user's WeChat covers, generated editorial typography is acceptable when it looks natural; programmatic overlays often feel stiff.

### Reference And Composition Gate

When the user provides previously published covers or states visual dislikes, treat those as a hard routing signal, not loose inspiration. Before proposing or generating variants:

1. name the shared visual grammar in the references (type hierarchy, density, illustration/photo role, palette, and negative space);
2. name any explicit forbidden motifs;
3. choose the cover composition and the image insertion bay; then decide the asset orientation and generation prompt.

Do not revive a rejected motif in a later option just because it is a familiar AI/product metaphor. A "console", "workbench", dashboard, generic person, or portrait illustration may fit the topic semantically and still be wrong for the established visual language.

## Inline Illustration Shot List

Default count:

- Short article: 1-3 images.
- Normal article: 3-7 images.
- Long essay: 5-9 images only if the structure truly needs them.

Shot list format:

```text
01 / after section:
Purpose:
Core idea:
Structure type:
Visual metaphor:
Key elements:
Chinese labels:
Style mode:
Must avoid:
```

Structure types:

- `contrast`: before/after, old/new, manual/production-line.
- `flow`: input-process-output, feedback loop, multi-step method.
- `map`: terrain, route, layers, relationship field.
- `decision`: branch, filter, threshold, tradeoff.
- `state`: pressure, overload, drift, stuckness, breakthrough.
- `case-compression`: one example turned into a compact scene.
- `synthesis`: final model, checklist, or closing mental image.

## Visual Brief Template

Use this compact template unless the user asks for more detail:

```markdown
# WeChat Visual Brief

## Article Reading
- Core thesis:
- Reader promise:
- Visual rhythm:

## Cover Pair
- 21:9:
- 1:1:
- Semantic metaphor:
- Title treatment:

## Inline Shot List
1. ...

## Brand Memory To Reuse
- Mode:
- Palette:
- Typography:
- Image language:
- Annotation rules:
- Forbidden patterns:
```

## Final Assembly Plan

When the task includes generated visuals, include a short assembly plan:

```text
Cover save path:
Inline image folder:
Final markdown filename:
Image insertion points:
Paths to verify:
```

Do not treat visual production as complete until assets are saved and the final Markdown version references them correctly, when the user has asked for a finished article package.
