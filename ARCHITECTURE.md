# Architecture

party-on-your-dock is an **agent-operated CLI**, not a GUI app.

## Components

| Piece | Role |
|-------|------|
| `scripts/poyd.swift` | macOS CLI: list/extract/apply/revert/verify/status/doctor |
| `scripts/validate-theme.sh` | Check theme PNG filenames vs `/Applications` |
| `scripts/theme-coverage.sh` | Dock coverage report for a theme pack |
| `scripts/refresh-dock.sh` | Safe Dock/Finder refresh (no bundle edits) |
| `scripts/poyd.bash` / `.zsh` / `.fish` | Optional shell tab completion |
| `AGENTS.md` | Agent playbook for theme prompts |
| `themes/<slug>/` | Generated logo-only PNG packs |
| `originals/` | Local art references (gitignored) |

## Apply path (safe)

```
themes/<slug>/App.png
        ↓
  fileicon set / NSWorkspace.setIcon
        ↓
  custom icon on Foo.app wrapper
        ↓
  codesign verify (must stay valid)
```

Never write inside `Foo.app/Contents/`.

## Scope

Default target set = **Dock apps** (`poyd dock`, `--dock`). Full `/Applications` is optional.

## Revert path

`poyd revert` clears custom icons via `fileicon rm` — stock bundle icons return. No bundle restore.

## Dock refresh (safe)

After apply, quit themed apps if needed, then:

```bash
./scripts/refresh-dock.sh
```

Clears icon caches and restarts Dock/Finder only — never writes inside `.app/Contents/`.

## Shell completion

Optional tab completion for bash, zsh, and fish — source the matching file under `scripts/` (`make install-deps` chmods them; CI smoke chmods them too). See [`CONTRIBUTING.md`](./CONTRIBUTING.md). Bash, zsh, and fish completion also suggest `--dock`, `--dry-run`, and `--only` for `apply` / `revert`.

## Make shortcuts

[`Makefile`](./Makefile) wraps common flows: `make install-deps`, `make extract`, `make list`, `make dock`, `make init-theme`, `make missing`, `make preview`, `make preview-revert`, `make apply`, `make coverage`, `make refresh`, `make revert`. Theme-scoped targets require `THEME=<slug>` (`make init-theme` uses `NAME="..."`). `make help` prints guard hints for missing `THEME`/`NAME`. CI smoke greps for the `Guards:` line. Theme packs: [`themes/README.md`](./themes/README.md). Safety: [`SAFETY.md`](./SAFETY.md). See [`AGENTS.md`](./AGENTS.md) for the full table.

CI smoke chmods and `test -x`s shell completion scripts, then exercises `make doctor`, `make version`, `make themes`, `make list`, `make dock`, `make status`, `make verify`, `make refresh`, `make revert`, `make extract`, `make install-deps`, `make missing`, `make validate`, `make coverage`, `make preview`, `make preview-revert`, `make apply`, and related targets on every PR (see [`.github/workflows/cli-smoke.yml`](./.github/workflows/cli-smoke.yml)).
