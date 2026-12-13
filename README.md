<!-- @format -->

# MrewyOrg community files

<img src="assets/mrewyorg-icon-christmas.jpeg" alt="MrewyOrg logo" width="160" height="160">

This repository contains the [MrewyOrg organization profile](profile/README.md), branding, and
shared community files for repositories without their own equivalents.

- [Contributing](.github/CONTRIBUTING.md)
- [Support](.github/SUPPORT.md)
- [Code of conduct](.github/CODE_OF_CONDUCT.md)
- [Security](.github/SECURITY.md)

## Branding

- Current logo: `assets/mrewyorg-icon-christmas.jpeg` (default: `assets/mrewyorg-icon.png`)
- VS Code icon: `assets/vsicons-custom-icons/file_type_mrewyorg-icon-christmas.png` (configured in
  `.vscode/settings.json` for `vscode-icons`, which requires PNG or SVG)

## Update this repository

Use the Node.js version in `.nvmrc`, then run:

```sh
npm ci
npm run prettier
npm run check
```

The public organization profile lives in `profile/README.md`.
