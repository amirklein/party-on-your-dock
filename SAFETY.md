# Safety: never break apps when theming icons

Incident (Aug 2026): replacing `Contents/Resources/*.icns` and running `codesign --sign -` made apps show **“damaged and can’t be opened”** and broke signed features (e.g. ChatGPT connectors).

## Guarantees

| Allowed | Forbidden |
|--------|-----------|
| `fileicon set` / `NSWorkspace.setIcon` custom icons on the `.app` | Writing inside `Foo.app/Contents/` |
| `fileicon rm` / clear custom icon (`poyd revert`) | Replacing `.icns`, `Assets.car`, `Info.plist` |
| PNG theme packs under `themes/` | `codesign --force --sign -` / ad-hoc resign |
| Art-reference PNGs under `originals/` | “Fixing” Dock visibility by patching the bundle |

## Agent / CLI contract

- [`AGENTS.md`](./AGENTS.md) hard rules — agents must refuse bundle surgery.
- [`.cursor/rules/party-on-your-dock.mdc`](./.cursor/rules/party-on-your-dock.mdc) — always-on Cursor rule.
- `./scripts/poyd doctor` / `make doctor` — local setup checks before apply
- `./scripts/poyd apply` — custom icons only; dry-run with `make preview THEME=<slug>` first; rolls back if `codesign --verify` flips from valid → invalid.
- `./scripts/poyd verify` — report apps with broken signatures (`make verify`; also exercised in PR [**CLI smoke**](./.github/workflows/cli-smoke.yml)).
- `./scripts/poyd revert` — clears custom icons only (`make revert`) (does **not** re-glue `originals/*.png`).

If the Dock still shows stock icons while apps are running, quit the app, then run `./scripts/refresh-dock.sh` or `make refresh` (safe cache clear + Dock/Finder restart) — **do not** escalate to bundle edits.

Theme packs: [`themes/README.md`](./themes/README.md). Logo-only art: [`ART.md`](./ART.md). Report unsafe modification suggestions via [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md).
