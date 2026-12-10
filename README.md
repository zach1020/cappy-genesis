# Cappy Dark

**True `#000000` OLED dark theme with hyper-purple neon, radioactive matrix green, and high-voltage cyberpunk accents.**

Built for zero-glow OLED blacks and ultra-crisp neon contrast across your terminal (**Rex**, **Ghostty**, **iTerm2**) and **Obsidian**.

---

## Screenshots

> _Coming soon — drop screenshots into [`screenshots/`](./screenshots/) once final tweaks are locked in._

<!--
![Terminal Showcase](./screenshots/terminal.png)
![Obsidian Showcase](./screenshots/obsidian.png)
-->

---

## Color Palette

### OLED Void Surfaces
| Role | Hex | Preview |
| :--- | :--- | :--- |
| Void Background (True OLED Black) | `#000000` | ![#000000](https://placehold.co/18x18/000000/000000.png) |
| Abyss Surface (Code / Inputs / Modals) | `#05030A` | ![#05030A](https://placehold.co/18x18/05030A/05030A.png) |
| Panel Surface (Active Tab / Cards) | `#0A0614` | ![#0A0614](https://placehold.co/18x18/0A0614/0A0614.png) |
| Elevated Surface (Menus / Popovers) | `#120B22` | ![#120B22](https://placehold.co/18x18/120B22/120B22.png) |
| Selection Background | `#3B1266` | ![#3B1266](https://placehold.co/18x18/3B1266/3B1266.png) |

### Neon Hacker Highlights
| Role | Hex | Preview |
| :--- | :--- | :--- |
| **Hyper-Purple Neon** (Primary Accent / H1 / Keywords) | `#BF40FF` | ![#BF40FF](https://placehold.co/18x18/BF40FF/BF40FF.png) |
| **Laser Purple** (Bright Accent / Links) | `#DF73FF` | ![#DF73FF](https://placehold.co/18x18/DF73FF/DF73FF.png) |
| **Matrix Hacker Green** (Cursor / Tags / H2 / Success) | `#00FF66` | ![#00FF66](https://placehold.co/18x18/00FF66/00FF66.png) |
| **Radioactive Green** (Bright ANSI Green / Inline Code) | `#39FF14` | ![#39FF14](https://placehold.co/18x18/39FF14/39FF14.png) |
| **Laser Cyan** (Functions / External Links / H3) | `#00F0FF` | ![#00F0FF](https://placehold.co/18x18/00F0FF/00F0FF.png) |
| **Electric Blue** (Types / ANSI Blue) | `#4D7CFE` | ![#4D7CFE](https://placehold.co/18x18/4D7CFE/4D7CFE.png) |
| **Acid Volt Yellow** (Bold / Operators / H4 / Warnings) | `#FFE600` | ![#FFE600](https://placehold.co/18x18/FFE600/FFE600.png) |
| **Plasma Orange** (Strings / H5) | `#FF7A00` | ![#FF7A00](https://placehold.co/18x18/FF7A00/FF7A00.png) |
| **Neon Crimson** (Errors / Numbers / H6) | `#FF2A6D` | ![#FF2A6D](https://placehold.co/18x18/FF2A6D/FF2A6D.png) |
| **Primary Foreground** | `#F3EEFF` | ![#F3EEFF](https://placehold.co/18x18/F3EEFF/F3EEFF.png) |
| **Muted Lavender** | `#A78BFA` | ![#A78BFA](https://placehold.co/18x18/A78BFA/A78BFA.png) |
| **Dim Ultraviolet** (Comments) | `#6B5599` | ![#6B5599](https://placehold.co/18x18/6B5599/6B5599.png) |

---

## Installation

### Obsidian
1. Copy `obsidian/` into your vault's `.obsidian/themes/Cappy Dark/` folder:
   ```bash
   mkdir -p "/path/to/your/vault/.obsidian/themes/Cappy Dark"
   cp obsidian/manifest.json obsidian/theme.css "/path/to/your/vault/.obsidian/themes/Cappy Dark/"
   ```
2. Open **Obsidian → Settings → Appearance → Themes**, choose **Cappy Dark**, and make sure Base color scheme is set to **Dark**.

### Rex Terminal
1. Copy the theme file into `~/.config/rex/themes/`:
   ```bash
   mkdir -p ~/.config/rex/themes
   cp "terminal/ghostty/Cappy Dark" ~/.config/rex/themes/
   ```
2. Import and activate it via Rex CLI or Settings:
   ```bash
   rex do client.theme.import path="$HOME/.config/rex/themes/Cappy Dark"
   ```

### Ghostty
1. Copy `terminal/ghostty/Cappy Dark` into `~/.config/ghostty/themes/`.
2. Add to `~/.config/ghostty/config`:
   ```ini
   theme = Cappy Dark
   ```

### iTerm2
1. Open **iTerm2 → Settings → Profiles → Colors → Color Presets… → Import…**
2. Select `terminal/iterm2/Cappy Dark.itermcolors`, then choose **Cappy Dark** from the presets dropdown.

---

## Repository Structure

```text
cappy-dark/
├── palette.json                        # Source-of-truth hex palette
├── obsidian/
│   ├── manifest.json                   # Obsidian theme manifest
│   └── theme.css                       # Obsidian OLED CSS theme
├── terminal/
│   ├── ghostty/
│   │   └── Cappy Dark                  # Ghostty & Rex theme
│   └── iterm2/
│       └── Cappy Dark.itermcolors      # iTerm2 color preset
└── screenshots/                        # Showcase screenshots (coming soon)
```

---

## License

MIT © [zach1020](https://github.com/zach1020)
