# Repository Guidelines

## Project structure

This repository contains the Hexo 7 source for Alex Tech Garden and the bundled NexT theme in `themes/next/`. Edit the homepage in `source/home/index.md`, posts in `source/_posts/<category>/`, and site-specific styles in `source/_data/styles.styl`. Put article images in `source/images/<category>/<article>/` and fonts in `source/fonts/`. Hexo hooks live in `scripts/`, and new content templates live in `scaffolds/`. Site and theme settings live in `_config.yml` and `themes/next/_config.yml`.

## Local development and checks

- `npm ci` installs dependencies from the lockfile. Use Node.js 20 to match CI.
- `npm run server` serves the site at `http://localhost:4000/` for local debugging.
- `npm run clean && npm run build` clears Hexo’s cache and regenerates the static site in `public/`.

There is no root test script or site-level coverage requirement. After changes, build the site and preview the affected pages. Check article links and images, and check `/` and `/home/` after routing changes. For layout changes, also preview a narrow viewport. NexT has separate Mocha tests under `themes/next/test/`. With theme dev dependencies installed, run `npm --prefix themes/next test`. Theme lint scripts are `eslint` and `stylint`.

## Style and naming

Use two-space indentation in JavaScript, YAML, and Stylus. Follow the existing CommonJS style in Hexo hooks. Use descriptive Markdown filenames such as `CUDA基础.md`, since the post-title hook derives the displayed title from the filename. Check inbound links when renaming a post because its permalink can change.

## Commits, reviews, and deployment

Use short, imperative commit subjects, such as “Enrich the personal homepage.” In pull requests, summarize the change, list the checks you ran, link relevant issues, and include screenshots for visible layout changes.

The workflow in `.github/workflows/deploy.yml` publishes builds from `main` to `alexw914/alexw914.github.io`. Keep generated files in `public/` out of source commits and store deployment credentials in GitHub Actions secrets.
