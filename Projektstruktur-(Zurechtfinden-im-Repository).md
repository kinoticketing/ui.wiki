# Projektstruktur & Zurechtfinden im Repository

## Übersicht
Dieses Repository enthält das Frontend des Kinoticketreservierungssystems, aufgebaut mit SvelteKit.

## Hauptverzeichnisse

### `/src`
Der Hauptordner für den Quellcode:
- `/lib` - Wiederverwendbare Komponenten und Funktionen
- `/routes` - SvelteKit Routing und Seitenkomponenten
- `app.html` - Base HTML Template
- `app.css` - Globale Styles
- `hooks.server.ts` - Server-seitige Hooks

### `/static`
Statische Assets wie Bilder, Fonts und andere Medien.

### `/tests`
Enthält die Testdateien für das Projekt.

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

## Build
- `.svelte-kit/` - Generierte Build-Dateien (nicht editieren)
- `.vercel/` - Vercel Deployment Konfiguration

## Docker
- `dockerfile` - Container-Definition für Deployment