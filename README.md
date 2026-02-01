# Reciam Theme

A minimalist, monochromatic theme for Cursor and VSCode with a single amber accent for important actions.

## Variants

### Reciam Dark
Pure black background with grayscale syntax highlighting. Designed for OLED displays and focused coding.

### Reciam Light
Clean white background with subtle gray tones. Minimal contrast for comfortable daytime use.

## Design Philosophy

- **Borderless**: No visual dividers between panels. Everything flows together.
- **Monochromatic**: Grayscale for all UI and syntax. Code structure conveyed through brightness and font style.
- **Single Accent**: Warm amber/gold (`#d4a850`) for primary buttons, badges, search highlights, and important indicators.
- **Minimal**: Every pixel serves a purpose.

## Accent Color Usage

The amber accent is reserved for:
- Primary/accept buttons
- Badges and notifications
- Active tab indicator
- Find/search match highlights
- Cursor
- Modified settings indicator

## Installation

### From VSIX (Local)
1. Package the extension: `vsce package`
2. In Cursor/VSCode: `Cmd+Shift+P` → "Install from VSIX"
3. Select the generated `.vsix` file

### Manual Installation
1. Copy this folder to your extensions directory:
   - **macOS**: `~/.cursor/extensions/` or `~/.vscode/extensions/`
   - **Windows**: `%USERPROFILE%\.cursor\extensions\` or `%USERPROFILE%\.vscode\extensions\`
   - **Linux**: `~/.cursor/extensions/` or `~/.vscode/extensions/`
2. Restart Cursor/VSCode
3. `Cmd+K Cmd+T` → Select "Reciam Dark" or "Reciam Light"

## License

MIT
