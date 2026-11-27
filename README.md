# site

A plain static site for one-sheets and thoughts. There's no build step: what's in this repo is exactly what gets served.

```
index.html          home page: lists one-sheets and thoughts
style.css           all styling (light and dark)
onesheets/          PDFs
thoughts/           one HTML file per thought
thoughts/_template.html   copy this to start a new thought
.nojekyll           tells GitHub Pages to serve files as-is
```

## Add a one-sheet

1. Put the PDF in `onesheets/`.
2. In `index.html`, copy an `<li>` in the One-sheets list, put it at the top, and update the link, title and date.

## Add a thought

1. Copy `thoughts/_template.html` to `thoughts/your-slug.html` and write the post.
2. In `index.html`, add an `<li>` to the Thoughts list, in the same format as the one-sheets, linking to `thoughts/your-slug.html`. Delete the "Nothing yet." line once the first thought is in.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish

Turn on GitHub Pages under the repo's Settings → Pages, with "Deploy from a branch", branch `main`, folder `/ (root)`.
