# React + Vite

A minimal, fast starting point for building React applications with Vite — featuring instant Hot Module Replacement (HMR) and Oxlint for linting.

## Tech Stack

| Tool | Purpose |
|---|---|
| [React](https://react.dev/) | UI library |
| [Vite](https://vitejs.dev/) | Build tool & dev server |
| [Oxlint](https://oxc.rs/docs/guide/usage/linter) | Fast Rust-based linter |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- npm (bundled with Node.js)

### Installation

```bash
git clone <your-repo-url>
cd my-app
npm install
```

### Development

Start the local dev server with hot reload:

```bash
npm run dev
```

The app will be available at `http://localhost:5173` by default.

### Build

Create an optimized production build in `dist/`:

```bash
npm run build
```

### Preview

Serve the production build locally to sanity-check it before deploying:

```bash
npm run preview
```

### Lint

Run Oxlint across the project:



## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the dev server with HMR |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run Oxlint |

## Project Structure

```
my-app/
├── public/                # Static assets served as-is
├── src/
│   ├── assets/             # Images, fonts, etc.
│   ├── App.jsx              # Root component
│   ├── App.css
│   ├── main.jsx              # App entry point / React DOM mount
│   └── index.css
├── index.html               # HTML entry point (Vite injects the bundle here)
├── vite.config.js            # Vite configuration
├── package.json
└── README.md
```

## Plugins

This template supports two official Vite plugins for React — use one or the other, not both:

- [`@vitejs/plugin-react`](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) — uses [Babel](https://babeljs.io/) for Fast Refresh
- [`@vitejs/plugin-react-swc`](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) — uses [SWC](https://swc.rs/) for Fast Refresh (faster builds)

## React Compiler

The [React Compiler](https://react.dev/learn/react-compiler) is **not enabled** by default in this template, since it can affect dev/build performance on some setups. To add it, follow the [official installation guide](https://react.dev/learn/react-compiler/installation).

## Linting & TypeScript

This project uses Oxlint for fast linting out of the box. If you're building a production application, consider migrating to TypeScript for type-aware lint rules and better long-term maintainability — see the [TS + Oxlint template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for guidance.

## Deployment

This is a standard Vite static build — the `dist/` folder produced by `npm run build` can be deployed to any static hosting provider (Vercel, Netlify, GitHub Pages, Cloudflare Pages, etc.). No server-side runtime is required unless you add one yourself.

## Contributing

1. Fork the repository and create a feature branch
2. Make your changes and confirm `npm run lint` and `npm run build` both pass
3. Open a pull request describing your changes

## License

<!-- Add your license here, e.g. MIT, Apache-2.0 -->
