# Nova Market — educational market interface

A static, GitHub Pages-compatible demonstration site.

## Architecture
- `index.html`: application shell and navigation.
- `assets/css/styles.css`: shared responsive design system.
- `assets/js/app.js`: hash-based section routing, menu interactions, market filtering and local watchlist toggles.
- `markets.html`: compatibility redirect to the market overview.
- `login.html`: safety/information page; no credentials are collected.
- `privacy.html` and `policy.html`: demonstration privacy and terms information.

## Local preview
Serve the repository root with any static file server, for example:
`python -m http.server 8000`
Then open `http://localhost:8000`.

## Deployment
The repository's GitHub Actions workflow publishes the root directory to GitHub Pages when changes are pushed to `main`.

## Data and safety
All displayed market prices are illustrative sample values, not live quotes. This project does not connect wallets, collect passwords, accept deposits, store account records or execute trades. A real financial product would require independently designed, reviewed and secured backend services, data providers, compliance controls and threat modeling.
