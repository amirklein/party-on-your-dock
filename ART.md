# Icon art guidelines

Never edit app bundles — see [`SAFETY.md`](./SAFETY.md).

Theme PNGs must be **logo-only** on a **transparent** background.

## Do

- Restyle the recognizable app mark/symbol
- Use a square canvas (e.g. 1024×1024) with transparent pixels around the logo
- Match filenames exactly to `./scripts/poyd list` / `./scripts/poyd dock`
- Keep the app identifiable at Dock size

## Don't

- Full-bleed square backgrounds or fake macOS squircle plates
- Poster frames, explosion backdrops, Smash-Ball chrome behind a plate
- Watermarks or tiny unreadable text
- Invent a new logo from scratch when an original exists in `originals/`

## Prompt pattern

> Restyle this app logo in the style of \<theme\>. Output only the symbol on a transparent background — no square background, no poster, no extra chrome. Keep it identifiable.

Validate names before apply:

```bash
./scripts/validate-theme.sh <slug>
./scripts/poyd missing <slug> --dock
make validate THEME=<slug>
make missing THEME=<slug>
make coverage THEME=<slug>
make preview THEME=<slug>
make preview-revert
make refresh
make revert
```

See also [`themes/README.md`](./themes/README.md) (pack layout, `make help` guards) and [`themes/example/`](./themes/example/) for a documented scaffold.

Make targets: `make help`; pack layout: [`themes/README.md`](./themes/README.md). Contributors: PRs run [CLI smoke](./.github/workflows/cli-smoke.yml) on macOS. Report unsafe art/bundle advice via [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md).
