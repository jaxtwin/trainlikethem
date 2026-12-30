# trainlikethem

Documented training splits and diets from actors, athletes and bodybuilders. Static site: Netlify serves this repo as-is, with no build command.

## Deploying

Every push to `main` goes live. Open a pull request to get a preview first.

## What's in here

| Path | What it is |
| --- | --- |
| `index.html` | Homepage. **Generated.** |
| `<slug>/index.html` | One page per program and section. **Generated.** |
| `notes/` | Posts. **Generated.** |
| `contact/`, `privacy/`, `404.html` | Plain pages. **Generated.** |
| `programs.js`, `posts.js`, `notes-index.js` | Program and post data. |
| `support.js` | Runtime for the interactive pages. Do not edit. |
| `netlify.toml` | Redirects (including `/go/` affiliate links) and cache headers. |
| `*.webp`, `share.png` | Images. |

Generated pages come from the builder (`trainlikethem-builder.zip`, kept in Drive). Change it there and rebuild, not here.

## Forms

`newsletter` and `contact` are Netlify Forms. Turn on form detection and notifications in the Netlify dashboard.
