## Summary
- 

## Why
- 

## Safety Checklist
- [ ] I did **not** edit anything inside any `.app/Contents/` path
- [ ] I did **not** replace `.icns`, `Assets.car`, or `Info.plist`
- [ ] I did **not** use `codesign --sign` / ad-hoc re-signing
- [ ] I read [`SAFETY.md`](../SAFETY.md) when touching theme/apply flow
- [ ] I only used safe custom-icon paths (`fileicon` / `NSWorkspace.setIcon`)
- [ ] I tested `./scripts/poyd help`
- [ ] I tested `make doctor` (or `./scripts/poyd doctor`)
- [ ] I tested `make help` (required if `Makefile` changed; check THEME/NAME guard output)
- [ ] I tested `make install-deps` (if deps/scripts changed)
- [ ] I tested `make status` (if Dock/apply flow changed) || true
- [ ] I tested `make verify` (if Dock/apply flow changed) || true
- [ ] I tested `make refresh` (if Dock/apply flow changed) || true
- [ ] I tested `make revert` (if revert flow changed) || true
- [ ] I tested `make extract` (if extract/originals changed) || true
- [ ] I tested `make themes` (if CLI/Make changed)
- [ ] I tested `make version` (if CLI/Make changed)
- [ ] I tested `make missing THEME=example` (if theme PNGs changed) || true
- [ ] I tested `make validate THEME=example` (if theme PNGs changed) || true
- [ ] I tested `make coverage THEME=example` (if theme PNGs changed) || true
- [ ] I tested `make preview THEME=example` (or `--dry-run`) when touching apply flow
- [ ] I tested `make preview-revert` when touching apply/revert flow || true
- [ ] I updated themes/README.md or themes/example/ when theme docs changed

- [ ] I tested `make apply THEME=example` (if apply changed) || true

## Test Plan
- [ ] CI **CLI smoke** passed (or noted why N/A for docs-only)
- [ ] 

## Scope
- [ ] I followed [`CODE_OF_CONDUCT.md`](../CODE_OF_CONDUCT.md) (especially for safety/conduct in review)
- [ ] This PR is intentionally small and focused
