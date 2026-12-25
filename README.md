<p align="center">
  <img src="assets/logo.png" alt="nice-shot" width="600" />
</p>

# nice-shot

> one shot of color

A monochromatic, high-legibility minimalist dark theme on `#101010` with a single swappable accent color derived in OKLCH. Written in [Blood](https://blood-lang.org/) so one palette generates themes for all supported adapters.

## Goal

- **Luminance over hue soup** — Sort code into a pure neutral brightness ladder (`#525252` → `#f2f2f2`) on `#101010`, using **bold** keywords and *italic* comments instead of extra colors.
- **One swappable accent** — Derive `accent.base`, `accent.bright`, `accent.muted`, `accent.subtle`, and auto-contrasted `accent.fg` in OKLCH from any preset or `#RRGGBB` hex seed (default: `öresund` `#ff8a3d`), reserving the accent for syntax anchors (functions, methods, types, tags) and active UI focus.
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
- **Ghostty** — `extras/ghostty/nice-shot`
- **Zed** — `extras/zed/nice-shot.json`
- **Helix** — `extras/helix/nice-shot.toml`
- **CSS** — `extras/css/nice-shot.css`
- **fzf** — `extras/fzf/nice-shot.sh`
- **git-delta** — `extras/delta/nice-shot.gitconfig`
- **Starship** — `extras/starship/nice-shot.toml`
- **Yazi** — `extras/yazi/nice-shot.toml`
- **btop** — `extras/btop/nice-shot.theme`
- **eza** — `extras/eza/nice-shot.yml`
- **vivid (`LS_COLORS`)** — `extras/vivid/nice-shot.yml`
- **fish** — `extras/fish/nice-shot.theme`
- **zsh-syntax-highlighting** — `extras/zsh/nice-shot.zsh`

## Palette

Default `öresund` accent (`#ff8a3d` seed). The neutrals stay the same for every accent.

| Role | Hex | Used for |
| --- | --- | --- |
| `bg.recessed` | `#0b0b0b` | Status lines, inactive bars |
| `bg.base` | `#101010` | Canvas |
| `bg.surface` | `#161616` | Floats, popups, cursor line |
| `bg.raised` | `#1e1e1e` | Active rows, hover |
| `bg.border` | `#2a2a2a` | Borders, dividers |
| `bg.selection` | `#333333` | Selection |
| `fg.faint` | `#525252` | Line numbers |
| `fg.comment` | `#707070` | Comments (*italic*) |
| `fg.dim` | `#808080` | Punctuation, operators |
| `fg.muted` | `#9e9e9e` | Keywords (**bold**), builtins |
| `fg.base` | `#d4d4d4` | Text, variables |
| `fg.bright` | `#f2f2f2` | Constants, numbers, headings |
| `accent.base` | `#ff9a5e` | Functions, types, tags, active focus |
| `accent.bright` | `#ffcbae` | High-emphasis accent |
| `accent.muted` | `#d18458` | Strings |
| `accent.subtle` | `#261c17` | Tinted surfaces, search matches |
| `error` | `#d96868` | Errors, deletions |
| `warning` | `#d4bc75` | Warnings (`#e0a370` when the accent isn't a warm orange) |
| `success` | `#7fa384` | Success, additions |
| `info` | `#7e93b0` | Info, changes |

**Accent presets:**

| Preset | Seed | |
| --- | --- | --- |
| `öresund` (`oresund`) | `#ff8a3d` | Vibrant warm sunset orange (default) |
| `vesper` | `#ffc799` | Warm peach-orange |
| `amber` | `#f0c078` | Muted gold-amber |
| `sage` | `#93d4a8` | Botanical green |
| `mint` | `#8ad4c8` | Seafoam teal |
| `ice` | `#8fc4f5` | Pale sky blue |
| `lavender` | `#c2a8f5` | Soft lavender |
| `rose` | `#f2a0b8` | Dusty pink |
| `coral` | `#f09a8e` | Terracotta coral |
| `mono` | `#c8c8c8` | Achromatic silver |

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

**Compare styles live.** These commands are available once the colorscheme is loaded. They reapply the theme and last for the session; put the winner in `setup()`.

| Command | Switches |
| --- | --- |
| `:NiceShotToggleStrings` | Strings between `accent-muted` and `fg-bright` |
| `:NiceShotToggleItalics` | Italic comments |
| `:NiceShotToggleTransparency` | Transparent background |

To map one: `vim.keymap.set("n", "<leader>us", "<cmd>NiceShotToggleStrings<cr>")`. To adjust single groups, pass `on_highlights = function(groups, palette) ... end` to `setup()`.

### Other tools

Clone the repo, then copy or symlink the file for your tool. Paths assume the default config directory on macOS and Linux.

| Tool | Put the file at | Then |
| --- | --- | --- |
| OpenCode | `~/.config/opencode/themes/nice-shot.json` | Pick `nice-shot` with `/themes` |
| Rex | `~/.config/rex/themes/nice-shot` | Select the `nice-shot` theme |
| Hunk | Paste into `~/.config/hunk/config.toml` | Set `theme = "nice-shot"` at the top of that file |
| Lazygit | Merge into `config.yml` in the directory `lazygit --print-config-dir` prints | Restart Lazygit |
| Atuin | `~/.config/atuin/themes/nice-shot.toml` | Set `name = "nice-shot"` under `[theme]` in `config.toml` |
| Bat | `$(bat --config-dir)/themes/NiceShot.tmTheme` | Run `bat cache --build`, then use `--theme="NiceShot"` |
| Ghostty (1.3+) | `~/.config/ghostty/themes/nice-shot` | Set `theme = nice-shot` in the Ghostty config |
| Zed | `~/.config/zed/themes/nice-shot.json` | Pick `Nice Shot` in the theme selector |
| Helix | `~/.config/helix/themes/nice-shot.toml` | Set `theme = "nice-shot"` in `config.toml` |
| fzf | Anywhere | `source` it from `.bashrc`, `.zshrc`, or `config.fish` |
| git-delta | Anywhere | Install the Bat theme, then in `.gitconfig` set `path` under `[include]` and `features = nice-shot` under `[delta]` |
| Starship | Merge into `~/.config/starship.toml`, with `palette` above every table | Use names like `accent` in module styles, e.g. `style = "bold accent"` |
| Yazi | `~/.config/yazi/theme.toml` | Restart Yazi |
| btop | `~/.config/btop/themes/nice-shot.theme` | Pick `nice-shot` in the options menu |
| eza | `theme.yml` in `$EZA_CONFIG_DIR` | Set `EZA_CONFIG_DIR` to that directory, e.g. `~/.config/eza` |
| vivid (`LS_COLORS`) | `~/.config/vivid/themes/nice-shot.yml` | `export LS_COLORS="$(vivid generate nice-shot)"` (overrides the eza theme's file colors) |
| fish | `~/.config/fish/themes/nice-shot.theme` | Run `fish_config theme save nice-shot` |
| zsh-syntax-highlighting | Anywhere | `source` it from `.zshrc` |
| CSS (Websites) | Import `extras/css/nice-shot.css` into your stylesheet | Use `--ns-*` custom properties (surfaces, text, accent, semantics, syntax, 100–900 scales, ANSI) |

For example, with Ghostty:

```sh
mkdir -p ~/.config/ghostty/themes
ln -s "$PWD/extras/ghostty/nice-shot" ~/.config/ghostty/themes/nice-shot
```

### Websites (CSS)

`extras/css/nice-shot.css` exposes only `--ns-*` custom properties on `:root` and `[data-theme="nice-shot"]` with no global element styles or resets, so it drops cleanly into plain CSS or frameworks like Tailwind v4:

```css
@import "./nice-shot.css";

html {
  color-scheme: dark;
  background: var(--ns-bg);
  color: var(--ns-fg);
}

a { color: var(--ns-accent); }
a:hover { color: var(--ns-accent-bright); }
```

With Tailwind v4, bind any tokens you want inside `@theme inline`:

```css
@import "tailwindcss";
@import "./nice-shot.css";

@theme inline {
  --color-background: var(--ns-bg);
  --color-surface: var(--ns-surface);
  --color-border: var(--ns-border);
  --color-foreground: var(--ns-fg);
  --color-muted: var(--ns-fg-muted);
  --color-accent: var(--ns-accent);
}
```

### Generator Commands (Requires [Blood](https://github.com/anomalyco/blood))

```sh
# List built-in accent presets (öresund, vesper, amber, sage, mint, ice, lavender, rose, coral, mono)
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

# Regenerate all targets with the default accent (öresund)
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
| `-a, --accent <ACCENT>` | `öresund` | Preset name or `#RRGGBB` hex seed |
| `-t, --target <TARGET>` | `all` | `all`, `nvim`, `opencode`, `rex`, `hunk`, `lazygit`, `atuin`, `bat`, `ghostty`, `zed`, `helix`, `css`, `fzf`, `delta`, `starship`, `yazi`, `btop`, `eza`, `vivid`, `fish`, or `zsh` |
| `-s, --strings <STRINGS>` | `accent-muted` | `accent-muted` or `fg-bright` |
| `--no-italics` | `false` | Disable italic styling on comments |
| `--transparent` | `false` | Enable transparent canvas mode by default in Neovim |
| `-o, --out <OUT>` | `.` | Output directory root |

## What's Left to Do

- [ ] Live-test and tune highlights in Neovim across real codebases
- [ ] Choose a string style (`accent-muted` vs `fg-bright`) and italic comments using the toggle commands
- [x] End-to-end test swapping multiple accents across all target tools
- [x] Optional extra targets (Ghostty, Zed, Helix)
- [x] Add a `LICENSE` file before making the repository public

## License

[MIT](LICENSE)
