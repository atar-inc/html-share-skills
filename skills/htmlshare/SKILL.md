---
name: htmlshare
description: Author HTML artifacts (documents or slides) and publish them to html-share for team review. Use when the user wants to share, push, ship, or publish a generated HTML report / plan / deck so teammates can view it in a browser. Trigger on phrases like "share this as an html-share", "push this slide", "publish the report", or any request to upload HTML to the team viewer.
---

# htmlshare skill

This skill wraps the `htmlshare` CLI (an `npx`-installable Node.js tool) that uploads HTML artifacts to the html-share service. The service stores files in Cloudflare R2/D1, sanitizes them on upload, and exposes a sandboxed Web viewer + version history at `https://html-share.dwon.workers.dev`.

## When to use

- The user finishes generating an HTML report, plan, or slide deck and wants it on a shareable URL.
- The user says: "push it to html-share", "ship this as a slide", "make a shareable link", "save this in our shared HTML viewer".

## Hard constraints (sanitizer rules — your HTML MUST follow these)

The server-side sanitizer is strict. If you violate any of these, the offending elements are silently stripped — better to follow them up front:

1. **No `<script>` tags. No event handlers** (`onclick=`, `onerror=`, etc.). No `javascript:` / `data:` URLs.
2. **CSS must be inline in a `<style>` block** in `<head>`. **No external `<link rel="stylesheet">`**, no external fonts.
3. **No `<iframe>`, `<form>`, `<object>`, `<embed>`, `<input>`, `<button>`, `<svg>`, `<canvas>`**, etc.
4. **Images must be `https://` URLs only**. No `data:image/...` URIs.
5. **File size limit: 1 MB.** Keep the HTML compact.
6. The file must be self-contained — a single `.html` file.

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

## Workflow

1. **Decide the type**: `document` (scrollable report) or `slide` (1280×720 deck).
2. **Copy the matching template** from `templates/document.html` or `templates/slide.html` and edit it. Keep the inline `<style>` block; design with what's there or extend it.
3. **Save** to a local path, e.g. `./out/plan.html`.
4. **Upload** using the CLI:

   ```bash
   # First-time auth (one-off):
   npx @html-share/cli login --server https://html-share.dwon.workers.dev --token <TOKEN>

   # Push:
   npx @html-share/cli push ./out/plan.html /projects/foo/plan.html -m "first draft"
   ```

   Subsequent pushes to the same remote path bump the version. Use `--base <n>` for optimistic locking when collaborating.

5. **Share the URL** with the team. The path on Web is `https://html-share.dwon.workers.dev/files/<file-id>`. You can find the file id via `npx @html-share/cli ls`.

## Helpful commands

| | |
|---|---|
| `htmlshare ls [<prefix>]` | List files |
| `htmlshare versions <remote-path>` | Show version history |
| `htmlshare pull <remote-path> [<local>] [--version <n>]` | Download a specific version |
| `htmlshare push <local> <remote-path> -m <msg> [--base <n>] [--force]` | Upload (creates a new version) |

## Anti-patterns

- **Don't** try to include JavaScript "for interactivity" — the sanitizer removes it. Slide navigation is provided by the viewer, not by the slide HTML.
- **Don't** reference external `.css` files or Google Fonts — they will be stripped. Inline everything.
- **Don't** exceed 1 MB. If you have lots of images, host them on a CDN (https only) and reference by URL.
- **Don't** put the slide DSL (`<article class="slides">`) inside a `document`-type file — the viewer will pick it up as a slide and offer Play mode, which may not be intended.
