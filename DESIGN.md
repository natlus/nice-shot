# `nice-shot` Design Spec & Plan

A monochromatic, high-legibility, minimalist dark theme with **1 swappable accent color**, built as a standalone publishable repository generating cohesive themes across all dev tooling.

## Core Principles

1. **Luminance is the primary syntax channel** *(Zenbones, Lackluster)* — Sort code into a deliberate brightness ladder on `#101010` so structure recedes and logic/anchors stand out without hue soup.
2. **One swappable accent, mathematically derived in OKLCH** *(Vesper, Gruber Darker, Flexoki)* — A single accent seed (default: Vesper-inspired warm peach-orange `#FFC799`) generates `accent.base`, `accent.bright`, `accent.muted`, `accent.subtle` (tinted surface), and `accent.fg` (auto-computed contrast foreground) with consistent perceptual lightness across any swapped hue.
3. **Highlight less, mean more** *(Alabaster, Vesper)* — Punctuation and operators stay quiet; keywords get **weight (`bold`)** instead of brightness; the accent is reserved for syntax anchors (functions, methods, types, tags) and active UI focus (cursor, borders, picker/search matches).
4. **Typography as a second axis (bold + italics)** *(Zenbones)* — Bold handles structural emphasis (keywords, headings, active line number, matches). Italics are **enabled** (starting with comments, optional toggle) to separate comments from dim punctuation without adding hues.
5. **Pure neutral grays, transparency-safe** *(Catppuccin, Tokyo Night)* — Strictly achromatic neutrals on `#101010` so *any* swapped accent harmonizes. Dark text tiers are lifted above stock Lackluster (`#3a3a3a` / `#444444`) so comments, line numbers, and diagnostics stay readable even with transparent Neovim (`normal = "none"`) and translucent/blurred terminal backgrounds.
6. **Muted semantic exceptions** *(Lackluster, Rose Pine)* — Desaturated red/amber/green/slate for errors, warnings, git diffs, and ANSI terminal slots so status is scannable without competing with the monochrome code aesthetic.
7. **Single source of truth** *(Catppuccin, Rose Pine, Tokyo Night)* — One palette + semantic token spec generates all tool outputs. Generated theme files (`colors/`, `lua/nice-shot/`, `extras/`) are committed to the repo so end users never need the generator toolchain to install the theme.

## Draft Palette

### Surfaces (Pure Neutral)
- `bg.recessed`: `#0b0b0b` — deep chrome, inactive bars
- `bg.base`: `#101010` — primary canvas (`"none"` when Neovim transparent mode is enabled)
- `bg.surface`: `#161616` — floats, popups, dialogs, cursorline
- `bg.raised`: `#1e1e1e` — elevated panels, active menu rows, hover
- `bg.border`: `#2a2a2a` — borders, split dividers
- `bg.selection`: `#333333` — visual selection, `LspReference` (subtle, never harsh inverted blocks)

### Neutral Text Ladder
- `fg.faint`: `#525252` — line numbers, indent guides, inactive UI chrome
- `fg.comment`: `#707070` — comments, docstrings (*italic*)
- `fg.dim`: `#808080` — punctuation, brackets, delimiters, operators
- `fg.muted`: `#9e9e9e` — keywords (**bold**), builtins, namespaces, secondary UI text
- `fg.base`: `#d4d4d4` — default text, variables, properties, parameters
- `fg.bright`: `#f2f2f2` — headings, titles, active line number, constants, numbers, booleans

### Swappable Accent (Default: Vesper Orange `#FFC799`)
Derived in OKLCH from the accent seed:
- `accent.base` (`#FFC799`) — functions, methods, types, tags, cursor, active borders, picker/search matches
- `accent.bright` (`#FFE0C4`) — hover / high-emphasis accent states
- `accent.muted` (`#B88F6E`) — strings (Option 1), secondary accent badges/indicators
- `accent.subtle` (`#261F19`) — low-opacity surface blend over `#101010` for active subtle tints
- `accent.fg` (`#101010`) — computed legible foreground on accent backgrounds

### Muted Semantic Exceptions
- `error`: `#D96868`
- `warning`: `#E0A370` (shifts cleanly if accent collides)
- `success` / `diff.add`: `#7FA384`
- `info`: `#7E93B0`
- Plus dark surface blends (`*.bg`) for diff lines and diagnostic backgrounds.

### Syntax Tiers
- Comments → `fg.comment` + *italic*
- Punctuation / Operators → `fg.dim`
- Keywords → `fg.muted` + **bold**
- Variables / Properties / Parameters → `fg.base`
- Constants / Numbers / Booleans → `fg.bright`
- Functions / Methods / Types / Tags (including `@lsp.*` semantic tokens!) → `accent.base`
- Strings → **Start with Option 1 (`accent.muted`)**
  - **REMINDER:** Once the generator is working, **A/B test Option 1 (`accent.muted`) vs. Option 2 (`fg.bright`)** for strings across real codebases! Use `:NiceShotToggleStrings` to compare them live.

## Implementation Choice: Blood

Using [Blood](https://blood-lang.org/) (`https://github.com/anomalyco/blood`) for the native theme generator CLI:
- Leverage Blood's first-party packages (`pkg/color`, `pkg/toml`, `pkg/yaml`, `std.Json` `@derive`, CLI `@derive`).
- Use property-based tests (`std.Tape`) to verify contrast invariants across arbitrary swapped accent colors, and `MemFs` effects for testing file generation.
- Commit generated outputs (`colors/`, `lua/nice-shot/`, `extras/`) so Neovim (`lazy.nvim`) and other tools can consume them directly without needing Blood installed.

## Adapter API

`Theme.build(options)` resolves everything once: palette, semantic tokens, 100–900 tonal scales, and diff tints. Adapters turn that `Theme` into files and do no color math or I/O. Each adapter keeps its tool's own vocabulary (highlight groups, `$hue` references, TextMate scopes); there is deliberately no shared UI/syntax model above the semantic tokens.

**Built-in adapter (Blood):**
1. Add `src/adapters/<tool>.blood` with a type implementing `ThemeAdapter` (`info()` and `emit(theme)`).
2. Register it in `src/adapters/registry.blood`: an `Adapter` variant, an `ADAPTERS` entry (updating the `[Adapter; N]` length), and one arm in each `match`.

`--target`, `nice-shot targets`, and the generic adapter tests pick it up from there.

**External adapter (any language):** read `nice-shot export [--accent ...] [--strings ...]`, which prints the resolved theme as JSON. `schema_version` is bumped when a field is renamed, removed, or changes meaning; new fields may appear without a bump.

## Target Tooling (Priority Order)

### Tier 1 (Daily Drivers)
1. **Neovim** — `colors/nice-shot.lua` + `lua/nice-shot/` (Treesitter + `@lsp.*` parity, `snacks.nvim`, `blink.cmp`, `mini.statusline`, `satellite.nvim`, `tiny-inline-diagnostic.nvim`, `which-key`, `trouble`, `gitsigns`, transparent & italics toggles).
2. **OpenCode** — `extras/opencode/nice-shot.json` (full 100–900 tonal scales matching schema).
3. **Rex** — Primary daily-driver terminal; native Rex theme (`extras/rex/nice-shot`).

### Tier 2 (CLI / TUI Tools)
4. **Hunk** — `extras/hunk/nice-shot.toml`
5. **Lazygit** — `extras/lazygit/nice-shot.yml`
6. **Atuin** — `extras/atuin/nice-shot.toml`
7. **Bat** — `extras/bat/NiceShot.tmTheme`
8. **fzf** — `extras/fzf/nice-shot.sh`
9. **git-delta** — `extras/delta/nice-shot.gitconfig`
10. **Starship** — `extras/starship/nice-shot.toml`
11. **Yazi** — `extras/yazi/nice-shot.toml`
12. **btop** — `extras/btop/nice-shot.theme`
13. **eza** — `extras/eza/nice-shot.yml`
14. **vivid (`LS_COLORS`)** — `extras/vivid/nice-shot.yml`
15. **fish** — `extras/fish/nice-shot.theme`
16. **zsh-syntax-highlighting** — `extras/zsh/nice-shot.zsh`

### Tier 3 (Optional)
17. **Ghostty** — `extras/ghostty/nice-shot`
18. **Zed** — `extras/zed/nice-shot.json`
19. **Helix** — `extras/helix/nice-shot.toml`
20. **CSS** — `extras/css/nice-shot.css`

## Roadmap

1. **Phase 1 — Toolchain & Core Palette Engine**
   - Install Blood from `https://github.com/anomalyco/blood` and read its agent skill (`skills/blood/SKILL.md`).
   - Scaffold the Blood project, implement the `#101010` neutral ramp, OKLCH accent derivation, muted semantics, and property-based contrast tests.
2. **Phase 2 — Neovim Target & Tuning**
   - Generate `colors/nice-shot.lua` and `lua/nice-shot/` covering Treesitter, `@lsp.*`, and the plugin stack.
   - Live-test in Neovim and **A/B test strings (Option 1 `accent.muted` vs. Option 2 `fg.bright`)** + italic comments.
3. **Phase 3 — Rex, OpenCode & CLI Ports**
   - Generate themes for Rex, OpenCode, Hunk, Lazygit, Atuin, and Bat (plus optional Ghostty/Zed/Helix).
4. **Phase 4 — Integration & Accent Swapping**
   - Wire into local configs, test swapping 2–3 alternative accents end-to-end, and polish `README.md` for publishing.
