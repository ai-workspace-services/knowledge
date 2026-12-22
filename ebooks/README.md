# XWorkTech E-books Catalog

This directory is the GitOps source for the public `/ebooks/` static page built and published by `shipyard-kit/content-service`.

## Files

- `catalog.json`: Canonical release manifest copied from `shipyard-kit/ebooks` releases (schemaVersion, source repository/commit/release, release version, and book entries with `slug`, `title`, `version`, `readme`, `download`, and `sha256`).
- `README.md` (or optional `index.md`): Optional Markdown introduction rendered above the catalog grid on `/ebooks/`.

## Publishing

Pushing changes under `content/**`, `docs/**`, or `ebooks/**` on `main` triggers `.github/workflows/publish-content-release.yml`, which emits a GitHub `repository_dispatch` event (`content-updated`) to `shipyard-kit/content-service` to rebuild and deploy the Cloudflare Pages bundle (`xworktech-content-pages`) and Worker (`content-service-edge`).
