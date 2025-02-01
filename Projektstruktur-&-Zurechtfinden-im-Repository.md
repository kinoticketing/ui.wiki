## Übersicht
Dieses Repository enthält das Kinoticketreservierungssystems, aufgebaut mit SvelteKit als Fullstack Lösung.

## Hauptverzeichnisse

### `/src`
Der Hauptordner für den Quellcode:
- `/lib` - Wiederverwendbare Komponenten und Funktionen
- `/routes` - SvelteKit Routing und Seitenkomponenten inklusive Backend
- `app.html` - Base HTML Template
- `app.css` - Globale Styles
- `hooks.server.ts` - Server-seitige Hooks

### `/static`
Statische Assets wie Bilder.

## Konfigurationsdateien
- `svelte.config.js` - SvelteKit Konfiguration
- `vite.config.ts` - Vite Bundler Konfiguration
- `tsconfig.json` - TypeScript Konfiguration
- `package.json` - Projektabhängigkeiten und Scripts
- `playwright.config.ts` - E2E Test Konfiguration

## Entwicklungsworkflow
- `.github/` - GitHub Workflows und Pull Request Templates
- `.prettierrc` - Code Formatting Konfiguration
- `eslint.config.js` - Linting Regeln