# NerdRiceCrisis Agent Guide
- **Purpose**: Chezmoi-managed dotfiles for a Hyprland desktop on CachyOS; theme-aware configs drive Hyprland, Waybar, Zed, and Alacritty.

- **Work roots**: 
  - Hyprland template: `dot_config/hypr/hyprland.conf.tmpl`
  - Waybar: `dot_config/waybar/config` + `dot_config/waybar/style.css.tmpl`
  - Zed: `dot_config/zed/private_settings.json.tmpl`, dark theme template `dot_config/zed/themes/nerd-rice-crisis.json.tmpl`, light variant `dot_config/zed/themes/nerd-rice-crisis-light.json`
  - Terminal: `dot_config/alacritty/alacritty.toml`
  - Theme selector: `theme/current.toml`; palettes in `theme/palettes/*.toml`
  - Shared template helpers: `.chezmoitemplates/` (palettePath, themeMap, color converters)
  - Task backlog: `plan.md`; utilities notes: `docs/utilities.md`

- **Theme system**:
  - `theme/current.toml` picks `activePallete`, `mode`, and `font`. Update or add palettes under `theme/palettes/` rather than hard-coding colors in templates.
  - Colors are normalized via `.chezmoitemplates/themeMap.tmpl`; use helper templates (`hyprARGB.tmpl`, `cssRGBAFunc.tmpl`, `hexWithAlpha.tmpl`) instead of manual conversions.
  - When adjusting styling, prefer editing templates (Hyprland, Waybar, Zed) so `chezmoi apply` keeps everything consistent.

- **Hyprland notes**:
  - Default apps: `$terminal=alacritty`, `$menu=wofi`, `$ide=zededitor`, IME env vars set for fcitx5.
  - Monitors are declared explicitly (DP-2 vertical, DP-1 ultrawide, HDMI disabled); avoid changing without confirming physical setup.
  - Special workspace `min` is used to hide background apps; window rules currently target Thunderbird.

- **Waybar notes**:
  - Workspace buttons show icons (`format-icons`), persistent 5 workspaces per output, and a custom close button in the center stack.
  - Styling is driven by `style.css.tmpl`; keep tokens from the theme map instead of raw hex values.

- **Zed notes**:
  - Theme names: `Nerd Rice Crisis` (dark, templated) and `Nerd Rice Crisis (light)` (static JSON).
  - `private_settings.json.tmpl` binds theme mode to `theme.current.toml`; base keymap JetBrains; UI/buffer sizes 16/15.

- **Safety & workflow**:
  - Do not edit files outside the repo without approval. **Never run `chezmoi apply`; only inspect with `chezmoi diff`**. Avoid destructive commands.
  - If adding new components, follow the existing templating pattern and keep font/color choices centralized in `theme/`.
  - When in doubt, update `plan.md` with intended work so the backlog stays current.
