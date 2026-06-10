# DiGSeg.github.io

Project page for **DiGSeg** — paper: https://arxiv.org/abs/2604.24575

Single-file static site (`index.html`). Distinct dark/violet visual style.
Everything is a placeholder marked `TODO` — just fill in text and drop in images.

## Sections & what to fill in

| Section | Anchor | What |
| --- | --- | --- |
| Nav | top bar | Logo + name (links auto-scroll) |
| Hero | `#top` | Logo, title, tagline, author line, Paper/Code/Dataset buttons |
| Overview | `#overview` | 3 numbered feature cards, teaser figure, abstract |
| Method | `#method` | Architecture / pipeline figure + caption |
| Capabilities | `#capabilities` | Before/after **drag slider** + **tabbed gallery** of hover cards |
| Gallery | `#gallery` | Any number of extra result images (masonry columns) |
| Results | `#results` | **Horizontal** animated bar charts |
| Authors | `#authors` | Author chips, acknowledgements, BibTeX |

## Display formats (changed from the reference)

- **Capabilities** uses **tabs** (one per task) instead of a carousel, plus a draggable
  **before/after comparison slider** at the top.
- **Results** use **horizontal** bars (animate on scroll) instead of vertical bars.
- New **Method** figure block and a **Gallery** masonry section for extra images.
- Dark gradient hero, indigo→violet→pink accent, Space Grotesk + Inter fonts.

## Images

```
files/images/
  logo.png                 # hero + nav logo / favicon
  affiliation_logo.png     # footer logo
  teaser.png               # overview teaser figure
  method.png               # architecture / pipeline diagram
  compare/
    input.jpg              # before (input) for the compare slider
    pred.png               # after (prediction) for the compare slider
  task1/ task2/ task3/     # capability tabs — one folder per task
    exN_in.jpg             # input (shown by default)
    exN_out.png            # prediction (revealed on hover / tap)
  gallery/
    g1.jpg ... g6.jpg      # extra qualitative results (add as many as you like)
```

Cards use `object-fit: cover` (4:3), so input/prediction pairs need not match
aspect ratio exactly. The compare slider is 16:9.

## Horizontal bar cheatsheet

- `data-width="82%"` sets the bar length. Normalize so the best bar is ~95–100%.
- `.hbar-val` is the printed number (independent of width).
- Fill colors: default gray, `.second` darker, `.ours` gradient (your method),
  `.faded` hatched (non-comparable). Add class `ours` on the `.hbar` row to also
  highlight its name + value.

## Preview locally

```bash
cd DiGSeg.github.io
python3 -m http.server 8000   # open http://localhost:8000
```

## Deploy (GitHub Pages)

Push to a repo named `DiGSeg.github.io` (or enable Pages on any repo) →
Settings → Pages → Deploy from branch → root.
