<div align="center">

# Tmux Configuration

Opinionated `tmux` configuration with a custom Matugen-aware status theme, Vim-style navigation, SessionX and Floax popups, and seamless clipboard and truecolor support.

![Prefix](https://img.shields.io/badge/Prefix-Ctrl_+_Space-d3869b?style=flat-square&labelColor=282828)
![Shell](https://img.shields.io/badge/Shell-Zsh-b8bb26?style=flat-square&labelColor=282828)
![Theme](https://img.shields.io/badge/Theme-bimbok--theme-fabd2f?style=flat-square&labelColor=282828)
![Branch](https://img.shields.io/badge/Branch-arch-d3869b?style=flat-square&labelColor=282828)

[Screenshots](#screenshots) | [Overview](#overview) | [Custom Theme](#custom-theme) | [Plugins](#plugins) | [Keymaps](#keymaps) | [Installation](#installation)

---

## Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="Sample/2026-04-24-131822_hyprshot.png" alt="Main tmux view" /><br />
      <sub><b>Main Workspace</b> &mdash; status theme and pane borders</sub>
    </td>
    <td align="center" width="50%">
      <img src="Sample/2026-04-24-131926_hyprshot.png" alt="Session and file picker view" /><br />
      <sub><b>Picker Overlay</b> &mdash; interactive popup workflow</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Sample/2026-04-24-131947_hyprshot.png" alt="Session switcher view" /><br />
      <sub><b>Session Switcher</b> &mdash; SessionX preview navigation</sub>
    </td>
    <td align="center" width="50%">
      <img src="Sample/2026-04-24-133313_hyprshot.png" alt="Updated dashboard view" /><br />
      <sub><b>Dashboard View</b> &mdash; full tmux environment</sub>
    </td>
  </tr>
</table>

---

## Overview

| Area | Configuration |
| :---: | :---: |
| **Terminal & Color** | `tmux-256color` with truecolor overrides for `xterm*` and `xterm-kitty`, plus `allow-passthrough on` |
| **Core Behavior** | `mouse on`, `escape-time 0`, `history-limit 50000`, `status-interval 2`, `focus-events on` |
| **Indexing & Naming** | `base-index 1`, `pane-base-index 1`, `automatic-rename on`, `renumber-windows on` |
| **Status & Alerts** | Bottom status bar (`Prefix + z` to toggle), visual bell and activity monitoring enabled |
| **Shell & Environment** | Default shell `/bin/zsh`; preserves `TERM` and `TERM_PROGRAM` |
| **Copy Mode** | Vi keys (`v` select, `Ctrl + v` rectangle toggle, `y` copy and exit) paired with `tmux-yank` |
| **Prefix** | Rebound from `Ctrl + b` to `Ctrl + Space` |

---

## Repository Structure

| Path | Description |
| :---: | :---: |
| `tmux.conf` | Main configuration (options, keybinds, plugins, popup tuning, theme init) |
| `KEYMAPS.md` | Full reference table of configured keybindings |
| `bimbok-theme/theme.tmux` | Status line, pane borders, window tabs, and widget layout |
| `bimbok-theme/src/` | Theme scripts (`themes.sh`, `custom-number.sh`, `git-status.sh`, `wb-git-status.sh`, `battery-widget.sh`, `datetime-widget.sh`) |
| `Sample/` | Local preview screenshots |

---

## Custom Theme

Driven by [`bimbok-theme/theme.tmux`](bimbok-theme/theme.tmux) and scripts in [`bimbok-theme/src/`](bimbok-theme/src).

| Section | Details |
| :---: | :---: |
| **Color Source** | Loads `~/.cache/matugen-tmux-colors.sh` when present; falls back to built-in Gruvbox-style defaults (`#282828` / `#ebdbb2` / `#b8bb26` / `#d3869b` / `#fb4934` / `#fabd2f`) |
| **Background & Borders** | Transparent status bar (`@gruvbox-tmux_transparent 1`), double pane borders, bold purple active border, pane border status enabled |
| **ID Styles** | Window IDs `arabic`, pane IDs `super`, zoomed pane IDs `dsquare` |
| **Left Status** | Rounded left cap, prefix-active indicator icon, and current session name |
| **Window Tabs** | SSH-aware icon switching, formatted window/pane/zoom indicators, separated by `|` |
| **Git Widget** | [`git-status.sh`](bimbok-theme/src/git-status.sh): branch, changed/untracked files, insertions/deletions, clean/dirty/ahead/remote-diff status |
| **Workboard Widget** | [`wb-git-status.sh`](bimbok-theme/src/wb-git-status.sh): GitHub/GitLab provider icon, PR/MR, review request, issue, and bug counts |
| **Battery Widget** | [`battery-widget.sh`](bimbok-theme/src/battery-widget.sh): percentage, charging state icon, device `BAT0`, low threshold `25` |
| **Time Widget** | [`datetime-widget.sh`](bimbok-theme/src/datetime-widget.sh): 24-hour clock (hide by setting `@gruvbox-tmux_show_time 0`) |

---

## Plugins

Managed via [TPM](https://github.com/tmux-plugins/tpm).

| Plugin | Purpose |
| :---: | :---: |
| `tmux-plugins/tpm` | Plugin manager (`Prefix + I` install, `Prefix + U` update, `Prefix + Alt + u` clean) |
| `tmux-plugins/tmux-censible` | Sensible tmux baseline defaults |
| `christoomey/vim-tmux-navigator` | Seamless navigation between Vim/Neovim and tmux panes |
| `tmux-plugins/tmux-yank` | System clipboard copy integration |
| `omerxx/tmux-sessionx` | `fzf` session manager (`Prefix + o`, `75% x 85%`, `zoxide` mode, previews, current session shown) |
| `omerxx/tmux-floax` | Floating popup terminal (`Prefix + P`, `80% x 80%`, `floax-terminal`, follows pane path, magenta/blue styling) |
| `azorng/tmux-smooth-scroll` | Smooth scrolling (`quad` easing, mouse scroll enabled) |
| `jtmcginty/tmux-session-dots` | Session indicator dots |
| `joshmedeski/tmux-nerd-font-window-name` | Nerd Font icons for window names |
| `wfxr/tmux-fzf-url#legacy` | `fzf` URL picker (`Prefix + u`) |

---

## Keymaps

Full reference table: [`KEYMAPS.md`](KEYMAPS.md).

| Binding | Action | Mode |
| :---: | :---: | :---: |
| `Ctrl + Space` | Prefix key | Global |
| `Prefix + r` | Reload `tmux.conf` | Prefix |
| `Prefix + z` | Toggle status bar visibility | Prefix |
| `Alt + h / j / k / l` | Move between panes | No-prefix |
| `Alt + Left / Down / Up / Right` | Move between panes | No-prefix |
| `Shift + Left / Right` or `Alt + H / L` | Previous / next window | No-prefix |
| `Alt + 1..9` | Jump to window `1` through `9` | No-prefix |
| `Prefix + "` / `Prefix + %` | Horizontal / vertical split in current directory | Prefix |
| `Prefix + <` / `Prefix + >` | Swap window left / right (repeatable) | Prefix |
| `Prefix + o` | Open SessionX popup | Prefix |
| `Prefix + P` | Open Floax menu | Prefix |
| `v` / `Ctrl + v` / `y` | Begin selection / rectangle toggle / yank and exit | Copy-mode (vi) |

---

## Requirements

| Category | Packages / Tools |
| :---: | :---: |
| **Core** | `tmux`, `zsh`, [TPM](https://github.com/tmux-plugins/tpm), a Nerd Font |
| **Theme Helpers** | `git`, `bc`, `awk`, `grep`, `sed`, `stat` |
| **Optional Widgets** | `jq`, `gh` (GitHub workboard), `glab` (GitLab workboard) |
| **SessionX & Colors** | `zoxide`, `~/.cache/matugen-tmux-colors.sh` (optional dynamic palette) |

---

## Installation

Clone the `arch` branch into `~/.config/tmux` and install TPM.

</div>

```bash
git clone -b arch https://github.com/Bimbok/tmux.git ~/.config/tmux
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

<div align="center">

Start `tmux`, press `Ctrl + Space` then `Shift + I` to install plugins, and reload anytime with `Ctrl + Space` then `r` (or directly from the shell below).

</div>

```bash
tmux source-file ~/.config/tmux/tmux.conf
```

<div align="center">

---

## Notes

| Item | Detail |
| :---: | :---: |
| **Git Widget Helper** | `bimbok-theme/src/git-status.sh` sources `bimbok-theme/lib/coreutils-compat.sh`; if that file is absent, the widget may require a small adjustment |
| **Dynamic Colors** | Without `~/.cache/matugen-tmux-colors.sh`, `themes.sh` falls back to built-in Gruvbox-style colors |
| **Local Screenshots** | Preview images are stored locally under `Sample/` |

---

[Tmux Manual](https://github.com/tmux/tmux/wiki) | [TPM Documentation](https://github.com/tmux-plugins/tpm)

</div>
