# Layout Shell, Theme Toggle, Section Dividers & Charts

## Page Shell (`.site` + `.sidebar` + `.page`)

```html
<div class="site">
  <header class="sidebar">
    <div class="brand" data-kern="overhang">
      <span class="brand-line">Fore</span>
      <span class="brand-row"><span class="brand-line">caster</span><i class="brand-mark" aria-hidden="true"></i></span>
    </div>
    <nav class="nav" aria-label="Primary">
      <button type="button" class="nav-item active">daily</button>
      <button type="button" class="nav-item">quarterly</button>
      <button type="button" class="nav-item">about</button>
    </nav>
    <button type="button" class="theme-toggle" id="themeToggle" aria-label="Toggle color theme" title="Dark">
      <svg class="theme-icon" data-icon="dark" viewBox="0 0 16 16" aria-hidden="true">
        <path d="M12.8 9.6A5.4 5.4 0 0 1 6.4 3.2a5.4 5.4 0 1 0 6.4 6.4Z" fill="currentColor"/>
      </svg>
      <svg class="theme-icon" data-icon="light" viewBox="0 0 16 16" aria-hidden="true">
        <circle cx="8" cy="8" r="3.1" fill="currentColor"/>
        <path d="M8 1.2v1.6M8 13.2v1.6M1.2 8h1.6M13.2 8h1.6M3.2 3.2l1.1 1.1M11.7 11.7l1.1 1.1M12.8 3.2l-1.1 1.1M4.3 11.7l-1.1 1.1" stroke="currentColor" stroke-width="1.4" stroke-linecap="round"/>
      </svg>
      <svg class="theme-icon" data-icon="auto" viewBox="0 0 16 16" aria-hidden="true">
        <circle cx="8" cy="8" r="5.6" fill="none" stroke="currentColor" stroke-width="1.4"/>
        <path d="M8 2.4 A5.6 5.6 0 0 0 8 13.6 Z" fill="currentColor"/>
      </svg>
    </button>
  </header>
  <main class="page">
    <!-- Main content -->
  </main>
</div>
```

### Sidebar Theme Toggle (`.theme-toggle`)

- Place `.theme-toggle` inside `.sidebar`, below `.nav` (or below `.side-contact` / `.side-projects` on the main personal site).
- Single compact `16×16px` eclipse-circle button cycling `dark` (solid crescent moon) → `light` (solid sun with 8 short rays) → `auto` (half-filled circle `◐`, follows OS preference).
- Sits flush-left with `.brand` and `.nav` in `--muted`, highlights to `--accent` on hover, zero click focus-box chrome (`:focus-visible` only for keyboard navigation).
- `brand.css` selects the matching `<svg data-icon="dark|light|auto">` purely via CSS based on `:root[data-theme]`, and resolves `data-theme="auto"` natively via `@media (prefers-color-scheme: light)`. Persist `'dark' | 'light' | 'auto'` in `localStorage.getItem('squarefold-theme')`.

### Container Width Policy

- **Reading / essay sites (default in `brand.css`)**: `--site-width: 61.8vw;` (golden-ratio column width).
- **Two-column chart / tool dashboards (e.g. `Forecaster`)**: override `--site-width` locally:
  ```css
  :root {
    --site-width: min(1120px, calc(100% - 4rem));
  }
  ```
- **Sidebar footer links**: Do **not** add `.side-contact` on sub-sites. Place links back to `Square Fold` (`https://debidong.github.io/`) and the GitHub repository at the bottom of the sub-site's `about` view instead.

## Horizontal Section Divider (`.section-bar`)

Separate distinct categories or sections using a left-aligned heading followed by a `1px` horizontal rule that stretches to the right edge, plus an optional plainspoken subtitle:

```html
<div class="section-head">
  <div class="section-bar">
    <h2 class="section-title">云厂商手里的合同余额</h2>
    <span class="section-rule" aria-hidden="true"></span>
  </div>
  <p class="section-desc">客户已经签了字、但还没用完的多年期云服务大单总额……</p>
</div>
```

## ECharts Dual-Theme Specification

When rendering time-series or financial charts (ECharts / SVG), keep `backgroundColor: 'transparent'` and `animation: false`, and resolve series, axes, and tooltips for the active theme:

| Element | Dark Mode | Light Mode (`data-theme="light"`) |
|---|---|---|
| **Primary series line** | `#ECD32D`, `width: 1.75` | `#1A7444`, `width: 1.75` |
| **Sparse point symbol** | `circle`, `symbolSize: 5` (`showSymbol: false` for dense daily series) | `circle`, `symbolSize: 5` (`showSymbol: false` for dense daily series) |
| **Subtle area fill** | Linear gradient `rgba(236, 211, 45, 0.10)` -> `0` | Linear gradient `rgba(26, 116, 68, 0.11)` -> `0` |
| **Reference `markLine`** | Dashed `rgba(250, 250, 250, 0.34)` or `#737373`, `Fira Code` `11px` | Dashed `#817D69` (`--faint`), `Fira Code` `11px` |
| **X-axis baseline & ticks** | Line `#2E2E2E`, labels `#737373` `Fira Code` `11px`, `axisTick: { show: false }` | Line `#D9D6C6` (`--line`), labels `#817D69` `Fira Code` `11px`, `axisTick: { show: false }` |
| **Y-axis split lines** | `1px solid #171717` (`--line-soft`) | `1px solid #EBE7D6` (`--line-soft`) |
| **Tooltip** | `#0E0E0E` bg, `1px solid #2E2E2E` border, `#FAFAFA` text (`Fira Code` `12px`) | `#F4F1DE` (`--paper-2`) bg, `1px solid #D9D6C6` (`--line`) border, `#36342B` (`--ink`) text (`Fira Code` `12px`) |

Never introduce bright red/green stock-app multi-colors unless domain semantics make it unavoidable.
