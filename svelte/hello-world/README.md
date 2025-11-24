# Svelte Hello World

Minimal Vite + Svelte starter to test the toolchain and editor setup.

## VS Code setup

1. Install Node.js 18+ and npm.
2. In VS Code, install the "Svelte for VS Code" extension.
3. Open the folder `svelte/hello-world` in VS Code.
4. In the VS Code terminal, run:
   ```sh
   npm install
   npm run dev -- --open
   ```
   The dev server opens the app in your browser; edits to `src/App.svelte` hot-reload.

## Project commands

- `npm run dev` — start dev server
- `npm run build` — production build to `dist`
- `npm run preview` — serve the built app locally

## File map

- `index.html` — Vite entry point
- `src/main.js` — boots the Svelte app
- `src/App.svelte` — Hello world component
- `src/app.css` — base styling
- `svelte.config.js`, `vite.config.js` — tooling config

