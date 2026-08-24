# darker-solarized-light

A darker, lower-contrast adaptation of the classic **Solarized Light** theme designed to eliminate glare and eye fatigue during long coding sessions.

---

## 🌟 Overview & Philosophy

Standard Solarized Light uses a high-luminance background (`#FDF6E3` / `#EEE8D5`) that can feel overly bright in many working environments. **Darker Solarized Light** softens and clamps the contrast range by introducing a darker, warm parchment background alongside carefully balanced foreground and accent tones.

### Key Highlights
- **Darker Base Surfaces**: Softened warm background (`#D1CBBC`) that eliminates harsh glare while preserving readability.
- **Clamped Contrast Range**: Text foreground (`#4D5E64`) and comment tone (`#7B8E94`) are dialed in to maintain clear legibility without high-contrast starkness.
- **Classic Solarized Syntax**: Preserves the iconic Solarized accent palette (cyan, blue, green, yellow, magenta) for consistent token recognition.
- **Harmonious Chrome**: Matched sidebars, tabs, status bar, activity bar, and selection states for a unified, distraction-free interface.

---

## 🎨 Color Palette Reference

### UI Surfaces & Typography

| Element | Color Hex | Description |
| :--- | :--- | :--- |
| **Editor Background** | `#D1CBBC` | Darkened, warm light background |
| **Sidebar / Title Bar** | `#CAC4B5` | Muted chrome and container background |
| **Selection / Active Bar** | `#C2BCAD` | Soft accent and selection tone |
| **Editor Foreground** | `#4D5E64` | Soft slate primary text |
| **Muted / Comments** | `#7B8E94` | Low-distraction comment & line number color |

### Syntax Accents

| Token Type | Color Hex | Sample Role |
| :--- | :--- | :--- |
| **Keywords & Storage** | `#859900` | `function`, `const`, `import`, `return` |
| **Strings** | `#2AA198` | `"string"`, `'template'` |
| **Functions & Methods** | `#268BD2` | `myFunction()`, `calculate()` |
| **Constants & Numbers** | `#D33682` | `42`, `true`, `null` |
| **Classes & Types** | `#B58900` | `interface`, `class`, `type` |

---

## 🚀 Installation & Usage

### Manual Installation

Clone this repository into your editor's extensions directory:

```bash
# For VS Code:
git clone https://github.com/<your-username>/darker-solarized-light.git ~/.vscode/extensions/darker-solarized-light

# For Antigravity IDE:
git clone https://github.com/<your-username>/darker-solarized-light.git ~/.antigravity-ide/extensions/darker-solarized-light
```

### Activation

1. Reload or restart your editor.
2. Open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`).
3. Select **Preferences: Color Theme** (`workbench.action.selectTheme`).
4. Choose **Darker Solarized Light** from the list.

---

## 📜 License & Credits

- Based on the original **Solarized** color scheme by [Ethan Schoonover](https://ethanschoonover.com/solarized/).
- Released under the [MIT License](LICENSE.txt).
