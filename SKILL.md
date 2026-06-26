---
name: wechat-article-visual-pipeline
description: Plan and generate a reusable WeChat Official Account visual production brief from Chinese articles. Use when the user asks for 微信公众号封面, 公众号头图, 公众号正文配图, 文章配图策略, shot list, visual brief, brand kit, 品牌记忆, or turning a WeChat article into a cover plus inline illustration plan.
---

# WeChat Article Visual Pipeline

## Core Positioning

Turn a Chinese WeChat article into a reusable visual production plan: a paired cover direction, an inline illustration shot list, and a stable brand memory for future articles.

This skill is the upstream planning layer for WeChat visuals. It does not replace `guizang-social-card-skill` for Xiaohongshu/social-card rendering, and it does not replace `liangkeban-xiaoxiaoke-illustrations` for a specific hand-drawn IP style. Borrow their core ideas: convert text into a visual argument, keep styles reusable, and avoid making images that merely decorate the article.

## What To Produce

Default deliverable for the first version:

- WeChat visual brief for one article.
- Cover strategy for `21:9` main cover and `1:1` square sharing cover.
- Inline illustration shot list, usually 3-7 images.
- Brand memory block that can be reused across future WeChat articles.
- Optional prompts for cover generation or inline illustration generation when the user asks to generate images.

Do not produce:

- Xiaohongshu carousel decks. Use `guizang-social-card-skill`.
- Full slide decks. Use a presentation/PPT skill.
- Pure single-image editing without article analysis.

## References

Read only the files needed for the current task:

- `references/article-visual-planning.md` for article digestion, shot-list selection, and visual-brief structure.
- `references/brand-memory.md` for reusable WeChat brand kit, tone, visual defaults, and forbidden styles.
- `references/wechat-output-specs.md` for cover pair, inline illustration ratios, naming, and delivery expectations.

## Workflow

### 1. Digest The Article

Read the article, Markdown file, draft, transcript, or pasted text. Extract:

- Core thesis.
- Reader promise.
- The 3-6 ideas the reader must remember.
- Turning points where the article shifts from problem to method, method to case, case to conclusion.
- Sections that are too textual and do not deserve an image.

If the article references fresh news, product releases, prices, policies, or other unstable facts, verify them before relying on them.

### 2. Build The WeChat Visual Brief

Use `references/article-visual-planning.md`. Produce a compact brief with:

- Article positioning: category, audience, emotional temperature, and reading rhythm.
- Cover concept: one semantic metaphor, not only typography.
- Cover pair plan: `21:9` main cover and `1:1` short-title sharing cover.
- Inline illustration shot list: where each image appears, what it explains, and why it belongs there.
- Reuse notes: what should become part of the brand memory.

Do not average the article into evenly spaced pictures. Choose cognitive anchors: core judgment, contrast, flow, failure mode, decision point, case compression, or closing synthesis.

### 3. Apply Or Update Brand Memory

Use `references/brand-memory.md`. Before proposing visuals, establish the article's brand mode:

- `tech-editorial`: calm, exact, restrained, good for AI/product/engineering essays.
- `whiteboard-explainer`: clean hand-drawn logic, good for methods and frameworks.
- `xiaoxiaoke-signal`: strange hand-drawn metaphor with a small black character, good for conceptual turns.
- `magazine-cover`: stronger editorial atmosphere, good for essays and opinion pieces.

If the user has an existing brand preference, keep it. Otherwise choose one mode and write a reusable brand memory block at the end of the brief.

### 4. Decide Whether To Generate Images

If the user asks to "plan", "analyze", "think about", or "give ideas", stop at the visual brief.

If the user asks to "generate", "make images", "output covers", or "produce illustrations", proceed with the appropriate downstream route:

- For WeChat cover generation, prefer image generation when the user wants an organic editorial image. Do not default to HTML/CSS Chinese title overlays; the user has found them visually stiff and often ugly. Use HTML/CSS only when the user explicitly asks for programmatic cover rendering or when exact typography is more important than illustration quality.
- For hand-drawn inline illustrations, use `image_gen` and follow the selected brand mode.
- For `xiaoxiaoke-signal`, load `liangkeban-xiaoxiaoke-illustrations` references as needed and adapt only if the user wants that IP style.

Generate each inline illustration as a separate `16:9` image. Do not pack multiple article images into one canvas.

### 4.5 Assemble The Final Article

When images are generated for an article in a local Obsidian/WeChat content directory, finish the production loop unless the user asks to stop earlier:

1. Copy generated assets into the article directory, preserving originals under the generator output folder.
2. Use stable folders:

```text
images/
  cover-21x9.png
  cover-1x1.png
  inline-illustrations/
    01-*.png
    02-*.png
```

3. Insert Markdown image references into a new final article version. Do not overwrite the latest text-only version unless the user explicitly asks.
4. Place each inline image after the section it explains, not at evenly spaced intervals.
5. Verify every inserted relative image path exists.

### 5. Save And Name Outputs

For workspace tasks, put generated planning files and images in:

```text
wechat-visual-<article-slug>/
```

Recommended files:

```text
visual-brief.md
brand-memory.md
cover/
inline-illustrations/
```

Use stable names:

```text
cover-21x9.png
cover-1x1.png
01-core-thesis.png
02-process-breakpoint.png
03-decision-map.png
```

## Quality Bar

- The cover must express the article's meaning before it shows off design.
- The `1:1` cover must be recomposed, not blindly cropped from `21:9`.
- Inline images must explain one idea each.
- Avoid generic AI imagery, decorative diagrams, empty stock photos, and PPT-like flowcharts.
- Keep visual consistency across the article: color, line quality, type tone, density, and annotation style.
- Prefer fewer stronger images over filling every section.

## Output Tone

Keep strategy output short and decision-oriented. For each proposed image, say where it goes, what it does for the reader, and what visual metaphor carries it. Avoid long style theory unless the user asks for it.
