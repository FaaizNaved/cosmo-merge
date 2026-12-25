# Cosmo Merge: Planetary 2048

A browser-based planetary drop-and-merge puzzle game built with React, TypeScript, and Vite. The project includes a custom circle-physics engine and procedural audio generated with the Web Audio API.

**Play:** https://cosmo-merge.vercel.app

## Features

- 12-step planetary evolution chain.
- Custom circle collision and merge simulation.
- Procedural sound effects using the Web Audio API.
- Keyboard, pointer, and touch-friendly gameplay.
- Power-ups and score sharing.
- Installable Progressive Web App support.

## Tech stack

- React 19
- TypeScript
- Vite
- Tailwind CSS
- Web Audio API
- Custom 2D circle-physics implementation

## Run locally

Requirements: Node.js 20 or later and npm.

```bash
git clone https://github.com/FaaizNaved/cosmo-merge.git
cd cosmo-merge
npm ci
npm run dev
```

Vite prints the local development URL after the server starts.

## Production build

```bash
npm run build
npm run preview
```

## Configuration

Copy `.env.example` to `.env.local` if you need to configure optional integrations. Never commit real credentials, publisher identifiers, analytics secrets, or private keys.

## Contributing

Bug reports, focused improvements, accessibility fixes, and documentation contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

Before submitting a change, run:

```bash
npm ci
npm run build
```

## Project status and community

This repository is being prepared for external contributions. Please use GitHub Issues to report reproducible bugs or propose improvements. A public repository or contribution guide does not imply a particular number of users, external contributors, or adoption; project activity is visible in the repository history.

## License

The project is licensed under the MIT License. See [LICENSE](LICENSE).
