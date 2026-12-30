# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- CLI: `list`, `dock`, `extract`, `apply`, `apply-one`, `revert`, `verify`, `status`, `doctor`, `version`, `missing`, `themes`, `init-theme`; `--dry-run` on `apply`/`revert`
- Scripts: `install-deps.sh`, `validate-theme.sh`, `theme-coverage.sh`, `refresh-dock.sh`
- Shell completion: `scripts/poyd.bash`, `scripts/poyd.zsh`, `scripts/poyd.fish`; flag completion for `--dock` / `--dry-run` (bash, zsh, fish)
- Docs: FAQ, SUPPORT, ROADMAP, RELEASING, CONTRIBUTING, CODE_OF_CONDUCT, ART.md, ARCHITECTURE.md; AGENTS Make shortcuts table; CONTRIBUTING Make workflow
- Example theme scaffold: `themes/example/`
- CI: macOS smoke (help + make help Guards grep, themes, doctor, status, version, missing, validate, dry-run, coverage, refresh-dock, make preview, make preview-revert, make help, make coverage, make doctor, make missing, make init-theme, install-deps, make version, make themes, make list, make dock, make status, make verify, make refresh, make revert, make extract, make apply)
- Docs/CI batch #392-397: CONTRIBUTING/SUPPORT/PR template/SAFETY CoC links, ROADMAP ship #388-391
- Docs/CI batch #388-391: themes/example/README Community CoC+CLI smoke, CHANGELOG/ROADMAP ship #386-387
- Docs/CI batch #382-387: ART/CODE_OF_CONDUCT CLI smoke notes, SECURITY/themes/README CI links, ROADMAP ship #376-381
- Docs/CI batch #376-381: ARCHITECTURE/SAFETY/AGENTS/FAQ CLI smoke links, ROADMAP ship #370-375
- Docs/CI batch #370-375: RELEASING/SUPPORT/PR template/themes-example CLI smoke links, ROADMAP ship #365-369
- Docs/CI batch #365-369: FAQ/README/CONTRIBUTING CLI smoke docs, ROADMAP ship #357-364
- Docs/CI batch #357-364: AGENTS/ARCHITECTURE/CONTRIBUTING/SUPPORT/ART/Makefile safety follow-ups, ROADMAP ship #347-356
- Docs/CI batch #347-356: ART/CoC/FAQ/SECURITY/PR template/README/RELEASING safety links, ROADMAP ship #341-346
- Docs/CI batch #341-346: ART/CoC/FAQ/SECURITY/PR template safety cross-links, ROADMAP ship #336-340
- Docs/CI batch #336-340: RELEASING/SECURITY/themes-example themes/README links, ROADMAP ship #329-335
- Docs/CI batch #329-335: ART/PR template/README/SUPPORT/AGENTS themes/README links
- Docs/CI batch #324-328: themes/example+FAQ+CONTRIBUTING themes/README links, ROADMAP ship #320-323
- Docs/CI batch #320-323: AGENTS README make-help intro, themes/README guard note
- Docs/CI batch #313-319: CI make help Guards grep, ARCHITECTURE/CONTRIBUTING/RELEASING/SUPPORT README cross-links
- Docs/CI batch #305-307: ROADMAP/CHANGELOG ship #299-304, PR template Makefile guard note
- Docs/CI batch #308-311: README/install-deps/FAQ coverage→AGENTS, ROADMAP ship #305-307
- Docs/CI batch #299-304: CONTRIBUTING/AGENTS/ARCHITECTURE/SUPPORT make-help and THEME/NAME guards
- Docs/CI batch #295-298: CHANGELOG/README/RELEASING/ROADMAP follow-up for doc batch
- Docs/CI batch #288-293: ROADMAP ship, SAFETY/SUPPORT preview docs, FAQ AGENTS link, Makefile THEME/NAME help guards
- Docs/CI batch #280-287: preview-revert docs, RELEASING completion, install-deps echo, themes/example workflow
- Docs/CI batch #274-279: preview-revert PR template, FAQ scaffold, ARCHITECTURE CI completion test, README completion
- Docs/CI batch #259-273: FAQ/PR missing, CONTRIBUTING help, SUPPORT completion, ARCHITECTURE chmod note, AGENTS validate Make, CI completion test
- Docs/CI batch #246-258: README missing/validate, CONTRIBUTING Make paths, coverage PR template, SECURITY verify, CI chmod completion scripts
- Docs/CI batch #235-245: RELEASING/PR apply, Makefile/ART coverage, SAFETY refresh/doctor, SUPPORT apply, themes/README extract, FAQ verify
- Docs/CI batch #219-234: make apply CI, extract/apply FAQ/AGENTS, RELEASING extract, PR template extract, SAFETY Make notes
- Docs/CI batch #205-218: make extract CI, RELEASING/PR template revert, CONTRIBUTING status/verify, FAQ/SUPPORT/ART/themes docs
- Docs/CI batch #197-204: make revert CI, README/FAQ revert, Makefile help, ARCHITECTURE/PR template refresh
- Docs/CI batch #189-196: make refresh CI, RELEASING smoke, FAQ/themes README, Makefile help, PR template verify
- Docs/CI batch #179-188: make status/verify CI, README/RELEASING list, CONTRIBUTING/SUPPORT, PR template status, themes/example
- Docs/CI batch #170 follow-up: make list/dock CI, install-deps across README/SUPPORT/CONTRIBUTING/PR template, FAQ setup, ART make missing
- Docs/CI batch #160-169: CI make install-deps, Makefile help themes/version, PR template/README/CONTRIBUTING/AGENTS/ARCHITECTURE/RELEASING
- Docs/CI batch #156-159: ROADMAP ship, RELEASING make version, FAQ make themes
- Docs/CI batch #146-155: ROADMAP ship, CI make version, RELEASING/README make themes, AGENTS make themes/version, ARCHITECTURE/CONTRIBUTING/SUPPORT/PR template
- Docs/CI batch #137-145: ROADMAP ship, CI chmod helpers + make themes, RELEASING/FAQ validate, install-deps hint, ARCHITECTURE CI, PR template validate
- Repo hygiene: Makefile shortcuts (`apply`, `coverage`, `refresh`, `preview`, `preview-revert`; Makefile requires `THEME=` / `NAME=` (inline guard fix #134) for theme targets; PR template `make help` / `make preview` checks; Makefile help examples; RELEASING make missing), Dependabot, EditorConfig, issue/PR templates, CODEOWNERS

### Security
- Custom-icon-only apply path; never edit `.app/Contents` or ad-hoc resign apps
