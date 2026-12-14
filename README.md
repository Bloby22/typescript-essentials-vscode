# TypeScript Essentials

Modern TypeScript and JavaScript development essentials for Visual Studio Code.

## Features

- **Recommended settings** — apply curated editor settings for TypeScript and JavaScript with one command, and restore your previous settings at any time.
- **TypeScript Essentials Dark** — a dark editor theme.
- **Annotation highlighting** — extra syntax highlighting injected into TypeScript, TSX, JavaScript, and JSX files.
- **Extension pack** — bundles Prettier, ESLint, and Material Icon Theme.

## Commands

Open the Command Palette (`Ctrl+Shift+P`) and run:

| Command | Description |
|---|---|
| `TypeScript Essentials: Apply Recommended Settings` | Apply all recommended settings |
| `TypeScript Essentials: Apply TypeScript Settings` | Apply TypeScript-related settings only |
| `TypeScript Essentials: Restore Previous Settings` | Restore the settings you had before |
| `TypeScript Essentials: Preview Available Settings` | Preview the settings the extension can apply |

## Settings

| Setting | Default | Description |
|---|---|---|
| `typescriptEssentials.autoApply` | `false` | Automatically apply recommended settings when the extension activates |
| `typescriptEssentials.enableTypeScript` | `true` | Enable TypeScript-related editor settings |
| `typescriptEssentials.enableJavaScript` | `true` | Enable JavaScript-related editor settings |
| `typescriptEssentials.enableFormatting` | `true` | Enable recommended formatting settings |
| `typescriptEssentials.enableAppearance` | `true` | Enable modern editor appearance settings |
| `typescriptEssentials.enableInlayHints` | `true` | Enable TypeScript and JavaScript inlay hints |
| `typescriptEssentials.useMaterialIcons` | `true` | Prefer Material Icon Theme for file and folder icons |

## Requirements

- Visual Studio Code 1.96.0 or newer

## Development

```bash
git clone https://github.com/Bloby22/typescript-essentials-vscode.git
cd typescript-essentials-vscode
npm install
npm run compile
```

Other scripts: `npm run watch`, `npm run lint`, `npm run format`, `npm run check`, `npm run package`.

## License

[MIT](LICENSE)
