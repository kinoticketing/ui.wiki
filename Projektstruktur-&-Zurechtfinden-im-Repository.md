> [!CAUTION]
> Diese Seite muss noch finalisiert werden!

## Übersicht
Dieses Repository enthält das Kinoticketreservierungssystems, aufgebaut mit SvelteKit als Fullstack Lösung.

## Architektur

Das Projekt verwendet SvelteKit's Filesystem-based Routing:
- Jeder Ordner in `/routes` entspricht einer URL
- `+page.svelte` Dateien sind Client-Komponenten
- `+page.server.ts` Dateien enthalten Server-Logik
- `+server.ts` Dateien definieren API-Endpunkte

## Entwicklung

Hauptordner für die Entwicklung ist `/src/routes`:
- Neue Seiten werden als Ordner angelegt
- Server-Logik in `.server.ts` Dateien
- Tests parallel zu Implementierungen

## Hauptverzeichnisse

### `/src` - Quellcode
Der Hauptordner für den Quellcode des Projekts:

- `/routes` - Alle Seiten und API-Endpunkte
  - `/admin` - Administrator-Interface
  - `/movies` - Filmübersicht und Details
  - `/auth` - Authentifizierung
  - `+layout.svelte` - Globales Layout
  - `+page.svelte` - Startseite

- `/lib` - Wiederverwendbare Komponenten und Funktionen
  - `/stores` - Svelte Stores (z.B. Warenkorb)

### `/static` - Statische Dateien
- Bilder, Fonts und andere Medien
- Platzhalterbilder

### Konfigurationsdateien
- `svelte.config.js` - SvelteKit Konfiguration
- `vite.config.ts` - Vite Bundler Setup
- `tsconfig.json` - TypeScript Einstellungen
- `.prettierrc` - Code Formatierung
- `eslint.config.js` - Linting Regeln

### Deployment
- `.github/workflows` - CI/CD Pipeline Definitionen

## Wichtige Dateien

### Root
- `package.json` - Projektabhängigkeiten und Scripts
- `README.md` - Projektübersicht und Setup-Anleitung
- `.gitignore` - Git-Ausschlüsse

### Source
- `src/app.html` - Base HTML Template
- `src/hooks.server.ts` - Server Middleware
- `src/app.d.ts` - TypeScript Typdefinitionen