<p align="center">
  <img src="assets/logo.png" alt="nice-shot" width="600" />
</p>

# nice-shot

> Syntax right on target.

A monochromatic, high-legibility minimalist dark theme on `#101010` with a single swappable accent color derived in OKLCH. Built in [Blood](https://blood-lang.org/) so one palette generates themes for all supported adapters.

## Goal

- **Luminance over hue soup** — Sort code into a pure neutral brightness ladder (`#525252` → `#f2f2f2`) on `#101010`, using **bold** keywords and *italic* comments instead of extra colors.
- **One swappable accent** — Derive `accent.base`, `accent.bright`, `accent.muted`, `accent.subtle`, and auto-contrasted `accent.fg` in OKLCH from any preset or `#RRGGBB` hex seed (default: `vesper` `#ffc799`), reserving the accent for syntax anchors (functions, methods, types, tags) and active UI focus.
- **Transparency-safe & scannable** — Strictly achromatic neutrals with lifted dark text tiers for transparent editors/terminals, plus muted semantic exceptions for diagnostics, diffs, and ANSI slots.
- **Single source of truth** — Generated outputs (`colors/`, `lua/nice-shot/`, `extras/`) are committed to the repo so you can install the theme without installing Blood.

## Supported Adapters

- **Neovim** — `colors/nice-shot.lua`, `lua/nice-shot/`
- **OpenCode** — `extras/opencode/nice-shot.json`
- **Rex** — `extras/rex/nice-shot`
- **Hunk** — `extras/hunk/nice-shot.toml`
- **Lazygit** — `extras/lazygit/nice-shot.yml`
- **Atuin** — `extras/atuin/nice-shot.toml`
- **Bat** — `extras/bat/NiceShot.tmTheme`

## Usage

### Neovim (`lazy.nvim`)

```lua
{
  "natlus/nice-shot",
  priority = 1000,
  config = function()
    require("nice-shot").setup({
      transparent = false,
      italic_comments = true,
      string_style = "accent-muted", -- or "fg-bright"
    })
    vim.cmd.colorscheme("nice-shot")
  end,
}
```

### Generator Commands (Requires [Blood](https://github.com/anomalyco/blood))

```sh
# List built-in accent presets (vesper, amber, sage, mint, ice, lavender, rose, coral, mono)
blood run -- presets

# List registered adapters, formats, and output paths
blood run -- targets

# Inspect resolved colors and WCAG contrast ratios for an accent
blood run -- inspect
blood run -- inspect --accent ice
blood run -- inspect --accent "#88c0d0"

# Export the resolved theme as versioned JSON (for external adapters)
blood run -- export
blood run -- export --accent ice --strings fg-bright

# Regenerate all targets with the default accent (vesper)
blood run -- generate

# Swap accent, target, or style options
blood run -- generate --accent sage
blood run -- generate --accent "#c2a8f5" --target nvim --transparent
blood run -- generate --strings fg-bright --no-italics --out ./dist

# Run palette contrast property tests and generator tests
blood test
```

**`generate` options:**

| Flag | Default | Description |
| --- | --- | --- |
| `-a, --accent <ACCENT>` | `vesper` | Preset name or `#RRGGBB` hex seed |
| `-t, --target <TARGET>` | `all` | `all`, `nvim`, `opencode`, `rex`, `hunk`, `lazygit`, `atuin`, or `bat` |
| `-s, --strings <STRINGS>` | `accent-muted` | `accent-muted` or `fg-bright` |
| `--no-italics` | `false` | Disable italic styling on comments |
| `--transparent` | `false` | Enable transparent canvas mode by default in Neovim |
| `-o, --out <OUT>` | `.` | Output directory root |

## What's Left to Do

- [ ] Live-test and tune highlights in Neovim across real codebases
- [ ] A/B test string styling (`accent-muted` vs `fg-bright`) and italic comments
- [ ] End-to-end test swapping multiple accents across all target tools
- [ ] Optional extra targets (Ghostty, Zed, Helix)
- [ ] Add a `LICENSE` file before making the repository public
