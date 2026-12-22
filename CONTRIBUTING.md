# Contributing

Thanks for helping throw a better costume party on the Dock.

## Ground rules

Read [`SAFETY.md`](./SAFETY.md) (required for theme/apply PRs) and the hard rules in [`AGENTS.md`](./AGENTS.md) first. See [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) for community standards.

- **Never** edit files inside an `.app` bundle (no `.icns`, `Assets.car`, `Info.plist`, or `codesign --sign`).
- Apply icons only via `fileicon` / `NSWorkspace.setIcon` custom icons.
- Theme art should be **logo-only** on a transparent background. Pack workflow: [`themes/README.md`](./themes/README.md).

## Local setup

```bash
make install-deps
# or: ./scripts/install-deps.sh
make help  # also at top of README quick start
./scripts/poyd doctor
```

Grant **App Management** to your terminal / Cursor in System Settings → Privacy & Security.

## Suggested change sizes

CI: macOS CLI smoke runs on every PR (see [`.github/workflows/cli-smoke.yml`](./.github/workflows/cli-smoke.yml)).

Prefer small PRs:

1. CLI command or flag
2. Docs / agent instructions
3. Theme scaffolding / tooling (not huge binary dumps unless intentional)


## Make workflow

Run `make help` to see THEME=`/`NAME=` guard messages before scoped targets. Theme pack layout: [`themes/README.md`](./themes/README.md).

```bash
make install-deps
make doctor
make extract
make list
make dock
make status
make verify
make version
make init-theme NAME="My Theme"
make themes
make missing THEME=my-theme
make validate THEME=my-theme
make coverage THEME=my-theme
make preview THEME=my-theme
make preview-revert
make apply THEME=my-theme
make refresh
make revert
```

Use `THEME=<slug>` for theme-scoped targets (`apply`, `preview`, `missing`, `validate`, `coverage`). `make init-theme` requires `NAME="My Theme"`. Make fails fast if `THEME` or `NAME` is missing. See [`AGENTS.md`](./AGENTS.md) for the full Make shortcuts table.

## Theme validation

Before applying or committing a theme pack:

```bash
./scripts/poyd missing <slug> --dock
./scripts/validate-theme.sh <slug>
make missing THEME=<slug>
make validate THEME=<slug>
make coverage THEME=<slug>
```

Fix unknown PNG filenames (must match `./scripts/poyd list`) and generate missing icons.

Before cutting a release, see [`RELEASING.md`](./RELEASING.md) for smoke checks.

## Before you open a PR

- [ ] `./scripts/poyd help` still runs
- [ ] `make help` and `make doctor` still run
- [ ] `make preview-revert` still runs (apply/revert changes) || true
- [ ] You did not write under any `*.app/Contents/`
- [ ] Docs mention new commands if you added any
- [ ] Branch name is descriptive (`cursor/...` is fine)

## Agent-driven themes

If an agent generates icons, keep PNGs under `themes/<slug>/` (see [`themes/example/`](./themes/example/) for a scaffold) with filenames matching `./scripts/poyd list` / `./scripts/poyd dock`. Do not commit `originals/` (gitignored machine backups).

## Shell completion

Run `make install-deps` first (chmod completion scripts).

```bash
source ./scripts/poyd.bash   # bash
source ./scripts/poyd.zsh   # zsh
source ./scripts/poyd.fish  # fish
```
