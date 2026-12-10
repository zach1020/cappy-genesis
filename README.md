# Cappy Genesis

**High-contrast `#000000` OLED dark theme inspired by Neon Genesis Evangelion (EVA-01 & NERV MAGI).**

Built for true zero-glow OLED blacks, crisp high-contrast legibility, and a cohesive mecha-instrumentation neon palette — royal Unit-01 violet, deep telemetry green, MAGI amber-orange, and Unit-02 crimson — across **Rex**, **Ghostty**, **iTerm2**, and **Obsidian**.

---

## Screenshots

### Obsidian — Editor, Callouts, Syntax & Local Graph
![Cappy Genesis — Obsidian Showcase](./screenshots/obsidian.png)

### Terminal — Rex, Ghostty & iTerm2 (ANSI 16, Code & Diffs)
![Cappy Genesis — Terminal Showcase](./screenshots/terminal.png)

### Obsidian — Graph View & Command Palette
![Cappy Genesis — Obsidian Graph & Command Palette](./screenshots/obsidian-graph.png)

---

## Color Palette

### OLED Void Surfaces
| Role | Hex | Preview |
| :--- | :--- | :--- |
| Void Background (True OLED Black) | `#000000` | ![#000000](https://placehold.co/18x18/000000/000000.png) |
| Abyss Surface (Code / Inputs / Modals) | `#07050D` | ![#07050D](https://placehold.co/18x18/07050D/07050D.png) |
| Panel Surface (Active Tab / Cards) | `#0E0A18` | ![#0E0A18](https://placehold.co/18x18/0E0A18/0E0A18.png) |
| Elevated Surface (Menus / Popovers) | `#161026` | ![#161026](https://placehold.co/18x18/161026/161026.png) |
| Selection Background | `#321B54` | ![#321B54](https://placehold.co/18x18/321B54/321B54.png) |

### EVA-01 & NERV MAGI Neon Highlights
| Role | Hex | Preview |
| :--- | :--- | :--- |
| **EVA-01 Armor Violet** (Primary Accent / ANSI 5) | `#8E44EC` | ![#8E44EC](https://placehold.co/18x18/8E44EC/8E44EC.png) |
| **Bright Unit-01 Violet** (H1 / Links / Keywords / ANSI 13) | `#B275FF` | ![#B275FF](https://placehold.co/18x18/B275FF/B275FF.png) |
| **EVA-01 Deep LED Green** (ANSI 2 / Checkboxes / Graph) | `#27C948` | ![#27C948](https://placehold.co/18x18/27C948/27C948.png) |
| **Telemetry Green** (Cursor / Tags / H2 / ANSI 10) | `#4BE862` | ![#4BE862](https://placehold.co/18x18/4BE862/4BE862.png) |
| **NERV MAGI Amber** (ANSI 3) | `#E6A817` | ![#E6A817](https://placehold.co/18x18/E6A817/E6A817.png) |
| **MAGI Gold** (Bold / H3 / Operators / ANSI 11) | `#FFC43D` | ![#FFC43D](https://placehold.co/18x18/FFC43D/FFC43D.png) |
| **Unit-01 Trim Orange** (Strings / H5) | `#F06A1A` | ![#F06A1A](https://placehold.co/18x18/F06A1A/F06A1A.png) |
| **Sync-Graph Cyan** (ANSI 6) | `#18B8C9` | ![#18B8C9](https://placehold.co/18x18/18B8C9/18B8C9.png) |
| **Bright Sync Cyan** (Functions / External Links / H4 / ANSI 14) | `#3ADCF0` | ![#3ADCF0](https://placehold.co/18x18/3ADCF0/3ADCF0.png) |
| **EVA-00 Tactical Blue** (ANSI 4) | `#3A7DFF` | ![#3A7DFF](https://placehold.co/18x18/3A7DFF/3A7DFF.png) |
| **Bright Tactical Blue** (Types / ANSI 12) | `#639BFF` | ![#639BFF](https://placehold.co/18x18/639BFF/639BFF.png) |
| **EVA-02 / EMERGENCY Crimson** (ANSI 1 / Errors) | `#E0314B` | ![#E0314B](https://placehold.co/18x18/E0314B/E0314B.png) |
| **Bright Alert Crimson** (Numbers / H6 / ANSI 9) | `#FF4D6A` | ![#FF4D6A](https://placehold.co/18x18/FF4D6A/FF4D6A.png) |
| **Primary Foreground** | `#F5F2FF` | ![#F5F2FF](https://placehold.co/18x18/F5F2FF/F5F2FF.png) |
| **Muted Lavender** | `#A99BC8` | ![#A99BC8](https://placehold.co/18x18/A99BC8/A99BC8.png) |
| **Dim Ultraviolet** (Comments / ANSI 8) | `#736496` | ![#736496](https://placehold.co/18x18/736496/736496.png) |

---

## Installation

### Obsidian
1. Copy `obsidian/` into your vault's `.obsidian/themes/Cappy Genesis/` folder:
   ```bash
   mkdir -p "/path/to/your/vault/.obsidian/themes/Cappy Genesis"
   cp obsidian/manifest.json obsidian/theme.css "/path/to/your/vault/.obsidian/themes/Cappy Genesis/"
   ```
2. Open **Obsidian → Settings → Appearance → Themes**, choose **Cappy Genesis**, and make sure Base color scheme is set to **Dark**.
3. **Forced OLED Dark PDFs**: Built in automatically — all PDF tabs, inline `![[file.pdf]]` embeds, and sidebar thumbnails render in **NERV Phosphor Green** (`#4BE862`) on true `#000000` OLED black (whether Obsidian's *Adapt to theme* toggle is on or off).

### Rex Terminal
1. Copy the theme file into `~/.config/rex/themes/`:
   ```bash
   mkdir -p ~/.config/rex/themes
   cp "terminal/ghostty/Cappy Genesis" ~/.config/rex/themes/
   ```
2. Import and activate it via Rex CLI or Settings:
   ```bash
   rex do client.theme.import path="$HOME/.config/rex/themes/Cappy Genesis"
   ```

### Ghostty
1. Copy `terminal/ghostty/Cappy Genesis` into `~/.config/ghostty/themes/`.
2. Add to `~/.config/ghostty/config`:
   ```ini
   theme = Cappy Genesis
   ```

### iTerm2
1. Open **iTerm2 → Settings → Profiles → Colors → Color Presets… → Import…**
2. Select `terminal/iterm2/Cappy Genesis.itermcolors`, then choose **Cappy Genesis** from the presets dropdown.

---

## Repository Structure

```text
cappy-genesis/
├── palette.json                        # Source-of-truth hex palette
├── obsidian/
│   ├── manifest.json                   # Obsidian theme manifest
│   └── theme.css                       # Obsidian high-contrast OLED CSS theme
├── terminal/
│   ├── ghostty/
│   │   └── Cappy Genesis                  # Ghostty & Rex theme
│   └── iterm2/
│       └── Cappy Genesis.itermcolors      # iTerm2 color preset
└── screenshots/                        # Showcase screenshots
    ├── obsidian.png                    # Obsidian workspace & syntax showcase
    ├── terminal.png                    # Terminal ANSI, code & diff showcase
    └── obsidian-graph.png              # Obsidian graph view & command palette
```

---

## License

MIT © [zach1020](https://github.com/zach1020)
