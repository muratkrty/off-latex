<h1 align="center">off-latex</h1>

<p align="center">
  An offline LaTeX editor for IEEE conference papers, in a single HTML file.<br>
  No install, no server, no network.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshot-dark.png">
    <img src="docs/screenshot-light.png" alt="Outline on the left, LaTeX source in the middle, live two-column IEEE preview on the right" width="820">
  </picture>
</p>

## Quick start

Download the repository and double-click `index.html`. That's it.

The template, bibliography and example figure are embedded in the page, so the file works on its own, with Wi-Fi off.

## Features

- **Live preview**: a paginated, two-column `ieeeconf` page that updates as you type
- **Autocomplete** for commands, environments, and your own `\ref` labels and `\cite` keys
- **Outline and checks**: jump between sections; undefined references and missing citations are listed as you write
- **Insert toolbar**: headings, math, lists, figures, tables, citations and a symbol palette
- **Find and replace**, syntax colours, and source ↔ preview sync
- **BibTeX**: add entries under *Add Bib* and they are formatted in IEEE style
- **Your files stay local**: load a `.tex`, `.bib`, images or a whole folder; save with `Ctrl/Cmd + S`; unsaved drafts are restored on the next visit
- **PDF export** through the browser's print dialog
- **Dark theme** and a distraction-free *Room* mode

Press **?** in the status bar for the keyboard shortcuts.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The editor |
| `root.tex` | Paper source |
| `bibtex-file.bib` | Bibliography database (empty to start) |
| `example-figure.png` | Figure used by the template |
| `ieeeconf.cls` | IEEE conference class, for compiling with LaTeX |

## Compiling the final paper

The preview is a fast approximation of LaTeX, not a TeX engine. For the camera-ready PDF, compile the same files:

```sh
pdflatex root
bibtex   root
pdflatex root
pdflatex root
```

Or upload the folder to Overleaf or PaperPlaza.

## Notes

- Tested in Chrome. Saving in place needs Chrome or Edge; other browsers save as a download.
- Nothing is uploaded. The page makes no network requests.
- Drafts are kept in the browser's local storage and do not include figures.
