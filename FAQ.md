# FAQ

## How do I install dependencies?

```bash
./scripts/install-deps.sh
# or
make install-deps
make doctor
make extract
```

See [`CONTRIBUTING.md`](./CONTRIBUTING.md#local-setup).

## Why do my Dock icons still look stock after apply?

Custom icons often do not refresh while an app is running. Quit the app, run apply again if needed, then refresh Dock caches safely:

```bash
./scripts/refresh-dock.sh
make refresh
```

Never patch files inside `.app/Contents`.

## Why did an app say it was “damaged and can’t be opened”?

That usually means the app bundle was modified or ad-hoc re-signed. This project forbids that. Use `./scripts/poyd revert` or `make revert` for custom icons only; run `make verify` to check signatures, and reinstall the app from the vendor if the signature is already broken.

## Which apps get themed by default?

Prefer Dock apps:

```bash
./scripts/poyd dock
make dock
make list
./scripts/poyd apply <theme> --dock
```

## Can I preview before applying?

```bash
./scripts/poyd apply <theme> --dock --dry-run
./scripts/poyd revert --dry-run --dock
make preview THEME=<theme>
make preview-revert
make apply THEME=<theme>
```

## How do I undo a theme?

```bash
./scripts/poyd revert --dock
make revert
# or
./scripts/poyd revert --only Spotify
```

## Can I theme Slack / Chrome / system apps?

Maybe not. Root-owned, SIP-protected, or locked apps can fail `fileicon set`. Skip them and continue.

## What should generated icons look like?

Logo-only on a transparent background. No square plates, fake squircles, or full-bleed poster art. See [`ART.md`](./ART.md) and [`AGENTS.md`](./AGENTS.md).

## How do I check theme coverage?

```bash
./scripts/poyd missing <theme> --dock
./scripts/theme-coverage.sh <theme> --dock
make missing THEME=<theme>
make coverage THEME=<theme>
make validate THEME=<theme>
```

Generate missing PNGs before apply. Safety: [`SAFETY.md`](./SAFETY.md). Agents: see [`AGENTS.md`](./AGENTS.md#4b-validate-theme-filenames-before-apply) validate step. See [`themes/example/`](./themes/example/) for a documented pack scaffold.

## How do I scaffold a new theme pack?

```bash
./scripts/poyd init-theme "My Theme"   # → themes/my-theme/
make init-theme NAME="My Theme"
make themes
make missing THEME=my-theme
make validate THEME=my-theme
make help   # THEME/NAME guards; see themes/README.md
```

See [`themes/example/`](./themes/example/) and [`themes/README.md`](./themes/README.md) (`make help` for `THEME`/`NAME` guards). Contributors: PRs run [`CLI smoke`](./.github/workflows/cli-smoke.yml) on macOS. Unsafe theming advice: see [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md). For agent-driven prompts (“change my theme to …”), see [`AGENTS.md`](./AGENTS.md).
