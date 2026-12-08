# Tokens & Typography

## Google Fonts Snippet

Include in `<head>` before `brand.css`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Archivo:wght@400;500;600;700&family=Fira+Code:wght@400;500&family=Instrument+Serif&family=Noto+Sans+SC:wght@400;500;700&display=swap" rel="stylesheet">
```

## Dark Mode Tokens (Default `:root`)

| Token | Value | Hex approx | Role |
|---|---|---|---|
| `--paper` | `oklch(0 0 0)` | `#000000` | Page background (pure black) |
| `--paper-2` | `oklch(0.16 0 0)` | `#0E0E0E` | Code block / avatar / tooltip subtle surface |
| `--ink` | `oklch(0.98 0 0)` | `#FAFAFA` | Primary text, titles, inactive nav |
| `--muted` | `oklch(0.70 0 0)` | `#9E9E9E` | Descriptions, subtitles, axis notes |
| `--faint` | `oklch(0.48 0 0)` | `#5E5E5E` | Dates, axis ticks, secondary tags |
| `--line` | `oklch(0.30 0 0)` | `#2E2E2E` | Section rules, mobile sidebar divider, code & image border |
| `--line-soft` | `oklch(0.20 0 0)` | `#171717` | Subtle footer / chart grid lines |
| `--accent` | `oklch(0.87 0.19 99)` | `#ECD32D` | Brand blade, active nav, hover strikethrough, chart series |
| `--selection-bg` | `var(--accent)` | `#ECD32D` | Text selection highlight background |
| `--selection-ink` | `#000` | `#000000` | Text selection foreground |

## Light Mode Tokens (`:root[data-theme="light"]`)

Derived from Sanzo Wada's *A Dictionary of Color Combinations* (Vol. 1): softened **Pale Lemon Yellow** (`#FFEFAE` -> `#FFFBE8`, 28% tint) paired with **Diamine Green** (`#1A7444`) and soft matte sumi ink (`#36342B`, `12.0×` contrast against paper — easy on the eyes without harsh jet-black glare). All warm neutrals share a `96°–99°` OKLCH hue spine; the accent reaches `5.6×` contrast against paper and stands out cleanly against body ink.

| Token | Value | Hex approx | Role |
|---|---|---|---|
| `--paper` | `oklch(0.986 0.025 97.1)` | `#FFFBE8` | Page background (softened Pale Lemon paper) |
| `--paper-2` | `oklch(0.955 0.025 99.5)` | `#F4F1DE` | Code block / avatar / tooltip warm inset surface |
| `--ink` | `oklch(0.324 0.016 96.8)` | `#36342B` | Primary text, titles, inactive nav (matte sumi ink) |
| `--muted` | `oklch(0.487 0.026 99.0)` | `#63604F` | Descriptions, subtitles, quote text |
| `--faint` | `oklch(0.588 0.030 97.9)` | `#817D69` | Dates, axis ticks, reference markLines |
| `--line` | `oklch(0.874 0.022 98.2)` | `#D9D6C6` | 1px section rules, code & image borders |
| `--line-soft` | `oklch(0.927 0.023 96.0)` | `#EBE7D6` | Subtle footer / chart Y-axis grid lines |
| `--accent` | `oklch(0.495 0.112 154.6)` | `#1A7444` | Brand blade, active nav, inline links, hover strikethrough, chart series |
| `--selection-bg` | `oklch(0.922 0.027 157.3)` | `#D7EBDE` | Soft sage highlighter background for selected text |
| `--selection-ink` | `var(--ink)` | `#36342B` | Selected text foreground (keeps ink readable) |

### Enabling Light or Auto Mode Without Flash

Place a tiny inline script in `<head>` before `brand.css` when persisting user theme choice (`dark` / `light` / `auto`):

```html
<script>
  const t = localStorage.getItem('squarefold-theme');
  if (t === 'light' || t === 'auto') {
    document.documentElement.setAttribute('data-theme', t);
  }
</script>
```

For permanently light-mode or system-following sub-sites, simply set `<html lang="zh-CN" data-theme="light">` or `<html lang="zh-CN" data-theme="auto">`.

## Type Hierarchy

- **Wordmark (`.brand`)**: `"Instrument Serif", serif`, `3.1rem` desktop / `2.1rem` mobile, `font-weight: 600`, `line-height: 1`, `letter-spacing: -0.015em`.
- **Navigation (`.nav-item`)**: `"Archivo", sans-serif`, `1.84rem` desktop / `1.85rem` mobile, `font-weight: 700`, `letter-spacing: -0.05em`, `text-transform: lowercase`.
  - Both `.brand-line` and `.nav-item` apply `text-box-trim: trim-both; text-box-edge: cap alphabetic;` so flex gaps reflect true optical cap-to-baseline distances.
- **Body (`body`)**: `"Archivo", "Noto Sans SC", system-ui, sans-serif`, `17px`, `line-height: 1.5`, `letter-spacing: -0.012em`.
- **Data & Metadata**: `"Fira Code", ui-monospace, monospace` with `font-variant-numeric: tabular-nums` for dates, KPI figures, sidebar toggle, and tags.
