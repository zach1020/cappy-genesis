# Cappy Dark

**High-contrast `#000000` OLED dark theme with deep, saturated LED-diode purple, green, and cyberpunk hardware highlights.**

Built for zero-glow OLED blacks, maximum text legibility (`#FFFFFF` on `#000000`), and pure non-pastel LED diode colors across your terminal (**Rex**, **Ghostty**, **iTerm2**) and **Obsidian**.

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
| Abyss Surface (Code / Inputs / Modals) | `#05020A` | ![#05020A](https://placehold.co/18x18/05020A/05020A.png) |
| Panel Surface (Active Tab / Cards) | `#0A0514` | ![#0A0514](https://placehold.co/18x18/0A0514/0A0514.png) |
| Elevated Surface (Menus / Popovers) | `#120A24` | ![#120A24](https://placehold.co/18x18/120A24/120A24.png) |
| Selection Background | `#380E66` | ![#380E66](https://placehold.co/18x18/380E66/380E66.png) |

### High-Contrast Deep LED Diode Highlights
| Role | Hex | Preview |
| :--- | :--- | :--- |
| **Deep UV LED Purple** (Primary Accent / ANSI 5) | `#A626FF` | ![#A626FF](https://placehold.co/18x18/A626FF/A626FF.png) |
| **Bright LED Purple** (H1 / Links / ANSI 13) | `#C24DFF` | ![#C24DFF](https://placehold.co/18x18/C24DFF/C24DFF.png) |
| **Deep LED Green** (ANSI 2 / Checkboxes / Graph) | `#00C848` | ![#00C848](https://placehold.co/18x18/00C848/00C848.png) |
| **Bright LED Green** (Cursor / Tags / H2 / ANSI 10) | `#00E652` | ![#00E652](https://placehold.co/18x18/00E652/00E652.png) |
| **Deep LED Cyan** (ANSI 6) | `#00BDD6` | ![#00BDD6](https://placehold.co/18x18/00BDD6/00BDD6.png) |
| **Bright LED Cyan** (Functions / External Links / H3 / ANSI 14) | `#00E1FF` | ![#00E1FF](https://placehold.co/18x18/00E1FF/00E1FF.png) |
| **Deep LED Blue** (ANSI 4) | `#2E6BFF` | ![#2E6BFF](https://placehold.co/18x18/2E6BFF/2E6BFF.png) |
| **Bright LED Blue** (Types / ANSI 12) | `#528BFF` | ![#528BFF](https://placehold.co/18x18/528BFF/528BFF.png) |
| **Deep LED Amber Yellow** (ANSI 3) | `#E6B400` | ![#E6B400](https://placehold.co/18x18/E6B400/E6B400.png) |
| **Bright LED Gold** (Bold / Operators / H4 / ANSI 11) | `#FFD000` | ![#FFD000](https://placehold.co/18x18/FFD000/FFD000.png) |
| **Deep LED Orange** (Strings / H5) | `#F06400` | ![#F06400](https://placehold.co/18x18/F06400/F06400.png) |
| **Deep LED Crimson** (ANSI 1 / Errors) | `#E60039` | ![#E60039](https://placehold.co/18x18/E60039/E60039.png) |
| **Bright LED Crimson** (Numbers / H6 / ANSI 9) | `#FF1F57` | ![#FF1F57](https://placehold.co/18x18/FF1F57/FF1F57.png) |
| **Primary Foreground (21:1 Contrast)** | `#FFFFFF` | ![#FFFFFF](https://placehold.co/18x18/FFFFFF/FFFFFF.png) |
| **Muted Lavender** | `#B5A0DE` | ![#B5A0DE](https://placehold.co/18x18/B5A0DE/B5A0DE.png) |
| **Dim Ultraviolet** (Comments / ANSI 8) | `#8068B0` | ![#8068B0](https://placehold.co/18x18/8068B0/8068B0.png) |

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
│   └── theme.css                       # Obsidian high-contrast OLED CSS theme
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
