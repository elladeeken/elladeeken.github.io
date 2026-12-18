# elladeeken.com

Personal academic website at https://elladeeken.com. Plain HTML/CSS, served by GitHub Pages — no build step.

- `index.html` — all content (about, research, teaching)
- `style.css` — styling (accent color is `--accent` at the top)
- `files/` — headshot (`headshot.jpg`), CV (`Deeken_CV.pdf`), paper PDFs

## Editing
Edit `index.html`, then:

```bash
git add -A && git commit -m "Update site" && git push
```

The live site updates in about a minute.

## Adding a paper
Copy an existing `<div class="paper">` block. For links and a click-to-open abstract:

```html
<div class="paper">
  <p class="paper-title"><a href="files/paper.pdf">Paper Title</a></p>
  <p class="meta">with Coauthor Name</p>
  <details><summary class="pill">Abstract</summary><p>Abstract text…</p></details>
  <a class="pill" href="files/paper.pdf">PDF</a>
  <a class="pill" href="https://...">Slides</a>
</div>
```

## After changing style.css
Bump the `?v=` date on the `style.css` link in `index.html` (e.g. `style.css?v=2027-01-05`) so browsers fetch the new version instead of a cached one.

## Changing colors
All colors are set at the top of `style.css` (`:root { ... }`).

## Preview locally
```bash
python3 -m http.server 8765 --directory ~/elladeeken.com
```
Then open http://127.0.0.1:8765
