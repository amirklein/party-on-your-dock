# Releasing

party-on-your-dock is currently versioned lightly via `./scripts/poyd version`.

## Checklist

1. Update `poydVersion` in `scripts/poyd.swift` if needed
2. Update [`CHANGELOG.md`](./CHANGELOG.md) under `[Unreleased]` → a dated section
3. Run local smoke:
   ```bash
   ./scripts/poyd doctor
   ./scripts/poyd version
   ./scripts/poyd themes
   ./scripts/poyd status --dock
   make help   # confirms THEME=/NAME= guard messages (see README quick start)
   make install-deps
   make extract || true
   make doctor
   make version
   make themes   # pack layout: themes/README.md
   make list | head -5
   make dock || true
   make status || true
   make verify || true
   make refresh || true
   make revert || true
   make preview THEME=example || true
   make preview-revert || true
   make coverage THEME=example || true
   make init-theme NAME="release smoke theme" || true
   make missing THEME=example || true
   make validate THEME=example || true
   make apply THEME=example || true
   make verify || true
   # optional: source ./scripts/poyd.bash (see CONTRIBUTING#shell-completion)
   ```
4. Open a PR; confirm [**CLI smoke**](./.github/workflows/cli-smoke.yml) is green
5. Merge to `main` (community: [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md))

## Safety reminder

Re-read [`SAFETY.md`](./SAFETY.md) and [`themes/README.md`](./themes/README.md) before shipping theme packs.

Releases must never introduce bundle edits (`.icns` / `Assets.car` / resign). See [`SAFETY.md`](./SAFETY.md).
