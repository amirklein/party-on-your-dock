# Support

## Self-serve

1. [`FAQ.md`](./FAQ.md) — Dock refresh, Gatekeeper, revert
2. [`SAFETY.md`](./SAFETY.md) — read before apply or theme pack PRs
3. [`AGENTS.md`](./AGENTS.md) — agent workflow for theme prompts
4. [`themes/README.md`](./themes/README.md) — theme pack layout (`make help` guards)
4b. [`themes/example/`](./themes/example/) — documented example scaffold
5. [`CONTRIBUTING.md`](./CONTRIBUTING.md#make-workflow) — Make workflow for theme packs (`make themes` lists packs)
6. `./scripts/install-deps.sh` or `make install-deps` — Homebrew fileicon + script permissions
7. `./scripts/poyd doctor` or `make doctor` — local setup checks
7b. `make help` — CLI + Make target list with THEME/NAME guard hints (README quick start)
8. `make list` / `make dock` — list apps before theming
8b. `make extract` — backup Dock icon renders to `originals/` (local)
9. [`RELEASING.md`](./RELEASING.md) — release smoke checklist (`cli-smoke.yml` on PRs)
10. `./scripts/refresh-dock.sh` or `make refresh` — safe Dock refresh (no bundle edits)
11. `make revert` — clear custom icons (Dock)
12. `make coverage THEME=<slug>` — Dock coverage before apply
13. [`CONTRIBUTING.md` — shell completion](./CONTRIBUTING.md#shell-completion) (optional bash/zsh/fish)
14. `make apply THEME=<slug>` — safe custom icons (Dock); preview with `make preview` / `make preview-revert` first

15. [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) — reporting unsafe theming advice (mention CLI smoke failures)

## Bugs / features

Use the GitHub issue templates:

- Bug report — include the exact `./scripts/poyd …` command and output
- Feature request — must remain possible without editing `.app/Contents`

## Security

See [`SECURITY.md`](./SECURITY.md). Do not post signing-break repro steps that require bundle surgery in public issues if a private report is more appropriate.
