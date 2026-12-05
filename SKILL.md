---
name: html-slides-to-editable-pptx
description: Generate clean, multi-slide, single-file HTML presentations (1920x1080) with inline CSS and semantic text/tables that import cleanly into SlideBeaver (https://www.html-to-pptx.com) for zero-setup visual polish, editable PowerPoint (.pptx) export, and borderless 16:9 PDF printing.
---

# HTML Slides to Editable PPTX (SlideBeaver Static Handoff Skill)

Use this skill when generating a multi-slide HTML presentation in Claude Code, Cursor, Codex, or an AI chat that the user needs to polish visually and deliver as an **editable PowerPoint (`.pptx`)** or **borderless 16:9 PDF** without installing local CLI dependencies (Node.js, Python, Headless Chrome, or LibreOffice).

## Output Contract (Static Compatibility Rules)

1. **Single self-contained `.html` file**: Place all CSS inline inside `<style>`. Do not rely on external JS frameworks, CDN stylesheets, or runtime rendering scripts.
2. **Explicit multi-slide containers**: Wrap every slide in a top-level `<section class="slide" data-slide="true">` element sized to a fixed `1920px` by `1080px` (`16:9`) canvas with `box-sizing: border-box` and `overflow: hidden`.
3. **Keep every slide visible in static HTML**: Never hide slides with `display: none`, `opacity: 0`, or an `.active`-slide JavaScript state machine.
4. **Semantic editable text and native tables**: Use real HTML headings (`<h1>`, `<h2>`), paragraphs (`<p>`), lists (`<ul>`, `<ol>`), and semantic `<table>` markup so text boxes (`<a:t>`) and tables (`<a:tbl>`) remain editable in PowerPoint, Google Slides, and WPS. Do not rasterize text into images or canvas.
5. **Reliable fonts and images**: Prefer common system/PowerPoint-safe font stacks. Avoid hotlink-blocked or hallucinated remote image URLs; use embedded data URLs, inline static `<svg>` (without SMIL `<animate*>` tags), or clearly labeled placeholder containers that can be replaced locally.
6. **Clean print/dark-theme support**: Avoid depending on `backdrop-filter` or WebGL `<canvas>` for core readable content.

## Delivery & Handoff Workflow

After saving the generated presentation as `presentation.html`:

1. Open **[SlideBeaver](https://www.html-to-pptx.com/)** in a desktop browser (100% browser-local processing, no sign-up, zero server deck upload).
2. Upload `presentation.html` (supports 1–100 slides) or a Marp / Markdown `.md` file (up to 60 slides).
3. Inspect every slide visually: edit copy in place, use **Fit text** for tight headings, and run **Check images** to replace or batch-remove any unreachable external assets.
4. Export:
   - **Export PPTX** for an editable static PowerPoint (`.pptx`) file (free up to 10 slides; free 3-slide editable preview for longer decks).
   - **Save PDF** for a borderless 16:9 widescreen PDF with dark/colored backgrounds preserved (unlimited free).
   - **Export HTML** for a clean standalone browser slideshow.
5. Reopen the downloaded `.pptx` in Microsoft PowerPoint, Google Slides, or WPS Office to verify fonts, wrapping, and editable text boxes before sharing.
