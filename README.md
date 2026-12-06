# weavIntelli

Official company website for **Shenzhen WeavIntelli Software Co., Ltd.（深圳织慧软件有限公司）**, built with [Bun](https://bun.sh) and deployed to GitHub Pages.

## Project Structure

```text
.
├── .github/workflows/pages.yml  # GitHub Pages build and deploy workflow
├── index.html                   # Bilingual (EN / zh-CN) company page
├── logo.png                     # Brand mark (1024x1024 PNG)
├── package.json                 # Bun dev and build scripts
└── styles.css                   # Page typography and layout styles
```

## Prerequisites

- [Bun](https://bun.sh) `1.4.5` or later (no npm dependencies required)

## Development

Start the local development server with hot reload:

```sh
bun run dev
```

## Build

Build the production static site into `dist/`:

```sh
bun run build
```

The build uses `bun build ./index.html --production --outdir=dist --asset-naming '[name].[ext]'`, minifying assets while keeping `logo.png` at a stable `/logo.png` path.

## Deployment

Pushes to `main` (and manual `workflow_dispatch` runs) trigger [`.github/workflows/pages.yml`](.github/workflows/pages.yml), which builds `dist/` with Bun `1.4.5` on `ubuntu-26.04` and publishes the artifact to GitHub Pages.

## Contact & Trademarks

- **Email:** `hello@weavin.cn`
- **Trademarks:** `weavIntelli®` and `织英®` are registered trademarks of Shenzhen WeavIntelli Software Co., Ltd. (D-U-N-S 979651765). All rights reserved.
