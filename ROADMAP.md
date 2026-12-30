# Roadmap

Near-term ideas for party-on-your-dock. None of these require editing app bundles.

## Next

- [ ] CHANGELOG: batch #392-397 follow-up
- [ ] ARCHITECTURE: CODE_OF_CONDUCT contributor note
- [ ] install-deps: CoC link in Next echo

## Shipped

- [x] `poyd missing <theme>` — list Dock apps without a theme PNG
- [x] Theme pack validation script (`scripts/validate-theme.sh`)
- [x] Optional dry-run for apply/revert (`--dry-run`)
- [x] Keep `make` targets in sync with new CLI commands
- [x] Per-theme coverage report (`scripts/theme-coverage.sh`)
- [x] Safer Dock refresh helpers (`scripts/refresh-dock.sh`)
- [x] Example logo-only theme pack (`themes/example/`)
- [x] Full Make workflow (preview, apply, coverage, init-theme, guards)
- [x] CI smoke (doctor, missing, init-theme, validate, coverage, preview)
- [x] Fish/bash/zsh shell completion (flag hints)
- [x] Docs batch: FAQ/AGENTS/ART/themes init-theme, CHANGELOG NAME guard, RELEASING missing
- [x] README / CONTRIBUTING / SUPPORT links to RELEASING and Make workflow
- [x] PR template `make help` / `make preview` checks
- [x] Makefile help examples for THEME/NAME
- [x] Batch #137-145: ROADMAP/CHANGELOG batch, CI chmod helpers + make themes, RELEASING/FAQ validate, install-deps make help, ARCHITECTURE CI note, PR template validate
- [x] Batch #146-155: make themes/version docs, CI make version, AGENTS/ARCHITECTURE/CONTRIBUTING/SUPPORT/PR template
- [x] Batch #156-159: ROADMAP/CHANGELOG batch, RELEASING make version, FAQ make themes
- [x] Batch #160-169: CI make install-deps, Makefile help themes/version, PR template make version, README/CONTRIBUTING/AGENTS/ARCHITECTURE/RELEASING
- [x] Batch #179-188: make status/verify CI, list/dock docs, CONTRIBUTING/SUPPORT/RELEASING, themes/example Make workflow
- [x] Batch #189-196: make refresh CI, RELEASING status/verify/refresh, FAQ/themes README/Makefile/PR template
- [x] Batch #197-204: make revert CI, README/FAQ revert, Makefile refresh/revert, ARCHITECTURE/CHANGELOG/PR template
- [x] Batch #205-218: make extract CI, extract/revert docs, CONTRIBUTING status/verify, FAQ list/dock, themes READMEs
- [x] Batch #219-234: make apply CI, extract/apply docs, SAFETY/AGENTS/Makefile/FAQ/install-deps
- [x] Batch #235-245: apply/coverage docs, SAFETY refresh/doctor, themes/README extract, RELEASING/PR template apply
- [x] Batch #246-258: missing/validate README, CONTRIBUTING validation/setup, coverage PR template/SUPPORT, SECURITY verify, CI completion chmod
- [x] Batch #259-273: FAQ missing, PR template missing, CONTRIBUTING make help, SUPPORT/ARCHITECTURE completion, validate AGENTS, CI completion test
- [x] Batch #274-279: preview-revert PR template, FAQ scaffold validate, ARCHITECTURE CI completion, README completion hint
- [x] Batch #280-287: RELEASING/CONTRIBUTING/AGENTS/ART preview-revert, themes/example Make, install-deps completion echo
- [x] Batch #288-293: ROADMAP #288-291, FAQ AGENTS link, Makefile THEME/NAME help guards
- [x] Batch follow-up: CHANGELOG #288-293, README FAQ/AGENTS, RELEASING make help guards
- [x] Batch #295-298: CHANGELOG/README/RELEASING/ROADMAP follow-up for #288-293
- [x] Batch #299-304: CONTRIBUTING/AGENTS/ARCHITECTURE/SUPPORT make-help guards
- [x] Batch #305-307: ROADMAP/CHANGELOG ship #299-304, PR template Makefile guard note
- [x] Batch #308-311: README/install-deps guard echo, FAQ coverage→AGENTS validate
- [x] Batch #313-319: CI make help Guards grep, README make-help cross-links, ARCHITECTURE note
- [x] Batch #320-323: AGENTS README make-help, themes/README guard note
- [x] Batch #324-328: themes/example+FAQ+CONTRIBUTING themes/README cross-links
- [x] Batch #329-335: ART/PR template/README/SUPPORT/AGENTS themes/README links
- [x] Batch #336-340: RELEASING/SECURITY/themes-example themes/README links
- [x] Batch #341-346: ART/CoC/FAQ/SECURITY/PR template/README/RELEASING safety cross-links
- [x] Batch #347-356: AGENTS/Makefile/ARCHITECTURE/CONTRIBUTING/SUPPORT/ART safety follow-ups
- [x] Batch #357-364: FAQ/README/CONTRIBUTING CI smoke and scaffold docs
- [x] Batch #365-369: RELEASING/SUPPORT/PR template/themes-example CI smoke cross-links
- [x] Batch #370-375: ARCHITECTURE/SAFETY/AGENTS/FAQ CLI smoke cross-links
- [x] Batch #376-381: SECURITY/themes/README CLI smoke contributor notes
- [x] Batch #382-387: ART/CODE_OF_CONDUCT CLI smoke notes
- [x] Batch #388-391: themes/example/README Community CoC+CLI smoke docs
- [x] Batch #392-397: CONTRIBUTING/SUPPORT/PR template/SAFETY CoC cross-links

## Non-goals

- Replacing `.icns` / `Assets.car` / `Info.plist`
- Ad-hoc `codesign --sign`
- Fighting SIP / root-owned apps
