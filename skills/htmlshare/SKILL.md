---
name: htmlshare
description: Author HTML artifacts (documents or slides) and publish them to html-share for team review. Use when the user wants to share, push, ship, or publish a generated HTML report / plan / deck so teammates can view it in a browser. Trigger on phrases like "share this as an html-share", "push this slide", "publish the report", or any request to upload HTML to the team viewer.
---

# htmlshare skill

This skill wraps the `htmlshare` CLI (an `npx`-installable Node.js tool) that uploads HTML artifacts to the html-share service. The service stores files in Cloudflare R2/D1, sanitizes them on upload, and exposes a sandboxed Web viewer + version history. The service URL is your team's html-share deployment — you set it once via `htmlshare login --server <url>`, and the CLI prints the correct, origin-matched URLs for everything you upload. Don't hardcode a host; copy the URLs the CLI prints.

## When to use

- The user finishes generating an HTML report, plan, or slide deck and wants it on a shareable URL.
- The user says: "push it to html-share", "ship this as a slide", "make a shareable link", "save this in our shared HTML viewer".

## Hard constraints (sanitizer rules — your HTML MUST follow these)

The server-side sanitizer is strict. If you violate any of these, the offending elements are silently stripped — better to follow them up front:

1. **No `<script>` tags. No event handlers** (`onclick=`, `onerror=`, etc.). No `javascript:` / `data:` URLs.
2. **CSS must be inline in a `<style>` block** in `<head>`. **No external `<link rel="stylesheet">`**, no external fonts.
3. **No inline `<svg>`, `<iframe>`, `<form>`, `<object>`, `<embed>`, `<input>`, `<button>`, `<canvas>`**, etc. (Inline `<svg>...</svg>` is stripped — use SVG as a hosted/referenced image via `<img>` instead, see **Images**.)
4. **Images: `<img src>` may point to a service-hosted asset** (`https://.../view/asset/<id>`, uploaded via the CLI) **or any external `https://` URL.** Still no `data:image/...` URIs.
5. **Size limits: 1 MB per single HTML/markdown file**; images up to **5 MB** when uploaded via the CLI. Keep the HTML compact.
6. The HTML/markdown artifact must be self-contained — a single `.html` or `.md` file (images are separate uploads referenced by URL).

## Two file types

### `document` — general HTML report / plan

A normal scrollable HTML page. See `templates/document.html` for a styled starting point. Use this for plans, reports, proposals, status updates.

### `slide` — fixed-canvas slide deck

Slides are authored on a **1280 × 720 px fixed canvas**. The host viewer auto-scales the body to fit any window size. The HTML must follow this structure:

```html
<article class="slides" data-slides-version="1">
  <section class="slide" data-page="1"> ... </section>
  <section class="slide" data-page="2"> ... </section>
</article>
```

CSS requirements for slides:

```css
body { margin: 0; width: 1280px; }
section.slide { width: 1280px; height: 720px; box-sizing: border-box; padding: 64px 88px; }
```

The viewer detects the slide format from `<article class="slides">` and offers a Play mode (arrow keys / fullscreen). See `templates/slide.html` for a fully styled deck.

## Images

The service hosts images (PNG / JPEG / SVG) on R2, so you don't need an external CDN.

1. **Upload** the image — the CLI auto-detects image extensions:

   ```bash
   npx @html-share/cli push ./logo.png /projects/foo/logo.png
   ```

   It prints an **`embed url:`** line such as `https://<your-html-share-host>/view/asset/<id>`.

2. **Reference** that exact URL with a normal `<img>` — copy the `embed url:` the CLI printed (it is origin-correct for your deployment). Works in BOTH documents and slides:

   ```html
   <img src="https://<your-html-share-host>/view/asset/<id>" alt="Logo">
   ```

You may still reference any external `https://` image URL. **No `data:` image URIs.** **SVG only as a hosted/referenced image via `<img src=...>`** — inline `<svg>...</svg>` is stripped. Images may be up to 5 MB.

## Markdown / AI-readable sidecar

Slides and HTML are for **humans**; markdown is the efficient channel for other **AI agents**.

- **Standalone markdown** (`type=markdown`): the viewer renders it as a styled, readable page while preserving the raw markdown for AI consumption.

  ```bash
  npx @html-share/cli push ./notes.md /projects/foo/notes.md
  ```

- **MD sidecar** — when you publish an HTML document or slide deck for humans, attach a hand-written markdown version for AIs with `--md`:

  ```bash
  npx @html-share/cli push ./report.html /projects/foo/report.html --md ./report.md
  ```

  **WRITE THE MARKDOWN YOURSELF.** Do not rely on automated HTML→MD conversion (low quality). Author a clean `.md` conveying the same content. See `templates/markdown.md` for a starting point.

- **Fetch the markdown** later (works for both sidecars and standalone markdown files):

  ```bash
  npx @html-share/cli pull /projects/foo/report.html --md
  ```

## Printing & mobile

- **PDF / print**: the viewer has a "印刷 / PDF" button that prints ONLY the artifact (no service chrome); for slide decks each slide becomes one PDF page. You don't need to do anything special, but keep artifacts print-friendly — **avoid fixed viewport-height (`100vh`) tricks** that break pagination.
- **Mobile**: the viewer is mobile-optimized. For `document` type, prefer **responsive, fluid layouts** (relative widths, wrap-friendly grids) so they read well on phones. Slides keep their fixed 1280×720 canvas and are auto-scaled.

## Workflow

1. **Decide the type**: `document` (scrollable report), `slide` (1280×720 deck), or `markdown` (raw `.md`, see **Markdown**).
2. **Copy the matching template** from `templates/document.html`, `templates/slide.html`, or `templates/markdown.md` and edit it. For HTML, keep the inline `<style>` block; design with what's there or extend it.
3. **Save** to a local path, e.g. `./out/plan.html`.
4. **Upload** using the CLI:

   ```bash
   # First-time auth (one-off, INTERACTIVE — a human runs this, not headless):
   #   `login` prints a verification URL + a short code, opens the browser,
   #   and waits for the human to approve that code (OAuth 2.0 device flow).
   #   The server URL is saved, so later commands need no --server.
   npx @html-share/cli login            # or: login --server <url> --team <id>

   # Push:
   npx @html-share/cli push ./out/plan.html /projects/foo/plan.html -m "first draft"
   ```

   Subsequent pushes to the same remote path bump the version. Use `--base <n>` for optimistic locking when collaborating.

5. **Share the URL** with the team. `htmlshare push` prints the viewer link as a `url:` line (the correct `.../teams/<teamId>/files/<file-id>` path) — share that. You can also list files via `npx @html-share/cli ls`.

## Helpful commands

| | |
|---|---|
| `htmlshare ls [<prefix>]` | List files |
| `htmlshare versions <remote-path>` | Show version history |
| `htmlshare pull <remote-path> [<local>] [--version <n>]` | Download a specific version |
| `htmlshare pull <remote-path> --md` | Fetch the attached/standalone markdown |
| `htmlshare push <local> <remote-path> -m <msg> [--base <n>] [--force]` | Upload HTML/markdown (creates a new version) |
| `htmlshare push <local.md> <remote-path>` | Upload a standalone markdown file (`type=markdown`) |
| `htmlshare push <local.html> <remote-path> --md <local.md>` | Upload HTML/slide + hand-written AI markdown sidecar |
| `htmlshare push <local.png\|.jpg\|.svg> <remote-path>` | Upload an image (prints a `/view/asset/<id>` URL) |

## Anti-patterns

- **Don't** try to include JavaScript "for interactivity" — the sanitizer removes it. Slide navigation is provided by the viewer, not by the slide HTML.
- **Don't** reference external `.css` files or Google Fonts — they will be stripped. Inline everything.
- **Don't** exceed 1 MB for the HTML/markdown file. Images are separate uploads (up to 5 MB each) — push them with `htmlshare push ./img.png /path/img.png` and reference the printed `/view/asset/<id>` URL (or any external https URL), not inline.
- **Don't** ship slides/HTML as the only artifact for an AI audience — attach a hand-written markdown sidecar with `--md`. And **don't** auto-convert HTML→MD; write the markdown yourself.
- **Don't** put the slide DSL (`<article class="slides">`) inside a `document`-type file — the viewer will pick it up as a slide and offer Play mode, which may not be intended.
