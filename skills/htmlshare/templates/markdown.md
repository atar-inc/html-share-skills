# Document Title

A one-line summary of what this document covers. Use this file as a standalone
markdown upload (`htmlshare push ./notes.md /path/notes.md`) or as a
hand-written AI sidecar for an HTML/slide artifact
(`htmlshare push ./report.html /path/report.html --md ./report.md`).

## Overview

Write the same content your humans see in the HTML/slides, but in clean,
linear prose that another AI agent can consume efficiently.

## Key points

- First point — keep items short and concrete.
- Second point — one idea per bullet.
- Third point — link out where useful (see below).

## Status

| Item        | Owner   | Status      |
|-------------|---------|-------------|
| Design      | Alice   | Done        |
| Implementation | Bob  | In progress |
| Review      | Carol   | Not started |

## Example

```ts
export function greet(name: string): string {
  return `Hello, ${name}!`;
}
```

## Reference

- Service viewer: your team's html-share deployment (the `htmlshare push` command prints the viewer URL)
