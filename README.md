# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

---

# Linux Directory Tree Visualizer (Demo)

This workspace now contains a demo frontend app called *Linux Directory Tree Visualizer* built with React + Vite + Tailwind CSS. It visualizes a simulated Linux directory tree with expandable folders and file hover info.

Quick start

1. Install dependencies:

```powershell
npm install
```

2. Run the dev server:

```powershell
npm run dev
# or
npm start
```

Open http://localhost:5173 in your browser.

Files added/changed

- `src/components/DirectoryTree.jsx`: The main visualizer component.
- `src/index.css`: Now includes Tailwind directives.
- `tailwind.config.cjs`: Tailwind content config.

If you want, I can now add a search bar, file side panel, or convert the simulated data to a real backend API. Which would you like next?
