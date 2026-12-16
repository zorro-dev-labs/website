# Zorro Labs website

Plain static site: HTML + one CSS file, no build step, no JavaScript, no trackers. Fonts (Space Grotesk, SIL OFL) are self-hosted.

```
index.html      home: hero, tools, how we build
privacy.html    privacy page template (app and extension stores ask for one)
404.html        not-found page (GitHub Pages picks it up automatically)
assets/         style.css, logo, favicons, fonts
CNAME           custom domain for GitHub Pages
.nojekyll       tells GitHub Pages to serve files as-is
```

## Before publishing

Search for `[` and fill in every placeholder: `[YOUR EMAIL]`, `[DATE]`, the legal entity and the privacy details. The privacy page is a starting structure, not legal text.

## Hosting

Published with GitHub Pages from `main` (root) at https://zorrolabs.dev. The `CNAME` file holds the custom domain.
Every push to `main` redeploys the site.

## Adding a tool

Copy one `<article class="card">` block in `index.html`. When it launches, swap the tag for
`<span class="tag live">Available</span>` and add `<a class="btn" href="[LINK]">Get it</a>` inside `.meta`.
