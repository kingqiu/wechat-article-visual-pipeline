# WeChat Output Specs

## Cover Pair

Always plan a pair when the user asks for a WeChat Official Account cover:

- Main cover: `21:9`, recommended working size `2100 x 900`.
- Square sharing cover: `1:1`, recommended working size `1080 x 1080`.

The square cover is not a crop. It needs its own short title and centered visual balance.

## Inline Illustrations

Default inline article image:

- Ratio: `16:9`.
- Recommended working size: `1600 x 900` or higher.
- Background: clean, readable on mobile, not overly dark unless article tone requires it.
- Text: short Chinese labels only; avoid full sentences unless critical.
- Inline illustration titles should not include article section numbering such as “一、二、三” or “01/02”. Use the visual's own concise title instead.

## Suggested Folder Layout

```text
<article-directory>/
  v1_YYYYMMDD_title.md
  v2_YYYYMMDD_title.md
  vN_final_YYYYMMDD_title.md
  images/
    cover-21x9.png
    cover-1x1.png
    inline-illustrations/
      01-core-thesis.png
      02-process-map.png
      03-closing-model.png
```

If the article is not already in a content directory, use `wechat-visual-<article-slug>/` as a standalone package. If it is already in Obsidian, save images under that article directory.

## Visual Production Rule

- Covers and article illustrations should be generated as complete images with GPT-Image / `image_gen` by default.
- Do not use component-card layouts, HTML/CSS rendering, script-built collage, or mechanically assembled chart-card images for covers or article illustrations unless the user explicitly requests or approves that production path.
- Before showing an image, reject drafts that look like UI components pasted onto a canvas, HTML templates, PPT cards, or script-assembled charts rather than a coherent image.

## Delivery Checklist

- Cover pair planned as two compositions.
- Inline shot list has clear article placement.
- Each image has a reason to exist.
- Brand memory is explicit enough to reuse next time.
- Generated assets copied into the article directory when applicable.
- Final Markdown version created with relative image paths when the user asks for a finished article.
- Every referenced image path exists.
- No fake data or unsupported claims.
- No tiny unreadable text.
- No decorative filler image.
- Before copying to the article directory, compare the planned asset manifest against the actual filenames. A revision must not silently drop planned image guidance, retain stale output, or leave the final Markdown pointing to an older asset version.
