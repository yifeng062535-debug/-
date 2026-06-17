# AGENTS.md

## Project Overview

This project is a static landing page for a cross-border independent store selling clear PVC table and desk protectors. The brand name used in the page is `澄垫家居`.

The page should feel premium, warm, domestic, and product-led. It is not a factory wholesale page and should not look like a cheap marketplace listing.

## Current Structure

- `index.html` is the single page entry point.
- `styles.css` contains all page styling.
- `assets/` contains generated product imagery used directly by the page.

Current key image assets:

- `assets/hero-desk-mat.png`
- `assets/dining-scene.png`
- `assets/study-scene.png`
- `assets/office-scene.png`
- `assets/detail-corner.png`
- `assets/cleaning-detail.png`

## Product Positioning

Keep the product story centered on:

- Clear PVC table protection.
- Custom-fit edges and corners that match the tabletop shape.
- Transparent surface that preserves the original wood or stone texture.
- Waterproof, oil-resistant, easy-clean everyday use.
- Home use cases: dining table, study desk, office desk, coffee table.

The user is a cross-border independent store seller, so copy should be suitable for international ecommerce conversion while the current page language remains Chinese.

## Visual Requirements

Use real-looking product photography or high-quality generated bitmap images. Avoid placeholder blocks, generic stock imagery, cartoon illustrations, or pure SVG hero art.

Images of the transparent desk mat must clearly show:

- The mat lying flush with the tabletop.
- Edges aligned with table edges.
- Rounded corners matching the table corner radius.
- Transparent material with subtle glossy edge highlights.
- The original tabletop texture visible through the mat.

Do not use images where the mat appears randomly placed, oversized, undersized, wrinkled, cloudy, or disconnected from the table shape.

Generated image prompts should include constraints such as:

```text
clear transparent PVC table protector custom cut to exactly match the tabletop,
flush with the table edges and corners, no overhang, no undersized gap,
rounded corners aligned exactly with the table corners,
wood grain visible through the mat, no text, no logo, no watermark
```

## Design Guidelines

- Preserve the warm home aesthetic: light wood, soft daylight, cream neutrals, muted green accents, and restrained contrast.
- Keep the page product-first. The first viewport should immediately show the transparent PVC mat.
- Do not add decorative gradient blobs, generic abstract backgrounds, or unrelated lifestyle imagery.
- Cards should remain modest, with border radius no larger than the existing `8px` unless the whole design system is intentionally changed.
- Ensure mobile text never overflows buttons, nav links, cards, or product panels.
- Do not turn this into a landing page about the brand alone; the table mat must remain the main visual and commercial focus.

## Copy Guidelines

Preferred language:

- Clear, concise Chinese with some ecommerce-friendly English labels where useful.
- Emphasize `贴合边角`, `透明不遮纹理`, `防水防油`, `一擦即净`, `多规格`, and `定制裁切`.

Avoid:

- Factory MOQ language unless the user explicitly asks for wholesale.
- Overly aggressive discount copy.
- Claims about safety certifications, heat resistance, food contact, or environmental standards unless verified and supplied by the user.

## Implementation Rules

- Keep the site dependency-free unless a clear need appears.
- Use semantic HTML and plain CSS.
- Reference project images from `assets/`; do not hotlink external images.
- If replacing generated images, copy final assets into `assets/` and keep filenames descriptive.
- Do not leave project-referenced image files only under `.codex/generated_images`.
- Use `apply_patch` for manual edits.
- Prefer small, focused changes over broad redesigns.

## Validation Checklist

Before handing off changes:

- Open or render `index.html` and check desktop and mobile layouts.
- Confirm all images load from `assets/`.
- Confirm the hero image clearly shows a transparent PVC mat fitted to the table.
- Confirm nav links and `立即购买` anchors work.
- Check that no text overlaps or spills outside containers on mobile.
- Run `git status --short` and report changed files.

## Known Notes

This is currently a static prototype. The `立即购买` buttons point to `#buy` and should be replaced with real product, cart, checkout, or marketplace URLs when available.
