Wir benutzen GitHub Actions für CI/CD und [Vercel](https://vercel.com) für das Deployment. 

## Unser Deployment mit Vercel
Vercel ist in GitHub Actions integriert und eine Cloud-Plattform, die sich auf das Hosten und Bereitstellen von modernen Webanwendungen und statischen Websites spezialisiert hat. Sie unterstützt insbesondere Frontend-Frameworks wie Next.js, React, Vue und andere. Zu den Hauptmerkmalen von Vercel gehören:

* **Automatisches Deployment**: Änderungen im Coderepository (z.B. auf GitHub) werden automatisch erkannt und die Anwendung wird neu gebaut und bereitgestellt.
* **Skalierbarkeit**: Vercel skaliert Anwendungen automatisch entsprechend dem Traffic, ohne dass manuelle Eingriffe erforderlich sind.
* **Serverless Funktionen**: Ermöglicht die Integration von Backend-Logik ohne eigene Serververwaltung.
* **Optimierte Performance**: Globale Content Delivery Network (CDN) sorgt für schnelle Ladezeiten weltweit.
* **Integration mit GitHub Actions**: Ermöglicht eine nahtlose CI/CD-Pipeline, bei der Builds und Deployments automatisiert werden können, basierend auf den Aktivitäten im GitHub-Repository.

Durch diese Funktionen erleichtert Vercel Entwicklern das schnelle Erstellen, Testen und Bereitstellen von Webprojekten mit minimalem Aufwand. 

## Automatisches Testing
Wir haben einen Workflow ([`test.yml`](https://github.com/kinoticketing/ui/blob/main/.github/workflows/test.yml)), der bei jedem Push auf das Repository `npm run test` ausführt und somit überprüft, ob alle Tests erfolgreich ausgeführt werden. Mit einem Badge im README (![Test Status](https://github.com/kinoticketing/ui/actions/workflows/test.yml/badge.svg)) wird angezeigt, ob die Tests aktuell grün laufen.

```yml
name: Run Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Install Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 'lts/*'

      - name: Install dependencies
        run: npm ci

      - name: Run Vitest tests
        run: npm run test
```