# Harfi website

Static site for the Harfi app («Harfi: English from zero»), published with GitHub Pages from the `main` branch.

Pages: home (store links), Privacy Policy, Terms of Use — in English, Arabic, Persian, Urdu, Bengali and Ukrainian.

## Editing texts

All texts live in `src/i18n/<language>.json` (English is `en.json`, the source for translations).
Shared values — contact email, data controller, store links, the site address and the language list — are in `src/site.json`.

After changing any of them, rebuild the HTML:

```sh
node tools/build.mjs
```

and commit both the JSON and the generated `*.html` files (GitHub Pages serves the HTML as is, there is no build step on GitHub).

## Layout

- English pages are in the root (`index.html`, `privacy.html`, `terms.html`) — the app links to them.
- Other languages are in folders: `ar/`, `fa/`, `ur/` (right-to-left), `bn/`, `uk/`.
- On the first visit to an English page, `js/site.js` switches to the browser's language if the site has it; the language picker remembers the choice.
- When store links are set in `src/site.json`, phones are sent to the matching store automatically.

## Publishing

1. Create a GitHub repository and push this folder to its `main` branch.
2. Settings → Pages → Build and deployment: «Deploy from a branch», `main`, `/ (root)`.
3. Put the resulting address into `baseUrl` in `src/site.json` (with the trailing slash), rebuild and push again.

Fonts (OFL-1.1, licences in `fonts/`): Andika, Noto Sans Arabic, Vazirmatn, Noto Nastaliq Urdu, Noto Sans Bengali — the same as in the app.
