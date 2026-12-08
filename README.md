# squarefold-branding

Shared visual identity, dark & light dual-theme CSS shell, slanted-blade brand mark, chart palette, and editorial copy guidelines for **Square Fold** (`debidong.github.io`) and sibling sites (such as `Forecaster`), packaged in the open **Agent Skills** (`SKILL.md`) format.

## Dual Themes

- **Dark (default)**: pure black canvas (`#000000`) + signal yellow (`#ECD32D`).
- **Light (`data-theme="light"`) & Auto (`data-theme="auto"`)**: softened Sanzo Wada Pale Lemon paper (`#FFFBE8`) + matte sumi ink (`#36342B`) + Diamine Green (`#1A7444`), paired with a single compact `16×16px` eclipse sidebar toggle (`.theme-toggle` cycling `dark → light → auto`) and adaptive `favicon.svg`.

## Structure

```text
squarefold-branding/
├── SKILL.md                      # Agent Skill entry point
├── assets/
│   ├── brand.css                 # Dual-theme tokens, reset, sidebar, toggle, slanted blade, rules
│   ├── favicon.svg               # 16° adaptive slanted-blade favicon (yellow dark / green light)
│   └── manifest.json             # Machine-readable dark & light token catalog
├── references/
│   ├── tokens-and-type.md        # Dark & light palettes, Google Fonts link, typography scale
│   ├── mark-and-favicon.md       # Two-line masthead, blade geometry, adaptive favicon
│   ├── layout-and-charts.md      # Page grid, sidebar toggle, section dividers, dual-theme ECharts
│   └── voice-and-copy.md         # Impersonal, plainspoken copy guidelines
├── scripts/
│   └── sync-assets.sh            # Sync brand.css & favicon.svg into Hugo or static repos
├── preview/
│   ├── specimen.png              # Rendered 1:1 visual specimen (dark)
│   └── specimen-light.png        # Rendered 1:1 visual specimen (light)
└── index.html                    # Living Brand Specimen page (interactive dark / light toggle)
```

## Install as an Agent Skill

```bash
# Via Agent Skills CLI
npx skills add debidong/squarefold-branding

# Or via local symlink
ln -s /path/to/squarefold-branding ~/.agents/skills/squarefold-branding
```

## Sync Assets into a Project

```bash
./scripts/sync-assets.sh /path/to/project
```

- **Hugo sites** (`hugo.toml` detected): copies `assets/css/brand.css` and `static/favicon.svg`.
- **Static sites**: copies `brand.css` and `favicon.svg` into the project root.
