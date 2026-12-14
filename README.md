# TRACE project page

Static page for *TRACE: Test-Time Resampling of Actions with Critic Energy* (KDD 2027).

- `index.html` — the whole page (no build step, no external assets)
- `static/trace.pdf` — extended version of the paper
- `static/*.png` — figures

## Publish with GitHub Pages

1. Create a new **public** repository on GitHub (e.g. `trace-project`).
2. From this folder:

   ```bash
   git init -b main
   git add .
   git commit -m "Project page"
   git remote add origin git@github.com:<user>/trace-project.git
   git push -u origin main
   ```

3. On GitHub: **Settings → Pages → Build and deployment → Deploy from a branch**, branch `main`, folder `/ (root)`.
   The page appears at `https://<user>.github.io/trace-project/` within a minute or two.

## Updating the PDF

From the paper repository, run `python3 tools/make_arxiv.py`, then copy
`arxiv-preview.pdf` to `static/trace.pdf` here and push.
