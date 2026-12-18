# bhargavbhushanmishra.com.np

Personal website of Bhargav Bhushan Mishra.

The site is plain HTML and CSS: no framework, no build step, no JavaScript.

## Files

| File | What it is |
| --- | --- |
| `public/index.html` | The whole page: Home, About, Experience, Projects and Contact |
| `public/style.css` | All styling. Colours are the variables at the top; the second block is the dark theme |
| `public/favicon.svg` | The browser tab icon |
| `wrangler.jsonc` | Cloudflare Workers settings: serves everything in `public/` as static files |

## Editing

- **Add an experience:** in `index.html`, copy the `<article class="entry">` block under Experience and change the text.
- **Add a project:** under Projects, delete the "No projects listed yet." line and add an `<article class="entry">` block. A commented example sits right below that line.
- **Add a new section:** copy a `<section>` (with a new `id`) and add a matching link to the list in `<nav class="sidebar">`.
- **Change colours:** edit the variables at the top of `style.css`.

To preview, open `public/index.html` in a browser.

## Deployment

Cloudflare Workers deploys the site from this repository using `wrangler.jsonc`. Changes merged into `main` go live after Cloudflare's build finishes.
