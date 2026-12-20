---
status: accepted
---

# aube with paranoid mode for package management

Nominmaxable is a small Vite microsite published to GitHub Pages, with Playwright used only to capture a social preview image. It was on pnpm with Husky, no cooling period and no policy for lifecycle scripts. We moved to [aube](https://aube.jdx.dev/) with strict install-time protections, matching the fleet (progression, countdown, Eventuate).

## Decision

1. **aube as the sole package manager** — native `aube-lock.yaml` (imported from the former `pnpm-lock.yaml`).
2. **`paranoid: true`** in `aube-workspace.yaml` — jailed builds, strict store integrity, and a seven-day minimum release age (aligned with Renovate; see ADR 0002).
3. **Explicit build approval** — lifecycle scripts run only when listed in `allowBuilds`, which is currently empty.
4. **CVE audit in CI** — `aube audit --audit-level moderate --ignore-unfixable` via `./script/audit`, and in `./script/cibuild`.
5. **Version pinning** — `nodejs` and `aube` in `.tool-versions`, `packageManager: "aube@2.11.3"` in `package.json`, and `packageManagerStrictVersion: true`.
6. **Frozen installs in CI** — `aube ci` via `./script/ci-install`, with the aube store cached on `aube-lock.yaml`.
7. **Local tasks** — `mise run bootstrap`, `update`, `update-deps` and `cibuild`; the Husky pre-commit hook runs `aube run precommit`.

## Considered options

**Keep pnpm with Renovate only (rejected)** — the fleet standard is aube plus Renovate, and pnpm does not share the paranoid install story.

**aube without paranoid mode (rejected)** — weaker protection against freshly published malicious packages and unreviewed lifecycle scripts.

## Consequences

- Contributors need [mise](https://mise.jdx.dev/) and run `aube install` or `aube ci`.
- New dependencies with lifecycle scripts need an explicit `allowBuilds` entry before CI passes.
