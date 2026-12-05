# SlideBeaver — AI HTML & Marp Slide Examples + Agent `SKILL.md`

Dependency-free multi-slide HTML presentation examples and a reusable Agent `SKILL.md` contract for **[SlideBeaver](https://www.html-to-pptx.com/)**—a 100% browser-local visual slide editor and **HTML / Marp Markdown (`.md`) to editable PowerPoint (`.pptx` / PPT-compatible) & borderless 16:9 PDF converter** (zero sign-up, zero server deck upload).

> **What problem this solves:** AI assistants (Claude Artifacts, ChatGPT, Gemini, Doubao, Cursor) produce clean HTML slide decks, but teams and clients still ask for editable `.pptx` files or borderless 16:9 PDFs. Re-prompting risks breaking finalized slides, and local CLI pipelines require installing Node.js, Headless Chrome, Python, or LibreOffice. SlideBeaver lets you upload a multi-slide `.html` (1–100 slides) or Marp `.md` (up to 60 slides) file in your desktop browser, visually polish text and broken images, and export editable `.pptx`, borderless `16:9 PDF`, or clean single-file HTML locally.

## What This Repository Contains

- `sample-deck.html`: A three-slide, dependency-free multi-slide HTML presentation using semantic `section.slide` containers and inline CSS—ready to test visual editing and PPTX/PDF export in [SlideBeaver](https://www.html-to-pptx.com/).
- `SKILL.md`: An Agent Skill specification for Claude Code, Cursor, Codex, and Gemini CLI that enforces static, SlideBeaver-compatible `1920x1080` HTML slide output (no runtime JS hiding, no unembedded fragile layouts).

## Choosing an HTML to PPT / PPTX Approach

| Approach | PowerPoint Editability | Setup & Runtime | Pre-Export Edits & Broken Images | Complex CSS / Privacy | Pricing & Free Tier |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[SlideBeaver](https://www.html-to-pptx.com/) (Browser Visual Converter)** | Supported text boxes (`<a:t>`), basic shapes & Markdown tables (`<a:tbl>`) remain editable | Zero setup in desktop browser (no Node.js, Python, Chrome CLI, or sign-up) | Click-to-edit copy, Fit text overflow, Check images + 1-click local replace or skip failed/CORS URLs | 100% browser-local (zero server upload) + free borderless `16:9 Save PDF` for dark/complex CSS | Free editing, clean HTML, 16:9 PDF & **1–10 slide editable PPTX**; >10 slides include a **free 3-slide editable `.pptx` preview** or optional one-time Pass from `$2.99` / `CN¥9.9` (no subscription) |
| **Frontend JS / DOM Libraries** | Editable DOM text, shapes & optional vector SVGs (code config required) | npm integration inside a React, Vue, or web codebase | None built-in (requires custom editor UI & CORS handling) | Client-side; `backdrop-filter`, Canvas & font limits apply | Open-source (developer integration time) |
| **Local Headless CLI / Marp CLI** | DOM reconstruction, or flat raster images in default Marp CLI without LibreOffice | Requires local Node.js, Headless Chrome, Python, or LibreOffice | No visual canvas; broken remote URLs fail or render blank | Runs locally; complex CSS still requires screenshot fallback | Open-source (environment maintenance) |
| **Whole-Slide Screenshot to PPT** | 0% editable text (flat slide pictures only) | Manual screenshots or Playwright/Puppeteer script | Bakes typos and broken-image icons into slide pixels | 100% pixel-identical look, not editable in PowerPoint | Free (manual effort or script maintenance) |

### Honest Export Boundaries

SlideBeaver exports a **static OpenXML `.pptx`**. Supported headings, body text, native Markdown tables, and basic shapes remain editable in Microsoft PowerPoint, Google Slides, Apple Keynote, and WPS Office. Scripts and CSS/SMIL animations are excluded, fonts are not embedded (destination machines need compatible fonts), and complex graphics or layered effects may rasterize as images. Always reopen and inspect the downloaded `.pptx` in your target presentation app before presenting.

## Quick Start (4 Steps)

1. Download `sample-deck.html` from this repo—or generate a multi-slide HTML presentation using `SKILL.md` in Claude, ChatGPT, Gemini, Doubao, or Cursor.
2. Open **[SlideBeaver (`https://www.html-to-pptx.com/`)](https://www.html-to-pptx.com/)** in a desktop browser and upload your `.html` or Marp `.md` file.
3. Inspect each slide in the canvas: click to edit text, click **Fit text** for overflow, or run **Check images** to replace/remove broken or CORS-blocked external images.
4. Click **Export PPTX** for an editable PowerPoint file, **Save PDF** for a borderless 16:9 widescreen PDF (dark backgrounds preserved), or export clean self-contained HTML.

## Useful Guides & Resources

- **Main Converter:** [HTML to PowerPoint (`.pptx`) Converter](https://www.html-to-pptx.com/)
- **Visual Editor:** [HTML Presentation Editor Online](https://www.html-to-pptx.com/html-presentation-editor-online)
- **Markdown / Marp Workflow:** [Convert Marp or Markdown (`.md`) Slides to Editable PPTX](https://www.html-to-pptx.com/guides/marp-to-editable-pptx)
- **16:9 PDF Print Workflow:** [Export Claude HTML Slide Artifacts to Borderless 16:9 PDF](https://www.html-to-pptx.com/guides/claude-artifact-to-pdf)
- **Compatibility Log & Repair Exercises:** [HTML to PPTX Troubleshooting & Five-File Compatibility Log](https://www.html-to-pptx.com/guides/html-to-pptx-troubleshooting)
- **Open-Source Presentation Skill Guides:** [HTML Presentation & HTML to PPTX Skills](https://www.html-to-pptx.com/skills)
- **LLM Product Guide:** [SlideBeaver `llms.txt`](https://www.html-to-pptx.com/llms.txt)

## FAQ

- **Does SlideBeaver export editable text or whole-slide screenshots?**
  Supported text boxes, basic shapes, and native tables are exported as editable OpenXML PowerPoint objects rather than flat whole-slide screenshots. Complex graphics may fall back to images.
- **Does it support multi-slide HTML files or only a single page?**
  It supports multi-slide single-file HTML decks (1–100 slides in one `.html` file) as well as Marp / Markdown (`.md`) decks up to 60 slides.
- **Are my presentation files uploaded to a server?**
  No. Parsing, visual editing, image replacement, PDF printing, and `.pptx` generation run locally in your browser without uploading deck contents to a conversion server.
- **How does pricing work for decks longer than 10 slides?**
  Visual editing, broken image repair, clean HTML export, borderless 16:9 PDF export, and full editable PPTX exports for 1–10 slide decks are free with no sign-up. For decks longer than 10 slides, you can download a free 3-slide editable `.pptx` preview first, or unlock full-deck exports (up to 100 slides) with a one-time Single-Deck Pass (`$2.99` / `CN¥9.9` for 48h) or Annual Pro Pass (`$14.90` / `CN¥49` per year, no auto-renewal).

## License

The sample deck and `SKILL.md` in this repository are released under the MIT License.
