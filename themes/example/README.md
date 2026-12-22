# example

Pack layout: [`../README.md`](../README.md).

Documented **example theme pack** — no bundled PNGs. Copy this folder as a starting point:

```bash
make extract   # optional: refresh originals/ references
make init-theme NAME="My Theme"
# or: cp -R themes/example themes/my-theme
# generate logo-only transparent PNGs named like ./scripts/poyd dock apps
```

Run `make help` from the repo root for `THEME=<slug>` / `NAME="..."` guard messages.

Workflow:

```bash
./scripts/poyd missing my-theme --dock
# Makefile: see themes/README.md; Or: make missing THEME=my-theme && make validate THEME=my-theme && make preview THEME=my-theme
./scripts/validate-theme.sh my-theme
./scripts/theme-coverage.sh my-theme --dock
./scripts/poyd apply my-theme --dock --dry-run
./scripts/poyd revert --dock --dry-run
./scripts/poyd apply my-theme --dock
./scripts/refresh-dock.sh
```

Coverage: [`FAQ.md`](../../FAQ.md#how-do-i-check-theme-coverage). Art rules: [`ART.md`](../../ART.md) — logo only, transparent background.

Make: `make missing THEME=my-theme`, `make validate THEME=my-theme`, `make coverage THEME=my-theme`, `make preview THEME=my-theme`, `make preview-revert`, `make apply THEME=my-theme`, `make refresh`, `make revert`.

See [`SAFETY.md`](../../SAFETY.md) and [`ART.md`](../../ART.md). Contributors: PRs run [CLI smoke](../../.github/workflows/cli-smoke.yml) on macOS.
