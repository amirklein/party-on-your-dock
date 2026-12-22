# party-on-your-dock

Theme your Mac Dock like a costume party. Open this repo in **Cursor**, **Codex**, or **Claude Code**, say something like:

> Change my theme to Nintendo 64

…and the agent restyles your app icons and applies them.

## Quick start

New contributors: run `make help` first for THEME/NAME guard hints and target examples.

```bash
./scripts/install-deps.sh              # fileicon + executable scripts
./scripts/poyd extract                    # art-reference PNGs → originals/
./scripts/poyd init-theme "Nintendo 64"   # → themes/n64/
# agent generates logo-only themes/<slug>/*.png from your prompt
./scripts/poyd missing n64 --dock         # coverage check
./scripts/validate-theme.sh n64            # filename check
./scripts/poyd apply n64                  # safe custom icons only
./scripts/poyd themes                     # list packs
./scripts/poyd revert                     # clear custom icons → stock
```

Or via Make:

```bash
make help
make install-deps
make extract
make init-theme NAME="Nintendo 64"
make dock
make list
make status
make doctor
make version
make themes
make verify
make missing THEME=n64
make validate THEME=n64
make apply THEME=n64
make coverage THEME=n64
make refresh
make preview THEME=n64
make preview-revert
make revert
```

## How it works

1. **Extract** — PNG renders under `originals/` (local only, for AI reference).
2. **Restyle** — agent generates **logo-only** transparent PNGs into `themes/<slug>/`.
3. **Apply** — `fileicon` custom icons on the `.app` (never edits files inside the bundle).

Agents: read [`AGENTS.md`](./AGENTS.md) and [`SAFETY.md`](./SAFETY.md) — no bundle surgery, logo-only art, easy revert. See also [`ART.md`](./ART.md) (icon rules) and [`ARCHITECTURE.md`](./ARCHITECTURE.md) (how apply works).

Want to contribute? See [`CONTRIBUTING.md`](./CONTRIBUTING.md). PRs run macOS **CLI smoke** (`.github/workflows/cli-smoke.yml`). Release checklist: [`RELEASING.md`](./RELEASING.md).

Theme packs: [`themes/README.md`](./themes/README.md). Example scaffold: [`themes/example/`](./themes/example/).

Common questions: [`FAQ.md`](./FAQ.md). Theme prompts with agents: [`AGENTS.md`](./AGENTS.md).

## Requirements

- macOS
- Swift (ships with Xcode / CLT)
- [`fileicon`](https://github.com/mklement0/fileicon) (`brew install fileicon`)
- **App Management** permission for your agent app (System Settings → Privacy & Security)

Shell completion (optional): run `make install-deps`, then see [`CONTRIBUTING.md`](./CONTRIBUTING.md#shell-completion) to `source` bash/zsh/fish scripts.

## Safety

`./scripts/poyd verify` / `make verify` check code signatures. Apply/revert never modify files inside `.app/Contents`.

## Changelog

See [`CHANGELOG.md`](./CHANGELOG.md).

## Security

See [`SECURITY.md`](./SECURITY.md) for vulnerability reporting and hard security boundaries.

## Community

Theme pack authors: [`themes/README.md`](./themes/README.md). PRs run macOS [`CLI smoke`](./.github/workflows/cli-smoke.yml).

See [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) (include CI failures when reporting unsafe theming).

## License

MIT
