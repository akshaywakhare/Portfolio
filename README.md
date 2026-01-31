# Portfolio

A modern React + TypeScript portfolio application built with Vite.

## Getting Started

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to the URL shown in the terminal (usually `http://localhost:5173`)

### Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build for production (includes TypeScript type checking)
- `npm run preview` - Preview the production build
- `npm run lint` - Run ESLint

## Project Structure

```
portfolio/
├── src/
│   ├── App.tsx         # Main App component
│   ├── main.tsx        # Application entry point
│   ├── index.css       # Global styles
│   └── vite-env.d.ts   # Vite type declarations
├── index.html          # HTML template
├── package.json        # Dependencies and scripts
├── tsconfig.json       # TypeScript configuration
├── tsconfig.node.json  # TypeScript config for Vite
└── vite.config.ts      # Vite configuration
```

## Tech Stack

- **React 18** - UI library
- **TypeScript** - Type-safe JavaScript
- **Vite** - Build tool and dev server
- **ESLint** - Code linting
- **React Router** - Navigation (included in dependencies)

## TypeScript Configuration

The project uses strict TypeScript configuration with:
- Strict type checking enabled
- Unused variables and parameters detection
- Modern ES2020 target
- React JSX support

## Next Steps

- Customize `src/App.tsx` to build your portfolio
- Add your own TypeScript components
- Update styles in `src/index.css`
- Leverage TypeScript's type safety for better code quality
