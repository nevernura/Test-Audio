# How Sound Works — interactive tutorial

A guided, step-by-step web tutorial on audio processing. One page per concept,
each with an interactive visual.

## Run it locally
Just open `index.html` in a browser (double-click works for most browsers,
since the scripts load as classic `<script>` tags, not ES modules).
An internet connection is needed for fonts and the KaTeX math renderer (both via CDN).

## Project structure
```
index.html            markup + ordered <script> tags
css/styles.css        all styling
js/helpers.js         shared utilities (TAU, el, fitCanvas, drawStageTitle,
                      palette, ac(), and the global STEPS list) — loads first
js/steps/01-intro.js  one file PER PAGE: the visual + that page's content,
   ...                each registers itself with STEPS.push({...})
js/steps/09-gallery.js
js/app.js             navigation shell (build pages, render, next/back) — loads last
```
To add a page: copy a file in `js/steps/`, write its `XxxViz()` and
`STEPS.push({...})`, and add one `<script>` line in `index.html`.

## Share it with your audience (free static hosting)
- **Netlify Drop** — go to app.netlify.com/drop and drag this folder in; you get a public link instantly.
- **GitHub Pages** — push the folder to a repo, then Settings → Pages → deploy from the main branch.
- **Vercel** — `vercel` in this folder, or import the repo.
No server or backend required — it's all static files.
