# Abode

Personal site for Supriya Srivatsa, refactored to a vanilla HTML/CSS/JavaScript app powered by **Vite** and **Bun**.

## Stack

- Vanilla HTML + CSS
- Vite for local dev/build
- Bun for package management and script running

## Getting started

```bash
bun install
bun run dev
```

## Build and preview

```bash
bun run build
bun run preview
```


## Google Analytics

Create a Google Analytics 4 web stream and copy its measurement ID, which starts with `G-`. Set it as a Vite environment variable before running or deploying the site:

```bash
VITE_GA_MEASUREMENT_ID=G-XXXXXXXXXX bun run build
```

For local setup, copy `.env.example` to `.env.local` and replace the placeholder value. If `VITE_GA_MEASUREMENT_ID` is unset, the analytics script is not loaded.

## Project structure

- `index.html` - homepage
- `bookshelf.html` - bookshelf page
- `src/styles.css` - global styles
- `vite.config.js` - multi-page build inputs
- `bookshelf/README.md` - source content area for the bookshelf section
- `blog/posts/*.md` - archived markdown files kept in the repository
- `public/assets` - static assets/icons/images
- `public/_redirects` - Netlify route mapping (`/bookshelf` to `/bookshelf.html`)

## Routes

- `/` - responsive homepage
- `/bookshelf` - bookshelf page
