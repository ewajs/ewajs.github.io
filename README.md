# Ezequiel Wajs — personal site

Minimal personal/professional site built with [Astro](https://astro.build/).

## Run locally

Check .nvmrc for node version.

```bash
npm install
npm run dev
```

Astro will print a local URL, usually `http://localhost:4321`.

## Build

```bash
npm run build
```

The static site is generated in `dist/`.

The English site lives at `/` and the Spanish version at `/es/`. The language
control switches between them, and the dark/light preference is saved in the
browser.

## Deploy to GitHub Pages

1. Create a GitHub repository and push this project to the `master` branch.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions**.
4. Push to `master`. The included workflow will build and deploy the site.

### If the repo is `ewajs.github.io`

The current `astro.config.mjs` is already correct.

### If the repo has another name

For example, `personal-site`, edit `astro.config.mjs`:

```js
export default defineConfig({
  site: 'https://ewajs.github.io',
  base: '/personal-site',
});
```

## Where to edit things

Almost everything is intentionally in two files:

- `src/pages/index.astro` — content and HTML structure
- `src/styles/global.css` — visual design

There is no React, Tailwind, database or client-side JavaScript.

## Before publishing

- Verify the GitHub and LinkedIn URLs.
- Review the copy for anything confidential, especially the WNS section.
- Add a custom domain later only if you want one; it is not necessary for v1.
