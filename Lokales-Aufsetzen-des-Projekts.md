> [!CAUTION]
> Diese Seite befindet sich noch in Entwicklung und muss überprüft werden.

## Voraussetzungen
- Node.js (Version 16 oder höher)
- npm (kommt mit Node.js)
- Git
- PostgreSQL Datenbank (lokal oder remote)

## Installation

### 1. Repository klonen
```bash
git clone https://github.com/kinoticketing/ui
cd ui
```

### 2. Dependencies installieren
```bash
npm install
```

### 3. Umgebungsvariablen einrichten
Erstelle eine `.env` Datei im Root-Verzeichnis mit folgenden Variablen:

```env
# Database
DATABASE_URL=postgres://username:password@host:5432/database
PGDATABASE=your_database
PGHOST=your_host
PGPASSWORD=your_password
PGUSER=your_username

# Auth
AUTH_SECRET=your_secret
GITHUB_ID=your_github_id
GITHUB_SECRET=your_github_secret

# APIs
VITE_OMDB_API_KEY=your_omdb_api_key

# PayPal
PAYPAL_CLIENT_ID=your_paypal_client_id 
PAYPAL_CLIENT_SECRET=your_paypal_client_secret
PUBLIC_PAYPAL_CLIENT_ID=your_public_paypal_client_id

# Admin
ADMIN_CODE=your_admin_code
```

### 4. Development Server starten
```bash 
npm run dev
```
Die Anwendung läuft dann unter http://localhost:5173

### 5. Tests ausführen
```bash
npm run test
```