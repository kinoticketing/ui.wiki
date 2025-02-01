> [!IMPORTANT]
> TODO: Noch angeben, wo die Bibliotheken genutzt werden.

## Ausschnitt aus der `package.json`
Hier ist ein Ausschnitt aus unserer [`package.json`](https://github.com/kinoticketing/ui/blob/main/package.json) Datei zu sehen. Diese enthält alle unsere genutzten Bibliotheken und werden in den unteren Abschnitten kurz erklärt.

```json
"dependencies": {
    "@auth/core": "^0.37.4",
    "@auth/sveltekit": "^1.7.4",
    "@googlemaps/js-api-loader": "^1.16.8",
    "@iconify/svelte": "^4.1.0",
    "@neondatabase/serverless": "^0.10.4",
    "@types/google.maps": "3.58.1",
    "@vercel/postgres": "^0.10.0",
    "bcrypt": "^5.1.1",
    "dotenv": "^16.4.7",
    "neon": "^2.0.0",
    "pg": "^8.13.1",
    "qrcode": "^1.5.4",
    "svelte-french-toast": "^1.2.0",
    "vercel": "^39.1.3"
}
```

### Authentifizierung
- `@auth/core (^0.37.4)`: Core-Bibliothek für Authentication.js
- `@auth/sveltekit (^1.7.4)`: SvelteKit-spezifische Auth-Integration
- `bcrypt (^5.1.1)`: Passwort-Hashing und Verschlüsselung

### Datenbank
- `@neondatabase/serverless (^0.10.4)`: Serverless Neon PostgreSQL Client
- `@vercel/postgres (^0.10.0)`: Vercel Postgres Integration
- `neon (^2.0.0)`: Neon Database Tools
- `pg (^8.13.1)`: PostgreSQL Client für Node.js

### Maps & UI
- `@googlemaps/js-api-loader (^1.16.8)`: Google Maps JavaScript API Loader
- `@types/google.maps (3.58.1)`: TypeScript Definitionen für Google Maps
- `@iconify/svelte (^4.1.0)`: Icon-System für Svelte
- `svelte-french-toast (^1.2.0)`: Toast-Benachrichtigungen

### Utilities
- `dotenv (^16.4.7)`: .env Datei Management
- `qrcode (^1.5.4)`: QR-Code Generator
- `vercel (^39.1.3)`: Vercel Deployment Tools