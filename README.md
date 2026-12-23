# nominmaxable

Reports the longest and shortest parkrun full event names — and nearest-neighbour isolation — by series and country.

[![CI/CD](https://github.com/johnsyweb/nominmaxable/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/johnsyweb/nominmaxable/actions/workflows/ci-cd.yml)
[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-blue.svg)](./LICENSE)

Volunteer-facing utility: it reads a public JSON listing of parkrun events, caches it in the browser for seven days, and offers two analyses (switchable in the UI): **full event name** length extremes, and **nearest-neighbour isolation** ([haversine](https://en.wikipedia.org/wiki/Haversine_formula) distance in kilometres to the nearest other event in the same series, any country). Both are shown per event series, per country, and globally. Event names open a details card (hover, focus, or tap) with curated fields from the feed, a map link, and the event’s parkrun page. Tables are keyboard-sortable; the UI follows the same aubergine/apricot look as [Eventuate](https://www.johnsy.com/eventuate/).

## Getting started

Use the live app at [johnsy.com/nominmaxable](https://www.johnsy.com/nominmaxable/). Open the page, wait for the tables to load, switch between **Full event name lengths** and **Nearest-neighbour isolation**, then sort columns with the header buttons (Enter or Space). Hover or focus an event name (Enter/Space) for a details card with location, an [OpenStreetMap](https://www.openstreetmap.org/) link, and the official event page. Deep-link the isolation view with [`?view=isolation`](https://www.johnsy.com/nominmaxable/?view=isolation); the name-length view is the default (or use `?view=names`).

## Help

Open an [issue](https://github.com/johnsyweb/nominmaxable/issues) on GitHub.

## Maintainers

[Pete Johns](https://www.johnsy.com/) ([@johnsyweb](https://github.com/johnsyweb)). Contributions from parkrun volunteers are welcome. Not affiliated with parkrun Limited.

## Development status

Maintained. Version **1.0.0** (`package.json`).

## Local development

Requires [mise](https://mise.jdx.dev/) (see [`.tool-versions`](./.tool-versions)) and [aube](https://aube.jdx.dev/) (see `packageManager` in `package.json` and [ADR 0001](docs/adr/0001-aube-paranoid-package-manager.md)).

```bash
mise install
aube install
aube exec playwright install chromium   # once, for screenshots only
aube run dev
```

| Script                                                     | Purpose                                                                                                 |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `aube run dev`                                             | Local development server                                                                                |
| `aube run build`                                           | Production build to `dist/` and stamp `sitemap.xml`                                                     |
| `aube run preview`                                         | Preview the production build                                                                            |
| `aube run test:run`                                        | Unit tests (Vitest)                                                                                     |
| `aube run lint` / `aube run typecheck` / `aube run format` | Quality tools                                                                                           |
| `aube run precommit`                                       | Format check, lint, typecheck, build, tests                                                             |
| `aube run screenshots`                                     | Regenerate [`src/public/nominmaxable-social-preview.png`](./src/public/nominmaxable-social-preview.png) |

Husky runs `aube run precommit` on commit (through mise when available). Set `HUSKY=0` in CI.

**Data:** the fetch URL lives in [`src/constants.ts`](./src/constants.ts). The payload is stored in `localStorage` under `parkrun.nominmaxable.events` as `{ v, fetchedAt, body }` for seven days. Quota failures still show freshly downloaded data with a status note; failed refresh with an older cache shows a stale warning; load/parse failures may include a **Details** line. Isolation analysis reads GeoJSON `Point` coordinates (`[longitude, latitude]`); events without valid coordinates are omitted.

**SEO:** [`src/index.html`](./src/index.html) carries canonical, Open Graph, Twitter Card, and JSON-LD tags. The social image is 1200×630 at `src/public/nominmaxable-social-preview.png` (refreshed via `aube run screenshots`).

## Contributing

Use [Conventional Commits](https://www.conventionalcommits.org/). Keep changes small and atomic. Pre-commit must pass format, lint, typecheck, build, and tests.

## Releasing

[CI/CD](.github/workflows/ci-cd.yml) runs on every push, every pull request, and on a schedule (**06:00 UTC Tuesdays**), plus `workflow_dispatch`. It installs tools with mise, installs from the frozen lockfile (`./script/ci-install`, `HUSKY=0`), audits dependencies (`./script/audit`), then runs `aube run precommit`. `mise run cibuild` runs the same sequence locally.

On **push** to `main` and on the scheduled run, `dist/` deploys to **GitHub Pages** (`base: '/nominmaxable/'`). The build rewrites `sitemap.xml` `<lastmod>` to the build date. The primary site is [johnsy.com/nominmaxable](https://www.johnsy.com/nominmaxable/); GitHub Pages is optional if you only publish there.

Dependencies are updated by [Renovate](https://docs.renovatebot.com/) using the shared [johnsyweb/renovate-config](https://github.com/johnsyweb/renovate-config) preset, with access and the `require-ci-clean-build` branch ruleset managed in [johnsyweb/github-infra](https://github.com/johnsyweb/github-infra). The ruleset requires `renovate-verify` and `ci`. The `aube-lock` workflow regenerates `aube-lock.yaml` and runs `./script/cibuild` on Renovate branches; for other pull requests the `renovate-verify` job in `ci-cd.yml` passes once `ci` succeeds (see [ADR 0002](docs/adr/0002-renovate-for-dependency-updates.md)). Run `mise run update-deps` to bump within the ranges in `package.json` locally.

## Licence

[MIT](./LICENSE).

## Dependency audit

Dependencies are audited on every pull request and push to `main`, and weekly by the [`aube-audit`](.github/workflows/aube-audit.yml) workflow.
