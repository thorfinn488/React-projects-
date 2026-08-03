# React + Vite

This project is a minimal setup for running React with Vite, featuring Hot Module Replacement (HMR) and Oxlint for linting.

## Tech Stack

- **React** – UI library
- **Vite** – Build tool and dev server
- **Oxlint** – Fast linter

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- npm (comes with Node.js)

### Installation

```bash
npm install
```

### Development

Start the local dev server with hot reload:

```bash
npm run dev
```

### Build

Create a production build:

```bash
npm run build
```

### Preview

Preview the production build locally:

```bash
npm run preview
```

## Plugins

This template supports two official Vite plugins for React, use one or the other:

- [`@vitejs/plugin-react`](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) – uses [Oxc](https://oxc.rs)
- [`@vitejs/plugin-react-swc`](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) – uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is **not enabled** by default in this template, since it can affect dev and build performance. To add it, see the [official installation guide](https://react.dev/learn/react-compiler/installation).

## Linting

This project uses Oxlint for fast linting. If you're building a production application, it's recommended to use TypeScript with type-aware lint rules. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for guidance on integrating TypeScript and Oxlint's TypeScript-related rules.

## Project Structure

```
my-app/
├── index.html
├── src/
│   ├── main.jsx
│   └── App.jsx
├── vite.config.js
└── package.json
```

## License

Add your license here.