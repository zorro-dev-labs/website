# Zorro Labs website

Plain static site: HTML + one CSS file, no build step, no JavaScript, no trackers. Fonts (Space Grotesk, SIL OFL) are self-hosted.

```
index.html      home: hero, tools, how we build
privacy.html    site privacy note + links to each tool's own policy
404.html        not-found page (GitHub Pages picks it up automatically)
assets/         style.css, logo, favicons, fonts
CNAME           custom domain for GitHub Pages
.nojekyll       tells GitHub Pages to serve files as-is
```

## Hosting

Published with GitHub Pages from `main` (root) at https://zorrolabs.dev. The `CNAME` file holds the custom domain.
Every push to `main` redeploys the site.

## Adding a tool

Copy one `<article class="card">` block in `index.html`, and add its privacy policy link to `privacy.html`.
