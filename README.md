# Northstar Sports

A mobile-friendly, Canadian-first sports dashboard.

## Features
- Northstar Sports branding and responsive dark dashboard
- Priority favourites: Toronto Maple Leafs, Edmonton Oilers, Colorado Avalanche, Pittsburgh Penguins, Buffalo Bills, San Francisco 49ers, plus Canadian teams
- NHL, NFL, NBA and MLB scoreboard fetch attempts through ESPN public scoreboard endpoints
- Date and league filters
- Canadian player watchlist starter
- Personal pick/units ledger stored locally in the browser

## Deploy
This repository is configured for GitHub Pages from the `main` branch root. Once Pages is enabled, the site will be available at:
https://rosschadwick4.github.io/northstar-sports/

## Data notes
ESPN public endpoints are unofficial for third-party use and may change, rate-limit, or fail due to CORS. Standings, player nationality and season stats, injuries, news, fight cards, salary-cap data and sportsbook odds need reliable provider integrations. For a public/commercial launch, use licensed APIs and keep secrets behind a server-side proxy.
