# htmlshare skill

A skill for AI agents (Claude Code, etc.) that publishes generated HTML artifacts to the [html-share](https://html-share.dwon.workers.dev) service.

## Layout

```
skills/htmlshare/
├── SKILL.md                  # skill instructions consumed by the agent runtime
├── templates/
│   ├── document.html         # rich starter for general HTML reports
│   ├── slide.html            # 1280x720 fixed-canvas slide deck
│   └── markdown.md           # starter for a standalone .md or an AI sidecar
└── README.md                 # this file
```

## Install (for `vercel-labs/skills`-style runtimes)

Copy the `skills/htmlshare/` directory into the host repo's skills root (typically `skills/` or `.skills/`). The agent will discover `SKILL.md` and use it whenever the user asks to share / publish / push an HTML artifact.

## What the agent does

1. Reads `SKILL.md` for the sanitizer rules and slide canvas convention.
2. Copies one of the `templates/*.html` as a starting point.
3. Fills it in with the user's content.
4. Uploads via `npx @html-share/cli push <local> <remote-path>`.

## Related

- CLI: `npx @html-share/cli` (also ships the same templates via `htmlshare init`).
- Service: https://html-share.dwon.workers.dev
