# Social simulations

A collection of interactive stories and simulations exploring social situations,
choices, and their consequences.

## Files

- `index.html` is the collection's home page.
- `friday-rumour.html` is the first simulation, copied unchanged from the supplied HTML.

The home page has no external dependencies. The Friday rumour loads fonts from
Google Fonts and includes system font fallbacks.

## Publish with GitHub Pages

1. Create a public repository named `social-simulations`.
2. Upload `index.html` and `friday-rumour.html` directly into the repository root.
   You can also upload this README. Do not upload the ZIP as the website.
3. Commit the files to `main`.
4. Open Settings → Pages.
5. Select Deploy from a branch, branch `main`, folder `/ (root)`, then Save.
6. Once deployment finishes, use the Visit site link on the Pages settings page.

The collection will be at `https://YOUR-USERNAME.github.io/social-simulations/`.
The first simulation will be at
`https://YOUR-USERNAME.github.io/social-simulations/friday-rumour.html`.

## Add another simulation

1. Give the new HTML file a unique, lowercase name with hyphens, for example
   `group-decisions.html`.
2. Upload it alongside `index.html`. If it references separate images, scripts,
   or styles, upload those assets too and preserve their relative paths.
3. In `index.html`, copy the existing `<article>` block and update its title,
   description, link, and unique heading ID. Update the available count.
4. Commit the changes. GitHub Pages will publish the update.

Existing simulation filenames should stay the same when updating their contents
so that shared links continue to work.
