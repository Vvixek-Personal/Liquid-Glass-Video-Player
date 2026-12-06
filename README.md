# Liquid Glass Video Player

A web-based video player project with a **liquid-glass-inspired** visual direction.

> **Project status:** Early-stage scaffold. The repository currently contains the Vite/React project configuration, but the application source directory referenced by `index.html` (`src/main.tsx`) is not present yet. The player UI and playback features are therefore not documented as implemented.

## Tech stack

- [React](https://react.dev/) 19
- [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vite.dev/) 7
- [Tailwind CSS](https://tailwindcss.com/) 4
- [vite-plugin-singlefile](https://github.com/richardtallent/vite-plugin-singlefile)

## Getting started

### Requirements

- Node.js (use a current LTS release)
- npm

### Install dependencies

```bash
npm install
```

### Start the development server

```bash
npm run dev
```

Vite will print the local development URL in the terminal.

### Build for production

```bash
npm run build
```

### Preview the production build

```bash
npm run preview
```

## Project structure

The repository currently includes:

```text
.
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
└── vite.config.ts
```

The configured HTML entry point expects `src/main.tsx`. Add the application source files under `src/` to implement the player.

## Planned direction

The repository name and project setup indicate a liquid-glass-style video player. Specific playback capabilities, supported formats, browser compatibility, and UI controls have not yet been verified from the current source tree.

## Contributing

Contributions and suggestions are welcome. Please open an issue to discuss a substantial change before submitting a pull request.

## License

No license file is currently present. Unless a license is added, the repository's contents are not granted an open-source license by default.

---

## Creator & Brand

**Created and maintained by Vivek Singh**  
**Glow Labs** — independent software projects and product experiments.

- GitHub: [@Vvixek-Personal](https://github.com/Vvixek-Personal)

© 2026 Vivek Singh · Glow Labs. All rights reserved unless a separate license in this repository states otherwise.
